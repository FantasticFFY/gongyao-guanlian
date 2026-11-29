# 公钥关联

中文名「公钥关联」，原名 `remote-deploy`。WorkBuddy 技能：为腾讯云 Lighthouse 轻量应用服务器关联 SSH 公钥白名单，并验证外部人员远程部署可用性。

## 用途

用户给出公钥、实例名、IP、域名后，自动完成：

- 匹配 Lighthouse 实例，查询 SSH 现状与防火墙规则（先查后改）
- 将公钥写入 ubuntu / root 双用户的 `authorized_keys`，设置正确权限
- 复核 `sshd -T` 有效配置，确认公钥认证生效
- 输出部署可用性报告

## 文件

- `SKILL.md` — 技能定义：输入格式、7 步工作流程、常见报错速查、安全分级、关键约束

## 触发词

远程部署 / 关联公钥 / 公钥白名单 / SSH 登录 / 外部人员部署 / 检查防火墙 / 部署就绪

## 安装

将 `SKILL.md` 放入 `~/.workbuddy/skills/remote-deploy/` 目录即可。
