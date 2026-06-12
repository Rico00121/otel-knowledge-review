# OpenTelemetry 知识回顾

这个文件夹整理了我们这次围绕 `l9gpu`、OpenTelemetry、Prometheus、dcgm-exporter 和 vmagent 讨论过的核心概念，方便你专注回顾当前 k3s GPU telemetry demo 需要理解的部分。

## 一句话模型

OpenTelemetry 不是数据库，也不是 Grafana。它是一套观测数据标准和实现生态，用来统一生成、传输、处理 metrics、logs、traces。

![OpenTelemetry 总览](./diagrams/otel-pipeline.svg)

在你的 k3s GPU 场景里，最常见的链路是：

```text
l9gpu / dcgm-exporter
  -> OTel Collector 或 vmagent
  -> Prometheus / VictoriaMetrics 等指标后端
  -> Grafana
```

## 核心概念

| 概念 | 它是什么 | 在你的场景里怎么对应 |
|---|---|---|
| 观测数据（Telemetry） | 观测数据的统称 | GPU 利用率、显存、错误事件、日志 |
| 指标（Metrics） | 数值型时间序列数据 | `gpu.utilization`、DCGM 指标 |
| 日志（Logs） | 事件和文本记录 | GPU snapshot、错误日志 |
| 链路追踪（Traces） | 请求路径和耗时数据 | 请求经过哪些服务、每段耗时，当前 demo 不是重点 |
| 代理/埋点（Agent / Instrumentation） | 产生数据的一端 | `l9gpu`、应用 SDK、dcgm-exporter |
| OTLP | OpenTelemetry Protocol | `l9gpu` 把数据 push 给 Collector 用的协议 |
| OTel Collector | 接收、处理、转发 telemetry 的中间层 | 接收 `l9gpu` OTLP，转换成 Prometheus 可抓的指标 |
| 后端（Backend） | 最终存储和查询数据的系统 | Prometheus、VictoriaMetrics 等 |
| Grafana | 展示和查询 UI | 从 Prometheus/VictoriaMetrics 查数据画图 |

## OpenTelemetry 是什么

OpenTelemetry 同时是：

```text
规范:
  定义 metrics/logs/traces 的数据模型、字段命名、语义约定

协议:
  OTLP，常见端口是 4317(gRPC) 和 4318(HTTP)

SDK/API:
  Python、Go、Java、Node.js 等语言实现

Collector:
  一个可部署的进程，用 receiver / processor / exporter 组织数据管道
```

它不是：

```text
不是 Prometheus
不是 Grafana
不是数据库
不是单纯日志系统
```

它更像是一套统一的 telemetry 语言和管道。

## OTLP 推送（Push）

`OTLP push` 的意思是：产生数据的一方主动把数据发出去。

![Push 和 Pull 对比](./diagrams/push-vs-pull.svg)

Prometheus 传统模式是 pull：

```text
Prometheus -> GET /metrics -> target
```

OTLP 是 push：

```text
l9gpu -> POST /v1/metrics -> OTel Collector
```

OTLP/HTTP 的请求大概长这样：

```http
POST /v1/metrics HTTP/1.1
Host: otelcol.monitoring.svc.cluster.local:4318
Content-Type: application/x-protobuf

<protobuf binary payload>
```

常见路径：

```text
/v1/metrics
/v1/logs
/v1/traces
```

常见端口：

```text
4317 = OTLP/gRPC
4318 = OTLP/HTTP
```

## 为什么叫 OTEL_EXPORTER_OTLP_ENDPOINT

这个环境变量是从发送方视角命名的。

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otelcol.monitoring.svc.cluster.local:4318
```

拆开理解：

```text
OTEL        OpenTelemetry
EXPORTER    当前进程里的导出器
OTLP        使用 OTLP 协议
ENDPOINT    要发往的目标地址
```

这里的 exporter 指的是 `l9gpu` 进程里的 OTLP exporter，不是 Collector 里的 exporter。

对应关系：

```text
l9gpu 里的 OTLP exporter
  -> OTEL_EXPORTER_OTLP_ENDPOINT=http://otelcol:4318

Collector 里的 OTLP receiver
  -> receivers.otlp.protocols.http.endpoint=0.0.0.0:4318
```

一个是客户端目标地址，一个是服务端监听地址。

## Collector 的三段式管道

OTel Collector 的核心模型是：

```text
receiver -> processor -> exporter
```

![Collector Pipeline](./diagrams/collector-pipeline.svg)

### 接收器（Receiver）

Receiver 负责从外部世界接收数据，并转成 Collector 内部的 OTel 数据模型。

例子：

```text
otlp receiver:
  接收 OTLP protobuf

