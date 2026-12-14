# GTNH-OC-AE-Controller Backend

面向 **GTNH / OpenComputers / Applied Energistics** 场景的轻量级 HTTP 后端服务，使用 **Zig 0.17.1** 编写，提供命名空间申请与鉴权、对象/数组型 JSON 资源管理、LRU 缓存以及定时持久化存储能力。

## 设计概览

服务采用三层结构，适合轻量、专用、数据规模较小的部署场景：

1. **申请层**：创建命名空间并返回访问地址与鉴权令牌。
2. **鉴权层**：校验请求头中的 `ocaetoken`，并结合命名空间有效期控制访问。
3. **数据层**：将 JSON 资源缓存在内存中，支持 LRU 淘汰、定时回写与退出清理。

## 特性

- 命名空间申请、租期管理、持久化与过期清理
- 基于 `ocaetoken` 的受限资源鉴权与申请接口单 IP 限流
- 基于 `httpz` 的 HTTP 服务，内置 CORS 支持
- 命名空间级资源隔离，支持对象型与数组型 JSON 资源的增删改查
- 本地文件持久化 + 通用 LRU 缓存 + 后台定时回写

## 项目结构

- `src/main.zig`：程序入口，负责加载配置、初始化服务与注册路由
- `src/config.zig`：配置读取与默认配置生成
- `src/namespace.zig`：命名空间生命周期管理、持久化与清理
- `src/apply_handler.zig`：命名空间申请与限流处理
- `src/object_handler.zig`：对象型 JSON 资源处理
- `src/array_handler.zig`：数组型 JSON 资源处理
- `src/json_data.zig`：JSON 数据抽象与本地文件存储实现
- `src/lru.zig`：通用 LRU 缓存
- `src/timer.zig`：后台定时器
- `src/cors.zig`：CORS 中间件封装

## 运行

### Docker

镜像体积约 **10MB**，适合快速拉取与部署。

直接运行：

```bash
docker run -d --name oc-ae-backend -p 16500:16500 ghcr.io/smileyik/gtnh-oc-ae-controller:zig-backend
```

如需持久化数据，可挂载数据目录（按需调整容器内路径）：

```bash
docker run -d --name oc-ae-backend \
  -p 16500:16500 \
  -v $(pwd)/data:/app/data \
  ghcr.io/smileyik/gtnh-oc-ae-controller:zig-backend
```

使用 [docker-compose.yml](./docker-compose.yml) 启动 (在本目录中就有, 可以直接复制下来)：

```bash
docker compose up -d
```

### 预编译二进制

前往 [Releases](https://github.com/SmileYik/GTNH-OC-AE-Controller/releases) 页面找到 **zig-backend** 发行版本，下载对应平台的压缩包。

产物命名格式为：`zig-oc-ae-backend-{架构}-{系统}-{ABI}`，常见包名如下：

- **Windows (x86_64)**：`zig-oc-ae-backend-x86_64-windows-gnu`
- **Linux (x86_64)**：
  - `zig-oc-ae-backend-x86_64-linux-gnu`
  - `zig-oc-ae-backend-x86_64-linux-musl`

解压后在终端中直接运行可执行文件即可（`./oc_ae_backend`）。

### 手动构建

#### 环境要求

* Zig **0.17.1**
* 可访问依赖源的网络环境（首次拉取 `httpz` 依赖时需要）

#### 构建与启动

```bash
# 首次拉取依赖
zig build --fetch

# 编译
zig build

# 编译并运行
zig build run

```

程序启动后会监听配置端口；若配置文件不存在，会自动生成默认配置。

## 配置说明

配置文件路径读取顺序：

1. 环境变量 `OC_AE_BACKEND_CONFIG`
2. 默认路径 `./config.json`

完整配置定义见 [src/config.zig](./src/config.zig)。默认配置示例如下：

```json
{
  "port": 16500,
  "lru_capacity": 16,
  "url_prefix": "/ocae",
  "mode": "json",
  "json_data_path": "./data",
  "saver_period_second": 60,
  "namespace": {
    "mode": "json",
    "json_file": "./data/namespaces.json",
    "rental_period_seconds": 604800,
    "namespace_length": 32,
    "token_length": 32,
    "secure_random": true,
    "candidate": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_"
  },
  "apply_handler": {
    "url_prefix": "",
    "max_request_count": 1,
    "max_request_count_period_ms": 60000
  }
}

```

### 常用配置项

| 配置项                                    | 说明                                          | 默认值                  |
| :---------------------------------------- | :-------------------------------------------- | :---------------------- |
| `port`                                    | HTTP 监听端口                                 | `16500`                 |
| `lru_capacity`                            | 缓存容量上限                                  | `16`                    |
| `url_prefix`                              | 除申请接口外的资源路由前缀                    | `"/ocae"`               |
| `mode` / `namespace.mode`                 | 存储模式                                      | `"json"`                |
| `json_data_path`                          | 业务 JSON 数据存储目录                        | `"./data"`              |
| `saver_period_second`                     | 后台定时回写间隔（秒）                        | `60`                    |
| `namespace.json_file`                     | 命名空间持久化文件路径                        | `"./data/namespaces.json"` |
| `namespace.rental_period_seconds`         | 命名空间有效期（秒）                          | `604800`（7 天）        |
| `namespace.namespace_length` / `token_length` | 生成的命名空间 ID 与 Token 长度               | `32`                    |
| `namespace.secure_random`                 | 是否使用安全随机数生成 ID 与 Token            | `true`                  |
| `apply_handler.max_request_count`         | 限流窗口内单 IP 最大申请次数                  | `1`                     |
| `apply_handler.max_request_count_period_ms` | 限流时间窗口（毫秒），`0` 表示关闭限流        | `60000`                 |

## 路由与鉴权

### 鉴权方式

除申请接口外，访问受限资源接口时需在请求头中携带命名空间申请返回的令牌：

```http
ocaetoken: <token>
```

### 1. 申请命名空间

```http
GET /apply
```

响应示例：

```json
{
  "code": "200",
  "message": "success",
  "data": {
    "url": "/ocae/<namespace>",
    "token": "<token>"
  }
}
```

### 2. 对象型资源

内置资源名：`task`、`items`、`essentia`、`fluids`。

```http
GET /ocae/:namespace/<name>
PUT /ocae/:namespace/<name>
```

### 3. 数组型资源

内置资源名：`cpus`。

```http
GET    /ocae/:namespace/cpus
PUT    /ocae/:namespace/cpus

GET    /ocae/:namespace/cpus/:id
PUT    /ocae/:namespace/cpus/:id
DELETE /ocae/:namespace/cpus/:id
```

## 数据存储与持久化

* 命名空间数据保存在 `namespace.json_file`。
* 各命名空间下的业务资源保存在 `json_data_path` 对应目录中。
* 内存中的缓存会在 **LRU 淘汰**、**定时回写周期到达** 以及 **服务优雅退出清理** 时写回磁盘。

## 注意事项

* 申请接口的限流依赖 `x-forwarded-for` 请求头；若服务直接暴露在公网且前方没有可信反向代理，请求头可被伪造，请谨慎评估部署方式。
* 当前存储基于 JSON 文件，适合轻量结构化数据，不适用于高并发强事务场景。
* 请确保配置目录、数据目录及对应文件具有读写权限。

## 许可证

MIT