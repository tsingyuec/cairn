# 06 Kubernetes：从容器到集群

> 回答：容器怎么被创建、kubelet 与运行时怎么分工、Pod 怎么被调度、声明式 API 怎么收敛、网络与存储怎么接进来。
> 读完能做到：读懂一份集群的组件图与一份 Pod 的调度结果，判断一个行为由哪一层负责。
> 前置：01（容器隔离）。下游：07（沙箱平台常以 K8s 为控制面）。
> 本脉络只管「编排系统的机制」：容器隔离原理见 01，网络数据面见 04，排障手法不单列。
> 自有 52 个 / 复用 0 个。

## 第 1 章 容器与运行时

### 1.1 容器生命周期

- 1.1.1 七个状态：从 create 到 delete 的合法转移 <a id="s06-1-1-1"></a> [WAITING]
  - 学习目标：能画出容器生命周期状态机并指出不可逆的转移
- 1.1.2 create 与 start：为什么创建和启动要分成两步 <a id="s06-1-1-2"></a> [WAITING]
  - 学习目标：能说明两步分开对网络与卷准备的意义
- 1.1.3 删除与清理：进程、可写层、网络、卷谁先走 <a id="s06-1-1-3"></a> [WAITING]
  - 学习目标：能按顺序说出一次删除的资源回收步骤

### 1.2 镜像

- 1.2.1 OCI image spec：manifest、config、layer 三段 <a id="s06-1-2-1"></a> [WAITING]
  - 学习目标：能读懂一个镜像的 manifest 并算出它的总层数
- 1.2.2 分层与去重：为什么同一基础镜像只存一份 <a id="s06-1-2-2"></a> [WAITING]
  - 学习目标：能解释跨镜像去重的条件与失效场景
- 1.2.3 内容寻址：digest 如何保证不可篡改 <a id="s06-1-2-3"></a> [WAITING]
  - 学习目标：能说明 tag 与 digest 的区别，以及为什么生产环境该用 digest

### 1.3 从镜像到容器

- 1.3.1 拉取与校验：并发下载与 digest 校验 <a id="s06-1-3-1"></a> [WAITING]
  - 学习目标：能说明一次拉取的并发度由什么决定
- 1.3.2 解包与联合挂载：overlayfs 的 lower/upper <a id="s06-1-3-2"></a> [WAITING]
  - 学习目标：能画出 overlayfs 的层叠关系与写时复制路径
- 1.3.3 可写层：容器写在哪、删除容器后去哪 <a id="s06-1-3-3"></a> [WAITING]
  - 学习目标：能解释容器数据为什么默认随容器一起消失

### 1.4 运行时接口

- 1.4.1 CRI 的三个服务：Runtime、Image、Streaming <a id="s06-1-4-1"></a> [WAITING]
  - 学习目标：能说出每个服务负责哪几个 RPC
- 1.4.2 PodSandbox：为什么先建沙箱再建容器 <a id="s06-1-4-2"></a> [WAITING]
  - 学习目标：能解释沙箱这一层抽象为 Pod 提供了什么
- 1.4.3 OCI runtime spec：config.json 决定进程怎么起 <a id="s06-1-4-3"></a> [WAITING]
  - 学习目标：能按顺序说出 runc 创建容器的六个步骤
- 1.4.4 containerd 与 shim：为什么容器进程不能是 daemon 的子进程 <a id="s06-1-4-4"></a> [WAITING]
  - 学习目标：能解释 daemon 重启时容器为什么还能活着

## 第 2 章 Pod 与调度

### 2.1 Pod

- 2.1.1 Pod 内的共享：网络命名空间、IPC、卷 <a id="s06-2-1-1"></a> [WAITING]
  - 学习目标：能列出 Pod 内多个容器共享与不共享的资源
- 2.1.2 暂停容器：Pod 的沙箱锚点 <a id="s06-2-1-2"></a> [WAITING]
  - 学习目标：能解释 pause 容器为什么存在、删掉它会怎样
