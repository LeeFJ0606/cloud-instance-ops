# Cloud Instance Ops

[English](./README.md) | [简体中文](./README.zh-CN.md)

一个面向 Codex、OpenClaw、Claude Code 的通用云主机运维 skill。它通过 SSH 和官方云 CLI 来完成 Linux 实例、AWS EC2、阿里云 ECS 的安全操作，并在访问受限、部署验收、权限不足等场景下给出清晰可执行的下一步。

`cloud-instance-ops` 的重点不是“无脑帮你连上机器”，而是在真实授权边界内，帮助 agent 像一个谨慎的工程师一样工作：先探测、再判断、后执行；能做就稳妥做，不能做就明确说明为什么被卡住。

## 这个项目有什么价值

- **SSH / CLI 优先**：针对 Linux 主机、AWS EC2、阿里云 ECS 的日常操作做了优化。
- **默认安全**：优先做只读检查，再做有副作用的变更。
- **失败语义清晰**：统一返回 `ok`、`blocked`、`denied`、`needs_user`、`unsupported`，方便 agent 和人工协作。
- **部署验收意识强**：不仅检查服务是否启动，还会检查请求、产物、重复调用是否都正常。
- **可复用性高**：核心逻辑沉淀在 Markdown 和 Python 脚本中，可以跨不同 agent 运行时复用。

## 仓库里有什么

- `SKILL.md`：主操作协议和完整工作流
- `agents/openai.yaml`：Codex 侧元数据
- `references/`：AWS、阿里云、Linux、受限访问、共享运行时、模型部署等专题说明
- `scripts/`：预检、SSH 探测、密码 SSH 复用、产物检查、结果标准化等辅助脚本

## 典型使用场景

- 通过 SSH、密码 SSH、`ProxyJump` 或堡垒机连接 Linux 实例
- 在改动前先检查日志、服务状态、端口占用、进程情况
- 通过 AWS CLI 或阿里云 CLI 做安全的实例级状态检查
- 诊断 SSO、MFA、审批、VPN、IP 白名单导致的访问阻塞
- 部署模型或 API，并用证据链完成验收，而不是只看“端口起来了”

## 快速开始

### 1. 保持 skill 目录完整

```text
cloud-instance-ops/
├── SKILL.md
├── agents/openai.yaml
├── references/
└── scripts/
```

### 2. 先做一次本地预检

```bash
python3 scripts/preflight.py \
  --cloud generic \
  --action inspect \
  --host 10.0.0.8 \
  --check-port
```

### 3. 在执行真实操作前先探测 SSH

```bash
python3 scripts/ssh_probe.py \
  --host 10.0.0.8 \
  --user ubuntu \
  --identity-file ~/.ssh/prod.pem
```

### 4. 把失败结果标准化为稳定输出

```bash
python3 scripts/normalize_result.py \
  --exit-code 255 \
  --stderr 'Permission denied (publickey)' \
  --command 'ssh -i ~/.ssh/prod.pem ubuntu@10.0.0.8'
```

## 输出示例

```json
{
  "status": "blocked",
  "reason": "The current environment cannot complete the command with the available network or credentials.",
  "next_step": "Fix the access path, refresh credentials, or use the approved bastion/VPN flow, then retry.",
  "evidence": {
    "command": "ssh -i ~/.ssh/prod.pem ubuntu@10.0.0.8",
    "exit_code": 255,
    "stdout": "",
    "stderr": "Permission denied (publickey)"
  }
}
```

## 设计原则

- 不绕过 MFA、SSO、验证码、审批流和最小权限控制。
- 不因为“服务进程起来了”就宣称部署成功。
- 在没有确认目标身份、端口归属、依赖冲突前，不贸然修改共享运行时。
- 如果任务被卡住，要给出最小可执行的下一步，而不是模糊描述。

## 仓库结构

```text
cloud-instance-ops/
├── README.md
├── README.zh-CN.md
├── LICENSE
├── SKILL.md
├── agents/
├── docs/
├── references/
└── scripts/
```

## 兼容环境

- Codex
- OpenClaw
- Claude Code
- 通用 SSH 与云 CLI 运维场景

## 项目首页

仓库包含一个适合 GitHub Pages 的轻量首页草稿：`docs/index.html`。现在首页会同时展示英文和中文简介，方便国内外读者快速理解项目价值。

## 许可证

MIT