prometheus receiver:
  scrape /metrics
  解析 Prometheus text/openmetrics
  转成 OTel metrics
```

### 处理器（Processor）

Processor 只处理已经进入 Collector 内部的 OTel 数据模型。

它做的是：

```text
batch
memory_limiter
filter
attributes
resource
transform
k8sattributes
```

它不做：

```text
监听端口
scrape HTTP
解析 Prometheus 文本
连接后端
暴露 /metrics
```

可以把职责记成：

```text
receiver:  外部格式 -> OTel
processor: OTel -> OTel
exporter:  OTel -> 外部格式/后端
```

### 导出器（Exporter）

Exporter 负责把 Collector 内部的 OTel 数据发出去。

常见例子：

```text
debug exporter:
  打印到 Collector 日志

prometheus exporter:
  暴露 /metrics，给 Prometheus scrape

prometheusremotewrite exporter:
  remote_write 到 Prometheus-compatible 后端

otlphttp exporter:
  再发给另一个 OTLP backend 或 gateway
```

## l9gpu、dcgm-exporter、Prometheus 的关系

这几个组件很容易混：

```text
l9gpu:
  主动采集 GPU/NVML/K8s 信息
  默认更像 OTLP emitter
  可以 sink=stdout 做本地验证

dcgm-exporter:
  暴露 Prometheus /metrics
  通常由 Prometheus 或 OTel Collector prometheus receiver 去 scrape

Prometheus:
  指标数据库和查询引擎
  传统工作方式是 scrape /metrics
  不是 OTLP endpoint
```

所以不要这样理解：

```text
l9gpu -> Prometheus
```

更常见是：

```text
l9gpu -> OTel Collector -> Prometheus
```

而 dcgm-exporter 常见是：

```text
dcgm-exporter -> Prometheus scrape
```

或者：

```text
dcgm-exporter -> OTel Collector prometheus receiver -> 后端
```

## vmagent 和 OTel Collector 的关系

vmagent 和 OTel Collector 有重叠，但边界不同。

![vmagent 和 OTel Collector 对比](./diagrams/vmagent-vs-otelcol.svg)

| 能力 | vmagent | OTel Collector |
|---|---|---|
| scrape `/metrics` | 很擅长 | 支持，通过 Prometheus receiver |
| remote_write | 核心能力 | 支持，通过 exporter |
| OTLP metrics | 支持 ingestion 场景 | 核心协议之一 |
| logs | 不是主要目标 | 支持 |
| traces | 不是主要目标 | 支持 |
| 数据模型 | Prometheus/VictoriaMetrics 语义为主 | OTel data model 为主 |
| 适合场景 | 指标采集、转发、remote_write、VictoriaMetrics 生态 | 通用 telemetry 管道，metrics/logs/traces |

一句话：

```text
vmagent 是 metrics 领域里更轻、更贴近 Prometheus/VictoriaMetrics 的 collector。
OTel Collector 是更通用的观测数据 collector。
```

如果你只处理 dcgm-exporter 这类 `/metrics` 指标：

```text
dcgm-exporter -> vmagent -> VictoriaMetrics
```

很自然。

如果你处理 `l9gpu` 这种 OTLP 数据，或者还要 logs/traces：

```text
l9gpu -> OTel Collector -> 后端
```

更自然。

## 为什么多个 agent 复用同一个 Collector

多个 agent 复用 Collector 的核心价值是：把“数据怎么发、怎么处理、发到哪里”从每个 agent 里抽出来，集中管理。

好处：

```text
统一出口:
  agent 只知道 otelcol:4318，不需要知道后端地址

统一认证:
  后端 token 只放 Collector，不放每个 agent

统一加标签:
  cluster、node、environment、team 等标签集中补

统一过滤/降采样:
  drop 高基数字段，过滤无用指标，做 batch

统一重试/缓冲:
  后端短暂不可用时，Collector 负责 retry/queue

一份数据发多个后端:
  同一份 telemetry 可以同时发 debug、Prometheus、远端后端

协议转换:
  OTLP push -> Prometheus scrape / remote_write
```

坏处：

```text
多一个组件要运维
可能成为瓶颈
单副本时可能成为单点故障
多一跳会增加延迟
配置更复杂
转换时可能改变 metric 命名和 labels
Collector 持有后端凭据，安全边界更集中
```

## 常见部署模式

### 1. 最小验证模式

适合确认 `l9gpu` 能不能读 GPU：

```text
l9gpu -> stdout
```

Helm values：

```yaml
monitoring:
  sink: "stdout"
  cluster: "k3s-demo"
  slurmEnabled: false