- 2.1.3 多容器协作：sidecar 与 init container <a id="s06-2-1-3"></a> [WAITING]
  - 学习目标：能判断一段逻辑该放 sidecar 还是 init container

### 2.2 调度

- 2.2.1 调度框架：Filter、Score、Bind 扩展点 <a id="s06-2-2-1"></a> [WAITING]
  - 学习目标：能说出一次调度经过哪几个扩展点
- 2.2.2 亲和与反亲和：节点与 Pod 两个维度 <a id="s06-2-2-2"></a> [WAITING]
  - 学习目标：能写出一组把副本打散的亲和规则
- 2.2.3 抢占与优先级：驱逐谁、代价是什么 <a id="s06-2-2-3"></a> [WAITING]
  - 学习目标：能解释抢占为什么可能让已运行的服务抖动

### 2.3 资源

- 2.3.1 requests 与 limits：调度依据与运行上限 <a id="s06-2-3-1"></a> [WAITING]
  - 学习目标：能解释为什么 requests 决定能不能调度、limits 决定会不会被杀
- 2.3.2 QoS 三级：Guaranteed、Burstable、BestEffort <a id="s06-2-3-2"></a> [WAITING]
  - 学习目标：能由一份 Pod spec 判断它的 QoS 等级
- 2.3.3 超卖与驱逐顺序：节点压力下谁先走 <a id="s06-2-3-3"></a> [WAITING]
  - 学习目标：能说明三类 Pod 的驱逐先后

## 第 3 章 控制器与准入

### 3.1 声明式

- 3.1.1 期望状态与观测状态：控制器只做差集 <a id="s06-3-1-1"></a> [WAITING]
  - 学习目标：能写出一个控制器的比较规则与动作
- 3.1.2 informer 与 workqueue：事件如何驱动 <a id="s06-3-1-2"></a> [WAITING]
  - 学习目标：能解释为什么控制器不直接 watch apiserver 做业务
- 3.1.3 幂等与重试：为什么控制器必须可重入 <a id="s06-3-1-3"></a> [WAITING]
  - 学习目标：能判断一段控制器逻辑在重放两次后是否安全

### 3.2 控制器

- 3.2.1 六种内置控制器：Deployment 到 CronJob 各管一层 <a id="s06-3-2-1"></a> [WAITING]
  - 学习目标：能说清六种内置控制器各自负责哪一层抽象
- 3.2.2 CRD 与自定义控制器：spec 与 status 怎么设计 <a id="s06-3-2-2"></a> [WAITING]
  - 学习目标：能设计一个 CRD 的 spec 与 status 字段
- 3.2.3 Operator 模式：把运维知识编码成循环 <a id="s06-3-2-3"></a> [WAITING]
  - 学习目标：能判断哪些运维动作适合做成 Operator

### 3.3 准入

- 3.3.1 准入链：认证、鉴权、准入 <a id="s06-3-3-1"></a> [WAITING]
  - 学习目标：能说出一个请求到达 etcd 之前经过哪几道关
- 3.3.2 mutating 与 validating webhook 的顺序 <a id="s06-3-3-2"></a> [WAITING]
  - 学习目标：能解释为什么改写必须在校验之前
- 3.3.3 失败策略：Fail 与 Ignore 的差别 <a id="s06-3-3-3"></a> [WAITING]
  - 学习目标：能判断一个 webhook 该用哪种失败策略

## 第 4 章 网络与存储

### 4.1 CNI

- 4.1.1 CNI 契约：ADD/DEL/CHECK 三个动作 <a id="s06-4-1-1"></a> [WAITING]
  - 学习目标：能说出插件必须实现哪几个动作、输入输出是什么
- 4.1.2 三类实现：bridge、overlay、underlay <a id="s06-4-1-2"></a> [WAITING]
  - 学习目标：能对比三种实现的可达范围与性能
