# ui-stream

[![CI](https://github.com/0RAJA/ui-stream/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/0RAJA/ui-stream/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/ui-stream?include_prereleases=true)](https://pypi.org/project/ui-stream/)
[![License: MIT](https://img.shields.io/github/license/0RAJA/ui-stream)](https://github.com/0RAJA/ui-stream/blob/main/LICENSE)

[English](https://github.com/0RAJA/ui-stream/blob/main/README.en.md) · [文档](https://github.com/0RAJA/ui-stream/blob/main/docs/README.md) · [CI](https://github.com/0RAJA/ui-stream/actions/workflows/ci.yml)

**后台任务的 UI 进度流：实时展示、有界归档、先提交结果再通知结束。**

进度通知中断，不应该让业务任务失败；但在结果真正提交之前，也不应该告诉 UI 任务已经完成。

ui-stream 为已有后台任务和业务存储的 Python 应用协调这两条链路。**核心零第三方依赖，存储与任务生命周期由宿主掌控。**

![组件边界：任务调用 Runtime，宿主实现三个端口，UI 读取实时尾流和快照](https://raw.githubusercontent.com/0RAJA/ui-stream/main/docs/diagrams/architecture.png)

## 快速开始

需要 Python ≥3.11 和已启用的虚拟环境，安装后的 import 名为 `ui_stream`：

```sh
python -m pip install ui-stream
```

用仓库内的 [Counter](https://github.com/0RAJA/ui-stream/blob/main/examples/counter.py) 看一次完整执行。从**源码仓库根目录**安装并运行：

```sh
python -m pip install --no-deps .
python -m examples.counter
```

```python
from ui_stream import StreamPolicy
from examples.counter import make_counter

runtime, channel, store = make_counter(policy=StreamPolicy(checkpoint_event_count=1))
runtime.send(4)
runtime.send(9)
runtime.finish(status="DONE", completion=13)
assert store.snapshot.latest == 9 and store.snapshot.result == 13
```

进度快照是 9，业务最终结果是 13，两者独立。Counter 使用内存（进程退出即丢失）和自定义 `DONE` 终态；默认 JSON codec 使用 `SUCCESS` / `FAILED`。

想在浏览器中体验断连、刷新和故障恢复？运行 [SQLite Demo](https://github.com/0RAJA/ui-stream/blob/main/demos/sqlite/README.md)（macOS/Linux）。示例与 Demo 使用独立演示数据，不随 wheel/sdist 分发。

## 设计原则

- **进度与结果分离**：实时发布可以降级，进度缓冲有容量上限；完整性状态独立于业务成功或失败。
- **提交先于通知**：`finish()` 先通过宿主事务保存归档尾部、终态和最终结果，再尝试发送结束通知。提交失败向宿主传播；提交后的通知失败不会撤销结果。
- **组合优于继承**：Runtime 协调三个可替换端口，不接管任务执行、业务模型或持久化方案。

## 接入自己的应用

创建一次 execution 后，组装 `StreamRuntime` 和三个端口，无需继承 Runtime。

| 端口 | 职责 |
| --- | --- |
| `EventCodec` | 构造事件并编码计量 |
| `LivePublisher` | 发布实时事件 |
| `ArchiveStore` | 分批保存进度，并原子提交最终结果 |

宿主负责调度、授权、事务、执行身份校验（防止旧执行覆盖新结果）、重试、HTTP、快照查询与重连衔接。核心同步执行，不保证完整事件历史、断线无损或恰好一次投递。若只需要把迭代器发给浏览器，现有 SSE 框架通常已足够。

[架构与接入流程](https://github.com/0RAJA/ui-stream/blob/main/docs/architecture.md) · [API](https://github.com/0RAJA/ui-stream/blob/main/docs/api.md) · [方案选型](https://github.com/0RAJA/ui-stream/blob/main/docs/comparison.md)

## 安装范围

| 安装范围 | 用途与依赖 |
| --- | --- |
| 核心 wheel | 标准库；Runtime、端口、归档辅助函数和同步 SSE 响应体 |
| `[json]` | 默认 JSON 事件/codec 与 Redis 游标 reader；Pydantic ≥2.10,<3 |
| `[redis]` | 另含 Redis 实时存储适配器；Pydantic ≥2.10,<3，redis-py ≥3.5.3 |

`0.1.x` 补丁版本保持已文档化的公开 API、端口协议与配置语义兼容。不兼容调整使用新的 `0.x` 次版本，并提供迁移说明。

[性能图表](https://github.com/0RAJA/ui-stream/blob/main/docs/performance.md) · [迁移](https://github.com/0RAJA/ui-stream/blob/main/docs/migration.md) · [变更](https://github.com/0RAJA/ui-stream/blob/main/CHANGELOG.md) · [贡献](https://github.com/0RAJA/ui-stream/blob/main/CONTRIBUTING.md) · [安全](https://github.com/0RAJA/ui-stream/blob/main/SECURITY.md) · [发布](https://github.com/0RAJA/ui-stream/blob/main/docs/releasing.md)

CI 覆盖 Python 3.11–3.14 / Linux、macOS，以及质量、安全与分发检查；[检查范围](https://github.com/0RAJA/ui-stream/blob/main/CONTRIBUTING.md#开发验证)。
[MIT 完整许可证](https://github.com/0RAJA/ui-stream/blob/main/LICENSE) · [来源与上游声明说明](https://github.com/0RAJA/ui-stream/blob/main/docs/license.md)
