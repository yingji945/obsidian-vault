---
created: 2026-12-23
updated: 2026-12-23
tags: [技能库, Hermes运维, 部署, docker, 容器]
---

# Hermes 部署与重建手册（腾讯云 CVM · 双容器）

> 从 memory 搬来的（2026-12-23 清理 memory 时迁移，memory 里只留一行指针）。
> 相关：[[Hermes双容器Gateway冲突排查]] · [[Hermes多模型路由配置方案]] · [[Obsidian多端同步方案]]

## 一、机器与路径

| 项 | 值 |
|:--|:--|
| 宿主机 | 腾讯云 CVM，`VM-0-11-ubuntu` |
| 容器 | **两个**：`hermes`（跑 gateway）+ `dashboard`，**共享 `/opt/data`** |
| compose 文件 | 宿主机 `/home/ubuntu/hermes/docker-compose.yml` |
| 镜像 | 两个容器都是 `nousresearch/hermes-agent:latest` → **`docker compose pull` 即升级** |
| 数据目录 | 容器内 `/opt/data` = 宿主机 `/home/ubuntu/hermes/data/` |

## 二、🔴 重建容器的三条坑（顺序别错）

| # | 坑 | 做法 |
|:-:|:--|:--|
| 1 | **`docker compose up -d` 重建会截断 `.env`**（飞书凭据丢）| **重建前先备份 `.env`**；失败从 `.env.bak-*` 恢复 |
| 2 | dashboard 不跑 gateway | 必须挂 `dashboard-gateway-state.json`（`desired=stopped`）**+ compose 重建**；`NO_SUPERVISE` **无效** |
| 3 | 依赖不在镜像里 | 手动 `uv pip install --target /opt/data/home/.local/lib/python3.13/site-packages` |

## 三、操作约定

- **脚本写到 `/opt/data/`（= 宿主机 `/home/ubuntu/hermes/data/`），由用户自己在宿主机跑** —— 不要给含换行的内联 `python -c` / `sed`（粘贴会断）。
- **每条命令要标明「宿主机」还是「容器内」**，否则容易跑错环境。
- Mac 上 SSH 中断用 **⌃C**，不是 ⌘C。
- CLI 路径：容器内 `/opt/hermes/bin/hermes`；配置 `/opt/data/config.yaml`；凭据 `/opt/data/.env`。

## 四、容器/进程拓扑（排查用）

- Hermes 容器 IP `172.18.0.2` / dashboard `172.18.0.3`
- 状态库 `/opt/data/state.db`（SQLite：sessions / messages，含 token 用量）
- 日志 `/opt/data/logs/`（`agent.log*`、`gateway.log` 等，5MB×4 轮转）
- cron 定义 `/opt/data/cron/jobs.json`，输出 `/opt/data/cron/output/`

## 五、升级/体检常用命令

```bash
# 宿主机
cd /home/ubuntu/hermes && docker compose pull && docker compose up -d
# 容器内
/opt/hermes/bin/hermes doctor
/opt/hermes/bin/hermes insights      # 近 30 天用量
```
