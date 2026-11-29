---
name: remote-deploy
description: 中文名「远程部署」。为腾讯云 Lighthouse 轻量应用服务器关联 SSH 公钥白名单，并验证外部人员远程部署可用性。当用户提供公钥白名单（含公钥内容、实例名、IP、域名）要求关联公钥、检查远程部署、验证 SSH 登录、检查防火墙拦截时，应使用本技能。触发词：「远程部署」「关联公钥」「公钥白名单」「SSH 登录」「外部人员部署」「检查防火墙」「部署就绪」。
agent_created: true
---

# 远程部署

## 用途

为腾讯云 Lighthouse 轻量应用服务器关联外部人员的 SSH 公钥白名单，验证 SSH 登录通道与防火墙规则，确保外部人员可顺利远程部署作品到对应服务器。

## 输入格式

用户提供公钥白名单，每行一条，字段以制表符或空格分隔：

```
<公钥类型> <公钥内容> <comment> <实例名> <IP> <域名>
```

示例：
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... Ubuntu-R9Ta-3 43.128.22.123 www.tcamp13.cn
```

解析规则：
- 前三段（公钥类型 + 公钥内容 + comment）合并为完整公钥行，写入 authorized_keys
- IP 用于匹配 Lighthouse 实例（公网地址）
- 实例名、域名用于核对和报告展示
- 若某行缺实例名/IP，向用户询问目标实例

## 工作流程

### 第 1 步：确认 Lighthouse MCP 连接

检测 Lighthouse MCP 工具是否已暴露。未连接时，调用 `workbuddy_request_mcp_connection` 拉起授权界面让用户登录，不编造查询结果。

### 第 2 步：解析输入并匹配实例

1. 从用户输入提取每条公钥的 key material、comment、IP、实例名、域名
2. 调用 `describe_instances` 查询实例列表。根据 IP 段推测地域并行查询常见地域（如 ap-hongkong、ap-guangzhou、ap-beijing、ap-shanghai、ap-singapore），命中即停
3. 按公网 IP（PublicAddresses）匹配目标实例，记录真实 InstanceId 和 Region
4. 输出匹配表：实例名 / IP / 域名 / InstanceId / Region，向用户确认匹配结果

匹配失败（IP 未找到对应实例）时，如实告知并询问用户是否提供 InstanceId。

### 第 3 步：先查后改（只读）

对每台匹配实例并行执行只读检查（🟢 低风险，直接执行）：

**TAT 远程命令**（查询 SSH 现状）：
```bash
echo '=== SSH CONFIG ==='; sudo grep -E '^(PermitRootLogin|PubkeyAuthentication|PasswordAuthentication|Port|AuthorizedKeysFile)' /etc/ssh/sshd_config 2>/dev/null
echo '=== INCLUDE DIRS ==='; sudo grep -iE '^Include' /etc/ssh/sshd_config 2>/dev/null
echo '=== SSHD CONFIG.D ==='; sudo cat /etc/ssh/sshd_config.d/*.conf 2>/dev/null
echo '=== UBUNTU USER ==='; id ubuntu 2>/dev/null
echo '=== UBUNTU AUTH KEYS ==='; sudo cat /home/ubuntu/.ssh/authorized_keys 2>/dev/null
echo '=== ROOT AUTH KEYS ==='; sudo cat /root/.ssh/authorized_keys 2>/dev/null
echo '=== SSH SERVICE ==='; sudo systemctl is-active ssh 2>/dev/null || sudo systemctl is-active sshd 2>/dev/null
echo '=== LISTENING PORTS ==='; sudo ss -tlnp 2>/dev/null | grep -iE 'ssh|:22|:2222|:222'
echo '=== SSHD -T ==='; sudo sshd -T 2>/dev/null | grep -iE '^(pubkeyauthentication|permitrootlogin|passwordauthentication|port|authorizedkeysfile|authenticationmethods)'
```

**防火墙查询**：调用 `describe_firewall_rules` 获取每台实例的防火墙规则。

汇总输出检查表：SSH 服务状态 / 监听端口（默认 22 还是自定义）/ 公钥认证 / root 登录 / ubuntu 用户 / 现有 authorized_keys 内容 / Include 覆盖配置 / 防火墙放通情况。

> **复查模式**：用户只要求「检查/看看是否正常」而不要求关联时，只执行第 3 步只读检查 + 防火墙 + 第 5 步 sshd -T，然后出结论，不注入公钥。发现 authorized_keys 为空或不含目标公钥时，指出这就是登录失败根因，并询问是否注入修复。

### 第 4 步：注入公钥白名单

对每台实例通过 TAT 远程命令注入对应公钥（🟡 中等风险，用户已明确要求关联时直接执行）。

注入策略：
- **同时写入 ubuntu 和 root 两个用户**，支持 `ssh ubuntu@IP` 和 `ssh root@IP` 两种登录方式
- **覆盖写入**（`tee > /dev/null`）而非追加，确保白名单干净无冗余
- 公钥 comment 保持与用户原始提供完全一致
- 设置正确权限：`.ssh` 目录 700，`authorized_keys` 文件 600

注入命令模板（将 `<PUBKEY>` 替换为完整公钥行）：
```bash
K='<PUBKEY>'
sudo mkdir -p /home/ubuntu/.ssh /root/.ssh && sudo chmod 700 /home/ubuntu/.ssh /root/.ssh
echo "$K" | sudo tee /home/ubuntu/.ssh/authorized_keys > /dev/null
echo "$K" | sudo tee /root/.ssh/authorized_keys > /dev/null
sudo chmod 600 /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
sudo chown -R ubuntu:ubuntu /home/ubuntu/.ssh
echo '=== UBUNTU ==='; sudo cat /home/ubuntu/.ssh/authorized_keys
echo '=== ROOT ==='; sudo cat /root/.ssh/authorized_keys
echo '=== PERMS ==='; sudo ls -la /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
```

### 第 5 步：验证 SSH 配置

注入后复查 sshd 有效配置（只读），确认公钥认证生效：

```bash
sudo sshd -T 2>/dev/null | grep -iE '^(pubkeyauthentication|permitrootlogin|passwordauthentication|port|authorizedkeysfile|authenticationmethods)'
```

确认以下配置项：
- `pubkeyauthentication yes` — 公钥认证开启
- `permitrootlogin yes` — 允许 root 登录
- `port 22` — SSH 端口
- `authenticationmethods any` — 不限制认证方式

若 PubkeyAuthentication 为 no，通过 TAT 修改 `/etc/ssh/sshd_config` 并重启 SSH 服务（需用户确认）。

### 第 6 步：检查防火墙拦截

确认部署常用端口放通，避免远程部署被拦截：

| 端口 | 协议 | 用途 | 部署影响 |
|------|------|------|----------|
| 22 | TCP | SSH 登录 | 外部 SSH 部署通道 |
| 80 | TCP | HTTP | Web 作品访问 |
| 443 | TCP | HTTPS | HTTPS 作品访问 |
| ALL | ICMP | Ping | 连通性测试 |

检查要点：
- 所有规则是否为 ACCEPT，无 DROP/REJECT 拦截规则
- 22/80/443 是否对 0.0.0.0/0 放通（外部可访问）
- 若作品需非标准端口（如 3000、8080），询问用户是否需要添加防火墙规则

### 第 7 步：交付报告

输出完整报告，包含：

1. **公钥白名单核对表**：实例 / IP / 域名 / ubuntu 写入 / root 写入 / 公钥 comment
2. **SSH 登录通道状态**：服务状态 / 监听端口 / 公钥认证 / root 登录 / AuthorizedKeysFile
3. **防火墙规则**：端口 / 协议 / 放通来源 / 用途 / 部署影响
4. **外部部署可用性结论**：✅ 就绪 或 ⚠️ 需处理项
5. **登录方式示例**：
   ```bash
   ssh -i <对应私钥> ubuntu@<IP>
   ssh -i <对应私钥> root@<IP>
   ```
6. **安全提醒**：若 PasswordAuthentication 仍开启，提示可后续关闭以纯公钥白名单访问

## 常见报错速查

### 报错一：SSH 登录被拒 / 公钥不生效 / 部署卡在第一步

**典型现象**（用户或外部人员反馈）：
- 「22 端口通、SSH 服务正常」
- 「本地正确送出了公钥（SHA256:... 指纹）」
- 「服务端拒绝——authorized_keys 里没有这把钥匙」
- SSH 登录不进服务器，部署无法开始

**根因（按概率排序）**：
1. **目标用户 authorized_keys 为空或不含该公钥** —— 最高频。公钥从未写入服务器，或只写了一个用户（如只写 root 没写 ubuntu），外部人员用了另一个用户名登录
2. 本地送的是**公钥指纹**（SHA256:...）而非完整公钥行，或私钥与已关联公钥不成对
3. SSH 监听在**非默认端口**（如 2222），外部连接未带 `-p`
4. `sshd_config.d/*.conf` 里的 Include 覆盖配置改变了 PubkeyAuthentication / PasswordAuthentication / Port

**排查动作**（只读，先查后改）：
1. `sudo cat /home/ubuntu/.ssh/authorized_keys` 和 `sudo cat /root/.ssh/authorized_keys` —— 看目标公钥在不在、两用户是否一致
2. `sudo ss -tlnp | grep ssh` —— 确认监听端口（默认 22 还是自定义）
3. `sudo sshd -T | grep -iE 'pubkey|permitroot|passwordauth|port|authorizedkeysfile|authenticationmethods'` —— 看 sshd 有效配置
4. `sudo cat /etc/ssh/sshd_config.d/*.conf` —— 排除 Include 覆盖
5. `describe_firewall_rules` —— 确认 22 对 0.0.0.0/0 放通

**修复**：
- authorized_keys 为空/缺公钥 → 按第 4 步覆盖注入，ubuntu + root **双用户都要写入**（腾讯云 Ubuntu 镜像云控制台绑定密钥默认写入 ubuntu 用户，外部人员可能用 root 或其他用户名登录，双写避免踩坑）
- 非默认端口 → 告知外部人员在 ssh 命令加 `-p <端口>`
- Include 覆盖导致认证关闭 → 需用户确认后修改配置并重启 SSH

**口径**：排查时明确回答用户三件事 —— ①公钥到底关联上没有 ②防火墙满不满足部署条件 ③用的是默认端口还是其他端口。

### 关于腾讯云控制台「SSH 密钥对绑定」的坑

- 在运行中的实例上点控制台「绑定 SSH 密钥」，密钥**不会立即生效**，需「关机 → 绑定 → 开机」才写入系统
- 本技能用 TAT 直接写 authorized_keys，**无需重启实例**，是更快的替代方案
- 控制台绑定密钥默认写入 ubuntu 用户；若外部人员用 root 登录会失败，仍需按第 4 步双用户写入

## 安全分级

| 风险等级 | 操作 | 确认要求 |
|:--------:|------|----------|
| 🟢 低 | 查询实例、查询 SSH 配置、查询防火墙、验证 sshd -T | 直接执行 |
| 🟡 中 | 注入公钥、修改 sshd_config、重启 SSH 服务、添加防火墙规则 | 需用户确认 |

## 关键约束

- **先查后改**：任何修改前先 Describe 查询当前状态，不盲目操作
- **使用真实 ID**：InstanceId 从 describe_instances 获取，不臆造
- **Lighthouse ≠ CVM**：不混用两个产品的 API
- **公钥内容逐字节匹配**：注入后复查 authorized_keys 内容与用户原始提供一致
- **不暴露密钥**：不向用户展示腾讯云 token、AK/SK 或其他密钥
