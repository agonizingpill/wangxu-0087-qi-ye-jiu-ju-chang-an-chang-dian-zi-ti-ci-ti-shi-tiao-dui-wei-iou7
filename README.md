# 启页 · 旧剧场暗场电子提词提示条对位

松廊旧剧场一位舞监和三名暗场技师使用 `第二幕提词位置校准.csv` 对照换幕信号、角色专屏和布位。看似同步的提示条可能整体滞后；临时改 cue 后旧回看易被混用；已撤载屏不能替代角色屏。启页保存值班窗口、角色物理位置、幕前序列、演员侧实际复演，并给舞监提供可比对的已签校准。所有剧情与信号为合成。

## 启动

```bash
cp .env.example .env
docker compose up -d --build --wait
docker compose exec -T backend python -m scripts.seed_demo
curl -fsS http://localhost:18666/health
```

网关、API、数据库为 18666/19666/18166。五服务为 Nginx、FastAPI、DTW worker、PostgreSQL 与 Redis。接口说明见 `/openapi.json`。本地安装 requirements，设置 `DATABASE_URL`、`REDIS_URL`、`PROJECT_ID`、`JWT_SECRET`，运行 `uvicorn main:app` 和 `python -m core.queue_worker`。业务和约束在后端的 domain 与 migrations。播种有一台次、屏位和初始 cue。MIT License。

主管 `admin / admin-wangxu-demo` 安排台次和签认。技师 `operator / operator-wangxu-demo` 在值班窗里采暗场复演。观察员 `viewer / viewer-wangxu-demo` 核对 cue 修订与实际映射。登录 `/auth/login` 获取 JWT Bearer。

## 复演

1. 16:00 读取松廊第二幕 `PINE-DARK`，核对守夜者提示载屏 `SCREEN-PINE` 的左翼位置。
2. 16:15 录入 cue 灯光信号的有序毫秒与强度，并排技师本台有效时窗。
3. 16:30 在暗场实录同期角色侧提示条，检查开场前时窗或借别台次载屏均无效。
4. 16:45 得到逐点最短扭曲路径与中位滞后，延迟超过本台上限时退回。
5. 17:00 修改 cue 版次，原测序列仍可查，签入新版时拒绝。
6. 17:30 撤换屏位时重新核实角色和左翼，新录暗场测迹。
7. 17:45 独立舞监核实有效值班窗和通用形状公差后，签明 cue 及测迹版本。

动态时间扭曲使用强度绝对差、相对时间差和非对角移动代价；轨迹给出两侧取样索引和滞后。签署要求非负滞后不超过台次上限、最大抖动不超过 45 ms、平均代价不超过 0.20。状态由有效时窗、关闭时间、cue 修订和版本签单推导。

## 目录结构

```text
├── backend/                 FastAPI 应用、业务处理和后台任务
│   ├── main.py              应用入口，注册 API 路由并在启动时执行数据库迁移
│   ├── Dockerfile           构建 API 和 worker 共用的 Python 镜像
│   ├── requirements.txt     Python 依赖清单
│   ├── core/                运行配置、权限、数据库、审计与任务队列
│   │   ├── config.py        读取数据库、Redis 和应用运行配置
│   │   ├── auth_routes.py   登录和身份查询接口
│   │   ├── jobs.py          后台任务入队与状态查询
│   │   └── queue_worker.py  从 PostgreSQL 取任务，执行后记录结果并更新 Redis 心跳
│   ├── domain/              剧场值班窗口、角色专屏、提示条复演与现场签验
│   │   ├── routes.py        业务 API 的路由入口
│   │   ├── rosters.py       登记演员位置、角色屏和实际值班窗口
│   │   ├── cues.py          录入幕前提示条和复演序列
│   │   ├── alignment.py     用动态时间规整对比计划与实演提示条
│   │   ├── approvals.py     结合现场复演和物理位置签发对位验收
│   │   ├── tasks.py         为 worker 注册本项目的异步任务
│   │   └── seed.py          准备业务演示数据
│   ├── migrations/          按编号执行的 PostgreSQL 迁移，覆盖演出位置、提示序列和对位验收
│   │   └── 001_core.sql     创建账号、审计事件和任务队列表
│   └── scripts/             演示环境初始化命令
│       └── seed_demo.py     初始化演示账号并导入业务样例
├── gateway/                 Nginx 网关配置
│   └── default.conf         转发 HTTP 请求到 API，并限制登录频率
├── .env.example             本地启动所需的环境变量示例
└── docker-compose.yml       编排网关、API、worker、PostgreSQL 与 Redis
```