- 4.1.3 Pod IP 的分配与回收：泄漏从哪来 <a id="s06-4-1-3"></a> [WAITING]
  - 学习目标：能说明 IP 泄漏的常见原因

### 4.2 Service

- 4.2.1 四种 Service：ClusterIP 到 ExternalName <a id="s06-4-2-1"></a> [WAITING]
  - 学习目标：能判断一个暴露需求该用哪种 Service
- 4.2.2 iptables 与 IPVS：服务数量增长时的性能拐点 <a id="s06-4-2-2"></a> [WAITING]
  - 学习目标：能说明两种实现各自适合多大规模
- 4.2.3 无头服务与 DNS：返回什么、给谁用 <a id="s06-4-2-3"></a> [WAITING]
  - 学习目标：能解释 headless service 的解析结果

### 4.3 Ingress

- 4.3.1 Ingress：七层路由的最小约定 <a id="s06-4-3-1"></a> [WAITING]
  - 学习目标：能写出一条按 Host 与路径分流的规则
- 4.3.2 Gateway API：把职责拆给不同角色 <a id="s06-4-3-2"></a> [WAITING]
  - 学习目标：能说清 Gateway、Route、Class 三者关系
- 4.3.3 入口与证书：TLS 终止在哪一层 <a id="s06-4-3-3"></a> [WAITING]
  - 学习目标：能判断证书该放在负载均衡、网关还是 Pod

### 4.4 存储

- 4.4.1 五种卷：emptyDir、hostPath、configMap、secret、PVC <a id="s06-4-4-1"></a> [WAITING]
  - 学习目标：能判断一份数据该用哪种卷
- 4.4.2 PV、PVC 与 CSI：供给、申请与插件契约 <a id="s06-4-4-2"></a> [WAITING]
  - 学习目标：能按顺序说出一个 PVC 从创建到可用的步骤
- 4.4.3 StatefulSet：稳定网络标识与有序启停 <a id="s06-4-4-3"></a> [WAITING]
  - 学习目标：能解释为什么有状态负载不能并行滚动

## 第 5 章 节点

### 5.1 kubelet

- 5.1.1 Pod 同步循环：从 apiserver 到容器 <a id="s06-5-1-1"></a> [WAITING]
  - 学习目标：能画出一次 Pod 变更在节点侧的处理顺序
- 5.1.2 三种探针：liveness、readiness、startup <a id="s06-5-1-2"></a> [WAITING]
  - 学习目标：能说明三种探针各自的失败判定与动作
- 5.1.3 节点状态上报与心跳：多久算失联 <a id="s06-5-1-3"></a> [WAITING]
  - 学习目标：能解释节点失联多久会被判定为 NotReady

### 5.2 压力与驱逐

- 5.2.1 节点压力：内存、磁盘、PID 三种 <a id="s06-5-2-1"></a> [WAITING]
  - 学习目标：能说明每种压力触发什么动作
- 5.2.2 驱逐顺序：谁先被杀 <a id="s06-5-2-2"></a> [WAITING]
  - 学习目标：能按 QoS 与用量排出驱逐顺序
- 5.2.3 优雅终止：宽限期与 preStop <a id="s06-5-2-3"></a> [WAITING]
  - 学习目标：能设计一个不丢请求的终止流程

### 5.3 版本偏差与节点维护

- 5.3.1 版本偏差策略：kubelet 与 apiserver 的兼容窗口 <a id="s06-5-3-1"></a> [WAITING]
  - 学习目标：能判断一组版本组合是否被支持
- 5.3.2 cordon 与 drain：把节点腾空的完整步骤 <a id="s06-5-3-2"></a> [WAITING]
  - 学习目标：能按顺序说出一次节点维护的操作与风险点
- 5.3.3 PodDisruptionBudget：维护时最多能停几个 <a id="s06-5-3-3"></a> [WAITING]
  - 学习目标：能由一份 PDB 算出一次 drain 会被阻塞在哪