healthChecks:
  enabled: false
```

### 2. 小集群 / Demo 模式

一个 Collector Deployment 给所有 agent 共用：

```text
l9gpu DaemonSet
  -> otelcol Deployment :4318
  -> prometheus exporter :9464
  -> Prometheus scrape
```

Collector 关键配置：

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch: {}

exporters:
  prometheus:
    endpoint: 0.0.0.0:9464

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
```

`l9gpu` 侧：

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otelcol.monitoring.svc.cluster.local:4318
```

### 3. 生产常见模式

节点本地 Collector Agent + 中央 Collector Gateway：

```text
每个节点:
  app / l9gpu / host agent -> node-local Collector

集群层:
  node-local Collector -> Collector Gateway -> 后端
```

好处是节点本地采集更稳定，中央 gateway 统一做后端认证、过滤和转发。

## k3s GPU Demo 排错清单

### 节点 label 和 allocatable 不是一回事

Label 描述节点有什么：

```text
nvidia.com/gpu.present=true
nvidia.com/gpu.count=1
nvidia.com/gpu.product=NVIDIA-A100-SXM4-40GB
```

Allocatable 表示 Kubernetes 可调度资源：

```text
status.allocatable:
  nvidia.com/gpu: 1
```

检查：

```bash
kubectl get nodes -L nvidia.com/gpu.present,nvidia.com/gpu.count,nvidia.com/gpu.product
kubectl get nodes -o custom-columns=NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu
```

### Allocated resources 是已被占用数量

`kubectl describe node` 里的：

```text
Allocated resources:
  nvidia.com/gpu  0  0
```

意思是当前没有 Pod 申请 GPU，不是没有 GPU。

真正要看：

```text
Capacity:
  nvidia.com/gpu: 1

Allocatable:
  nvidia.com/gpu: 1
```

### 没有日志时先查 sink

有些 monitor 在非 stdout 模式下很安静。先看 DaemonSet 参数：

```bash
kubectl -n monitoring get ds l9gpu-monitoring -o yaml | sed -n '/containers:/,/volumes:/p'
helm -n monitoring get values l9gpu -a
```

确认有没有：

```text
--sink stdout
```

### 单次验证

进入 `l9gpu` Pod 直接跑一次：

```bash
POD=$(kubectl -n monitoring get pod -l app.kubernetes.io/component=monitoring -o jsonpath='{.items[0].metadata.name}')
kubectl -n monitoring exec "$POD" -- l9gpu nvml_monitor --sink stdout --once --log-folder /tmp
```

如果报 NVML 或 `libnvidia-ml.so.1` 相关错误，说明容器没有拿到 NVIDIA runtime 注入。可以临时让 Pod 申请 GPU 验证：

```yaml
monitoring:
  resources:
    limits:
      nvidia.com/gpu: 1
    requests:
      nvidia.com/gpu: 1
```

但你的节点只有一张 GPU，这会占用唯一的 GPU slot。验证后再考虑 time-slicing 或 host NVIDIA 库挂载方案。

## 最容易混淆的点

### Prometheus 地址不是 OTLP endpoint

错误理解：

```text
OTEL_EXPORTER_OTLP_ENDPOINT=http://prometheus:9090
```

问题是 Prometheus 默认不接 OTLP push。正确做法通常是：

```text
l9gpu -> OTel Collector :4318 -> Prometheus scrape / remote_write
```

### 0.0.0.0 不是给客户端填的地址

Collector 配置：

```yaml
endpoint: 0.0.0.0:4318
```

意思是 Collector 在容器里监听所有网卡。

`l9gpu` 应该填 Kubernetes Service 地址：

```text
http://otelcol.monitoring.svc.cluster.local:4318
```

### “Exporter” 这个词有两个视角

`l9gpu` 里的 exporter：

```text
l9gpu -> 发出去
```

Collector 里的 exporter：

```text
Collector -> 发出去
```

所以 `OTEL_EXPORTER_OTLP_ENDPOINT` 指的是 `l9gpu` 这一侧的 exporter 要发往哪里。

## 当前 demo 推荐路线

先用最小路径确认采集：

```text
1. 确认节点有 nvidia.com/gpu allocatable
2. l9gpu sink=stdout
3. exec 进 Pod 跑 --once
```

再接 Prometheus：

```text
4. 部署 OTel Collector
5. Collector 开 otlp receiver :4318
6. Collector 开 prometheus exporter :9464
7. Prometheus scrape Collector :9464
```

再考虑更完整的生产链路：

```text
8. 多副本 Collector 或 node-local Collector
9. 加 batch / memory_limiter / filter / resource labels
10. 加告警和 dashboard
```
