# Android Native 面试准备

主线题是“用户点击搜索按钮后，事件、状态、列表和像素分别经过哪些层”。沿着这条链路复习 Kotlin、系统组件、线程、传统 View、Compose、数据与工程架构。每章的参考回答可以直接口述，追问用来练习机制边界和排障。

## 目录

1. [系统分层、进程启动与 IPC](#android-1)
2. [组件、生命周期与状态恢复](#android-2)
3. [Kotlin、ART、内存与 JNI](#android-3)
4. [Looper、线程与协程](#android-4)
5. [输入、View 与屏幕显示](#android-5)
6. [Compose Runtime 与状态](#android-6)
7. [业务架构、网络与存储](#android-7)
8. [性能、稳定性与工程化](#android-8)
9. [综合设计与面试题库](#android-9)

<a name="android-1"></a>

## 第一章 系统分层、进程启动与 IPC

> 面试官：从桌面点击应用图标开始，讲到 Activity 收到 `onCreate()`，顺便解释一下 Binder 和 Zygote 分别做了什么。

### 平台分层

| 层 | 典型内容 | 负责什么 |
| --- | --- | --- |
| 应用与 Jetpack | Kotlin、Activity、Compose、Room | 页面、状态和业务编排，Jetpack 多数库随应用依赖交付 |
| Framework 与系统服务 | `ActivityThread`、ATMS、AMS、WMS | 应用侧封装框架行为，`system_server` 中的服务维护跨应用的任务、进程和窗口 |
| 运行时与原生能力 | ART、Bionic、Skia、媒体组件 | 托管代码执行和 GC，提供图形、媒体等原生能力 |
| HAL 与 Linux 内核 | 硬件接口、调度、虚拟内存、Binder 驱动 | 隔离硬件差异，提供进程、驱动和 IPC 基础 |

### 桌面冷启动到首屏

```text
Launcher 发起 startActivity
  → 应用侧框架经 Binder 请求 system_server
  → ATMS 解析目标并管理 Task / Activity，进程管理侧发现目标进程不存在
  → system_server 经 Zygote socket 请求启动应用进程
  → Zygote fork 并为子进程设置身份与环境
  → ActivityThread.main() 准备主 Looper，应用进程经 Binder attach
  → 客户端绑定应用，初始化进程内的 Provider / Application
  → 应用侧主线程执行 Activity 启动事务和生命周期回调
  → 窗口参与布局和绘制，首帧经系统合成后显示
```

这是常见冷启动主线。系统版本会调整内部事务类和顺序细节，具体源码按所选 AOSP tag 阅读。`ActivityThread` 管理应用主线程的框架调度，本身是一个框架类。应用绑定期间，`Application` 对象通常先构造并 attach，自动初始化的 `ContentProvider.onCreate()` 通常早于 `Application.onCreate()`，因此 Provider 也会进入启动关键路径。

| 启动情形 | 典型现场 | 优先关注 |
| --- | --- | --- |
| 冷启动 | 目标进程需要创建 | 进程启动、Provider、类加载、`Application`、首屏布局 |
| 温启动 | 进程在，Activity 可能要重建，或部分启动工作需要重做 | 页面构造、状态恢复、首屏业务请求 |
| 热启动 | 进程和 Activity 等对象仍可复用 | 回前台的刷新工作、动画、输入响应 |

首个应用帧用 TTID 观察。页面数据准备好且可用的时刻可通过 `reportFullyDrawn()` 等机制标记 TTFD。冷启动加速要同时看两者，否则提前展示空壳只会改善前一个数字。

### Binder 调用到底发生什么

```text
客户端 Proxy → 参数写入 Parcel → Binder 驱动 → 服务端 Binder / Stub
              ← 调用结果或异常 ←                服务端线程处理
```

- AIDL 定义接口，生成的 Proxy/Stub 处理远端调用封包和解包。同进程时 `asInterface()` 可取得本地实现，调用可能直接发生在调用方线程。
- 跨进程的普通同步调用可以阻塞客户端，服务通常由目标进程的 Binder 线程池接收。服务若要改 UI，需要显式切到主线程。服务实现需考虑并发、重入与死亡通知。
- `oneway` 让远端异步事务的调用方无需等服务端方法执行完成。调用方仍要完成本地提交，业务完成回执需要单独建模。大对象使用文件描述符、流或共享内存等机制承载，再传递控制信息。
- Binder 事务缓冲区有进程级容量限制，并受同时进行的事务占用影响。传输小型参数、ID 和必要快照即可。服务端跨 UID 操作以系统提供的调用身份与权限校验为准。

### 参考回答与追问

> ATMS 管任务和 Activity，WMS 管窗口，Zygote 则是应用进程的孵化器。应用进程起来后，`ActivityThread` 在主线程接管应用绑定、组件创建和生命周期分发。首帧还要经过窗口遍历、绘制和系统合成，所以 `onCreate()` 结束距离首屏显示还有一段链路。

**Q01｜Zygote 为什么能降低进程启动成本？** 它预加载一部分类和资源，`fork()` 后父子进程可通过写时复制共享尚未修改的内存页。应用写入共享页后会产生私有页，所以内存收益取决于哪些页被写，以及应如何用 PSS 等口径统计。

**Q02｜Binder 调用为什么会卡主线程？** 同步 RPC 会等待服务返回，目标线程池排队、服务锁和后续 IPC 都可能把等待传回主线程。用 Perfetto 对齐调用进程和服务进程的线程轨迹，再缩短同步路径、移出主线程或增加异步接口。持锁做同步 IPC 还可能形成跨进程死锁。

**Q03｜为什么不把整个详情对象放到 Intent 或 SavedState？** 其中数据可能参与 Binder 事务，体积还会与同时在途的事务一起争用缓冲区。意图参数保留稳定 ID 和少量恢复信息，完整数据通过本地缓存或仓库重新加载。

<a name="android-2"></a>

## 第二章 组件、生命周期与状态恢复

### 组件和导航边界

| 组件或概念 | 责任与高频陷阱 |
| --- | --- |
| `Activity` | 界面与窗口宿主。Task 是系统管理的返回栈，Activity 实例属于进程，Task 记录可能在该进程消失后仍存在 |
| `Fragment` | 宿主中的可复用界面控制单元，Fragment 实例与其 View 各有生命周期。观察 View 用 `viewLifecycleOwner`，`onDestroyView()` 清除 binding |
| `Service` | 无 UI 的组件。框架生命周期回调一般走进程主线程，耗时工作需自行调度。区分 started、bound 与 foreground service |
| `BroadcastReceiver` | 短时事件入口，结束回调后进程存活没有保证。`goAsync()` 只延长有限处理期，需可靠调度的工作交给适当的调度方式 |
| `ContentProvider` | 用 URI 暴露受控数据接口，常见于跨进程数据和文件共享。读写入口可能并发，检查权限、URI 授权和线程安全 |
| `Context` | 访问资源、系统服务与组件入口。进程级对象通常持有 Application Context，主题、窗口相关操作用对应的界面 Context |

典型首次展示 `onCreate → onStart → onResume`。短暂失去焦点通常先 `onPause`，完全不可见再 `onStop`。从停止返回可走 `onRestart → onStart → onResume`。多窗口、透明 Activity 和配置变化会改变可见性与焦点关系。进程被系统直接结束时不能依赖 `onDestroy()` 兜底。

`standard` 通常创建新实例，`singleTop` 在目标位于栈顶时可将新 Intent 分发到 `onNewIntent()`。`singleTask` 等模式会影响任务和现有实例之上的栈内容，分析时同时检查 `Intent` flags、task affinity 和当前栈。应用内导航栈可能由 Navigation 自己维护。深链进入时需要明确登录拦截后的恢复位置与返回路径。

### 状态存活矩阵

| 需要保存的内容 | 推荐所有者 | 典型存活范围 |
| --- | --- | --- |
| 焦点、临时动效、绑定对象 | View 或页面局部状态 | 当前 View 实例或 Composition 中的节点身份 |
| 页面数据与进行中的页面任务 | 页面级 `ViewModel` | 同一个逻辑 owner，通常跨配置变化，进程死亡后重新创建 |
| 查询词、选中项、详情 ID | `SavedStateHandle`、View state、`rememberSaveable` | 系统保存并恢复该 UI 时，支持可保存类型，适合小数据 |
| 草稿、离线结果、待提交操作 | Room、文件等持久化 | 进程死亡或普通重启后仍可按保存策略恢复 |

系统从可恢复状态重建时，由持久层补齐数据，由 saved state 恢复页面身份和轻量输入。强退、任务被清除等场景不能假设系统总保留对应 saved state。与页面 View 生命周期相关的 Flow 使用 `viewLifecycleOwner` 配合 `repeatOnLifecycle`，以 `STARTED` 为例，低于该状态取消子收集，回到该状态重新启动。

### 参考回答与追问

> 我先按状态的寿命划分所有者。旋转属于页面重建，`ViewModel` 可以延续页面业务状态。低内存杀进程后，先用 URI、路由参数或 saved state 找回页面和查询条件，再从仓库恢复，关键草稿还需要持续写入持久层。Fragment 里的控件和订阅与 View 一起销毁，避免旧 View 被回调继续持有。

**Q04｜为什么 Fragment 返回后会看到重复渲染或登录跳转？** 先查订阅是否绑在 Fragment 实例并重复注册，再检查语义。`StateFlow` 对新订阅者会提供当前值，适合渲染持久状态。登录恢复等必须完成的交互可建模为带 ID 的可消费状态，处理完成后确认，避免旋转或重新收集时重复导航。

**Q05｜如何验证旋转与进程死亡？** 分别跑配置变化和系统可恢复路径。页面进入后台后可用 `adb shell am kill <package>` 测试符合条件的进程被杀，再从最近任务进入，并观察输入、滚动锚点与数据恢复。开发者选项“不保留活动”主要测试 Activity 被销毁，`force-stop` 的任务和启动语义也不同。

**Q06｜后台继续上传该怎么选？** 用户离开页面仍需可靠、可延迟重试的上传可用 WorkManager，设置网络约束、唯一工作和幂等标识。用户可感知并需要立即连续运行的任务，评估适用的前台服务类型或平台专门 API、通知、启动限制与系统版本。

<a name="android-3"></a>

## 第三章 Kotlin、ART、内存与 JNI

### 语言与编译基础

| 知识点 | 必须讲清的细节 |
| --- | --- |
| 空安全 | `T` 与 `T?` 表达类型约束。Java 平台类型、显式 `!!`、不安全强转或初始化顺序仍能导致运行期异常 |
| `data class` | 常用生成方法基于主构造函数属性，`copy()` 是浅拷贝。嵌套可变对象会让所谓快照继续互相影响 |
| `sealed` 与泛型 | 封闭层级便于 `when` 穷尽检查。`out` 表示协变读方向，`in` 表示逆变写方向。内联函数的 `reified` 可以在函数体引用具体类型信息，嵌套泛型仍受运行时擦除约束 |
| 扩展、内联与委托 | 扩展函数按接收者静态类型解析，同签名成员优先。`inline` 可减少部分函数对象和调用开销，也会扩大代码体积。委托通过委托对象管理属性读写或接口实现 |
| 相等性和集合 | `==` 调用空安全的结构相等逻辑，`===` 比较引用身份。哈希键在放入容器后应保持参与 `equals/hashCode` 的属性稳定 |
| JVM 与 Android 构建 | Kotlin/Java 通常先生成 JVM 字节码。D8 将字节码转换成 DEX，启用 R8 时由其做 shrink、优化、混淆及相关 DEX 生成。ART 可结合解释执行、JIT 与 AOT，配置文件和安装方式会改变编译覆盖 |

### GC 与内存一览

- ART 从 GC Roots（线程栈、类静态引用、JNI 全局引用等）追踪可达对象。即使 Activity 已销毁，单例、任务队列或监听器仍能让它可达。
- Java/Kotlin 对象、Native 分配、图形缓冲和文件映射都可能影响进程内存。判断问题先看异常和内存类别，再结合 Heap Dump、`dumpsys meminfo`、PSS 趋势与原生分析，Java Heap 平稳时也可能存在原生或图形内存压力。
- 图片解码后的开销取决于像素尺寸与格式，ARGB_8888 估算为宽 × 高 × 4 字节，实际还可能有 stride、解码临时缓冲和 GPU 资源。下载大小适合评估网络开销。
- `JavaVM` 可以跨线程持有，`JNIEnv*` 与当前线程关联。自建原生线程需要按需 attach，线程退出前 detach。局部引用一般随 native 方法返回释放，自建已 attach 线程和长循环应显式控制局部引用。跨调用持有 Java 对象适用全局引用并显式释放。

### 参考回答与追问

> GC 判断的是可达性。先重现“页面打开、退出、等待回收”的固定场景，再比较实例数量和 retained size，沿 dominator 或引用链找到真正持有对象的 owner。Java Heap 解释不了 PSS 增长时，我会把 Native、图片与图形资源的时间线单独对齐。

**Q07｜为什么换成弱引用后内存问题可能还在？** 对象可能另有强引用链，或者真正增长的是解码缓冲、原生分配。弱引用还会让本应被正常持有的对象随机消失。按 owner 在退出时注销监听或取消任务，再用固定场景量化验证。

**Q08｜`data class.copy()` 后列表改了，为什么 UI 没更新？** 浅拷贝保留列表引用。原对象被原地修改后，新旧状态可能相等，`StateFlow` 的等值合并会过滤更新，Compose 普通集合的内部修改也可能没有 Snapshot 通知。用新的不可变列表和新的元素表达变化，或使用符合场景的 Snapshot 集合。

**Q09｜原生线程回调 Java 为何偶发崩溃？** 查缓存是否误用了其他线程的 `JNIEnv*`，目标对象是否把局部引用留到了调用之后，以及 Java 回调是否抛出未处理异常。明确 VM、线程 attach 和引用释放的所有权，再检查销毁与回调的并发顺序。

<a name="android-4"></a>

## 第四章 Looper、线程与协程

### 一条主线程消息怎么跑

```text
工作线程调用 Handler.post / sendMessage
  → MessageQueue 按执行时刻管理消息
  → 主线程 Looper 从队列获取可运行消息，空闲时进入 native poll
  → Handler.dispatchMessage 执行 Runnable / Callback / handleMessage
  → 返回 Looper 继续取消息
```

`Handler` 关联 Looper，`post` 的代码执行在线程归属所决定的线程。队列没有到期消息时可以休眠，由事件或入队动作唤醒。耗时回调的执行期间，后续输入、生命周期和渲染工作可能排队。框架用同步屏障暂时延后普通同步消息，异步消息可通过屏障；它不会抢占当前正在跑的回调。`postDelayed` 表示最早可执行时间，繁忙、休眠或调度会改变实际延迟。

### 协程的线程、取消与异常

| 机制 | 回答要点 |
| --- | --- |
| `suspend` | 编译器通过 continuation 和状态机实现可挂起执行。挂起释放当前执行位置，代码继续的线程由上下文决定。函数里的阻塞调用仍会占用执行线程 |
| Dispatcher | `Main` 用于 UI 与轻量状态，`IO` 适合阻塞式 I/O，`Default` 适合 CPU 计算。已经提供主线程安全的挂起 API，可由其内部按需选择执行环境 |
| Scope / Job | `viewModelScope` 对齐页面 ViewModel 生命周期。结构化并发让父任务等待子任务，并沿树传播取消。业务跨页面任务应由匹配业务寿命的 owner 持有 |
| `launch` / `async` | `launch` 返回 `Job`，`async` 通过 `Deferred.await()` 交付值或异常。普通结构化作用域下，子 `async` 失败可以取消其父级，哪怕调用方还没有执行到 `await()` |
| `coroutineScope` / `supervisorScope` | 前者把子任务失败传播到兄弟任务。后者可隔离独立子任务失败，仍须处理每项异常。外部取消仍会沿父子关系传播 |
| 取消 | Kotlin 协程依赖协作式取消。长 CPU 循环检查 `ensureActive()`，需要中止的阻塞 I/O 应使用可取消适配。宽泛捕获异常后保留 `CancellationException` 的传播 |
| `Flow` / `StateFlow` / `SharedFlow` | 普通 `flow {}` 多为冷流。`StateFlow` 是热状态流，有当前值和等值合并。`SharedFlow` 的重放与缓冲显式配置，生命周期重启后能收到什么取决于这些参数 |

共享状态的线程可见性和原子性是两件事。`@Volatile` 适合简单可见性，`count++` 仍是读改写。可用原子操作、`Mutex` 或由单一串行 owner 管理。`MutableStateFlow.update` 的 transform 在竞争时可能重试，副作用放在变换外。

### 参考回答与追问

> 搜索输入先归约成查询状态，再用去抖与切换到最新查询的流组合。网络层配合取消，写结果时也用请求代次或查询 ID 校验，避免旧结果覆盖新状态。UI 只收集当前屏幕状态，并根据生命周期启动和取消这个收集。

**Q10｜`suspend` 为什么仍会导致 ANR？** 真正挂起涉及等待协作式异步结果。直接在 `Dispatchers.Main` 运行 `Thread.sleep`、同步文件访问或阻塞式 RPC 仍占用主线程，解决点在阻塞边界与调用约束。

**Q11｜`StateFlow`、`SharedFlow` 和 Channel 怎么选？** `StateFlow` 提供可重新读取的当前状态。`SharedFlow` 面向多订阅者广播，重放和溢出取决于配置。Channel 是发送和接收队列，多接收者通常竞争消费。三者的进程内语义都需要结合订阅生命周期，关键业务结果需另有持久状态。

**Q12｜多个接口并发，一个失败要不要取消其余？** 先明确结果能否独立展示。全有或全无的屏幕可以用 `coroutineScope` 和统一错误映射。各区块允许部分成功时用 `supervisorScope` 并在每项边界建模失败，生命周期结束仍取消整组任务。

<a name="android-5"></a>

## 第五章 输入、View 与屏幕显示

> 面试官：从手指点击一个按钮开始，讲清 `TextView.setText()` 执行完以后，为什么需要等下一次绘制才看到文字。

```text
触摸驱动 → InputReader → InputDispatcher → 应用窗口 InputChannel
  → ViewRootImpl 的输入阶段 → Activity / Window / DecorView → ViewGroup / View
  → 手势成立后 performClick() → 业务计算 → TextView.setText()
  → requestLayout() 和/或 invalidate() → ViewRootImpl 安排遍历
  → Choreographer 在合适的帧调度 doFrame → measure / layout / draw 按需执行
  → 硬件加速路径记录 RenderNode 显示列表 → RenderThread 提交图形工作
  → 应用 Surface 的新 buffer → SurfaceFlinger 协调合成 → 显示
```

### 输入如何决定由谁处理

- 父 `ViewGroup.dispatchTouchEvent()` 负责调度。按下时父容器通常先判断拦截，再对可命中的子项分发。某个子 View 消费这次 `ACTION_DOWN` 后，父容器通常会把该触点的后续事件交给它。
- 父容器可以在后续 `MOVE` 里拦截，原目标会收到 `ACTION_CANCEL`，父容器接手手势。子 View 请求 `requestDisallowInterceptTouchEvent()` 时，父级在本次手势期间通常跳过拦截判断，新的 `DOWN` 会重置本次分发状态。嵌套滚动另有滚动量与速度的协商协议。
- 点击通常在满足触点、位移和状态条件并收到 `UP` 时触发。自定义 View 在确认点击后调用 `performClick()`，使触摸与无障碍点击共享行为。

### 一帧拆给哪几层

| 阶段 | 负责什么 | 常见成本 |
| --- | --- | --- |
| `measure` | 父将约束传给子，子产出 measured size。`EXACTLY` 是确切尺寸，`AT_MOST` 表示上限，`UNSPECIFIED` 表示该维无父级上限 | 嵌套和多轮测量、复杂文字计算 |
| `layout` | 父为子确定最终位置与边界。自定义父 View 在 `onLayout()` 安放子 View | 大树变化、频繁调整宽高或位置 |
| `draw` | 内容、子项和装饰按绘制顺序参与渲染。硬件加速下，UI 线程记录绘制操作，RenderThread 处理较多图形提交工作 | CPU 绘制命令过重、位图上传、阴影与过绘制 |
| 系统合成与显示 | 应用提交缓冲，SurfaceFlinger 结合各窗口图层，由硬件合成器与 GPU 等完成合成和展示 | 缓冲等待、GPU 或合成调度、错过显示时机 |

`setText()` 对布局和绘制的触发与 TextView 当前布局、文字度量和配置有关。尺寸可能改变时申请布局，纯视觉变化使绘制失效。`requestLayout()` 传播布局请求，`invalidate()` 标记重绘区域或相关绘制记录失效，二者均可以被帧调度合并。60 Hz 的刷新间隔约为 16.7 ms，120 Hz 约为 8.3 ms，应用各阶段实际截止时间还取决于帧调度与显示管线。

### RecyclerView 复用边界

LayoutManager 决定如何摆放与回收可见范围，Recycler 按状态和视图类型复用 ViewHolder。获取 holder 可能命中已有缓存或共享池，未命中时创建，再按需要绑定。`ListAdapter` 在后台计算差异，并在主线程派发变更。`areItemsTheSame` 按稳定业务身份比较，`areContentsTheSame` 比较应呈现的内容，`payload` 可减少部分更新的绑定工作。提交给 diff 的集合及参与比较的内容在使用期间保持稳定。异步图片请求与当前 item ID 绑定，重绑及回收时替换或取消。

### 参考回答与追问

> 点击事件由系统送到窗口，经 View 树找到手势目标。回调更新 TextView 后只提交布局或绘制失效请求。`Choreographer` 按帧调度遍历，主线程负责 UI 工作，硬件加速时 RenderThread 参与图形提交。应用 Surface 的缓冲最终通过 SurfaceFlinger 合成给屏幕。我会先用 FrameTimeline 判断应用帧与系统合成帧的延迟，再进入相应线程定位。

**Q13｜父容器何时拦截横向滑动？** 记录 `DOWN`，在 `MOVE` 超过 touch slop 且方向明显后决定；若子 View 能继续消费同方向的滚动，还要根据嵌套滚动或业务规则让出。原触摸目标收到 `CANCEL` 后清理按压和拖拽状态。测试多指、切方向和边缘手势。

**Q14｜`requestLayout()` 和 `invalidate()` 各什么时候用？** 自定义属性影响测量或子项位置时请求布局，颜色等纯绘制变化用 `invalidate()`。属性同时影响二者时分别覆盖。移动控件若能用变换属性，可避免重复布局，但仍需验证渲染成本与交互区域。

**Q15｜列表快滑时为什么普通条目会串图？** ViewHolder 复用后旧异步请求晚于新绑定完成。重绑时替换请求和占位状态，回调写入前校验绑定 ID。再检查稳定 ID、Diff 身份和预取是否导致额外创建或绑定。

<a name="android-6"></a>

## 第六章 Compose Runtime 与状态

> 面试官：一个 `mutableStateOf` 的值更新后，谁知道要重新执行哪段代码？读取位置放到布局或 draw 回调里有什么变化？

```text
用户事件 → 更改由 Snapshot 管理的 State
  → 该值在 UI 哪个阶段被读到，对应观察范围收到失效通知
  → 读在 composition 时，相关可重启范围进入候选重组
  → Recomposer 协调重组，Composer 更新组合记录并应用变更
  → UI 节点按需布局和绘制 → Android 帧管线
```

### Runtime 的几个边界

| 概念 | 深度回答 |
| --- | --- |
| Compose Compiler | 将 `@Composable` 转换为能与 Composer 协作的代码，生成分组、参数变化、跳过和重启所需逻辑。具体生成规则随编译器配置与版本变化 |
| Composition / SlotTable | Composition 描述参与组合的内容。SlotTable 等内部结构保存分组、记忆值和执行相关记录。组合记录与实际布局节点承担不同职责 |
| Snapshot / Recomposer | Snapshot 管理 Snapshot 状态的读写和提交观察。Recomposer 协调失效 Composition 的重组与应用。普通可变属性、普通集合原地更新不会自动获得 Snapshot 状态通知 |
| Identity 与 skip | 调用位置、同位置调用顺序、`key` 共同影响组合身份。跳过还取决于作用域自身是否失效、参数比较以及编译器策略。启用强跳过时，不稳定参数常按实例身份比较 |
| Composition / Layout / Draw | Composition 确定 UI 描述，layout 包含测量与放置，draw 产出绘制。状态在布局或绘制读取时，可仅让相关阶段失效，具体取决于状态的所有读取点和修改涉及的阶段 |

### 状态归属和副作用

| API | 状态身份或任务寿命 |
| --- | --- |
| `remember` / `rememberSaveable` | 前者随组合身份保留，离开对应 Composition 后会忘记。后者借助保存注册表为可保存状态提供恢复能力，体积和生命周期仍受平台约束 |
| `derivedStateOf` | 上游变化频率高而输出变化少时减少下游失效。简单字符串拼接或始终跟着上游变的计算通常无需它 |
| `LaunchedEffect(key)` | 进入组合启动协程，key 改变取消并重启，离开组合取消。使用 `rememberUpdatedState` 读取最新回调，可让长任务保留原有寿命 |
| `DisposableEffect(key)` | 适合注册监听并在 `onDispose` 解除。`SideEffect` 用于成功组合后发布已提交的值 |
| `collectAsStateWithLifecycle` | 与 Android 生命周期对应地收集流。在 Compose 根节点附近把页面状态转换成 Compose state，并将事件向上转发 |

```kotlin
@Composable
fun SearchRoute(viewModel: SearchViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    SearchScreen(state = state, onQueryChange = viewModel::setQuery)
}

@Composable
fun ResultList(items: List<SearchItem>) {
    LazyColumn {
        items(items, key = { item -> item.id }) { item ->
            ResultRow(item)
        }
    }
}
```

若滚动偏移仅决定平移，可传给 `Modifier.offset { ... }` 的布局 lambda。若只影响绘制，尝试使用能在绘制阶段读取状态的 API。列表重排用业务 key 让条目身份跟随数据，图片网络任务与页面业务状态由匹配寿命的 owner 管理。与 View 混用时，`AndroidView` 的 `factory` 创建实例，`update` 同步状态，`ComposeView` 需按宿主生命周期选择合适的 Composition 释放策略。

### 参考回答与追问

> Compose 在执行时观察 Snapshot 状态读。更新发生后，读过这个状态的范围失效。读在 Composition 时，Recomposer 重新执行相关可重启范围，符合条件的子调用可以跳过。读在布局或绘制阶段时，常能只重做对应阶段。我会先确认状态读的位置、列表 key 和副作用的 key，再用布局检查工具与帧轨迹判断实际成本。

**Q16｜重组次数很多就等于页面卡顿吗？** 要看每次重组的耗时、布局与绘制工作、帧时序和设备基线。轻量重组可以很便宜，大图片解码、复杂文字布局或一次昂贵重组也可能造成掉帧。用实际的帧指标关联 traces。

**Q17｜列表插入一项后为什么每一行的输入框“串位”？** 按位置标识条目时，原位置的记忆状态可能被复用给不同数据。为 Lazy 列表提供唯一稳定的业务 ID，长寿命草稿用 ID 归属给状态 owner。测试重排、删除和状态恢复。

**Q18｜为什么一次进入页面会出现多次网络请求？** 在 composable 函数体启动请求会随执行重跑。页面数据通常由 ViewModel 或仓库按参数管理。与 Composition 寿命相关的工作使用正确的 `LaunchedEffect` key，确认生命周期恢复带来的重新订阅和仓库是否去重。

<a name="android-7"></a>

## 第七章 业务架构、网络与存储

### 用离线列表串起分层

```text
View / Compose ── UiAction ──→ ViewModel ──→ UseCase（按业务复杂度选择）
      ↑                             │                    │
      └────────── UiState ──────────┘                    ↓
                                     Repository ──→ API / Room / DataStore
                                          └─ 拉取远端并在事务中更新本地
```

- UI 展示不可变 `UiState`，把动作交给屏幕状态持有者。MVVM 说明展示与状态职责，UDF/MVI 可以进一步约束动作、状态归约与副作用边界。简单页用 ViewModel 暴露状态即可，跨页共用业务规则或复杂事务才抽用例。
- Repository 决定缓存新鲜度、离线和冲突规则。离线优先时，查询以 Room 为读路径，刷新后在事务中更新本地，Flow 通知 UI。已有旧内容的刷新与空结果分别建模，刷新失败可保留旧内容。
- 多模块可以按业务域划分 feature，在确有多个消费者时共享设计系统、数据库或网络能力。Hilt 等 DI 把构造、依赖和作用域集中，`Singleton` 多是应用进程或对应组件的寿命。测试时注入 dispatcher、时钟和端点，便于稳定重放并发与失败。

| 主题 | 常见做法与边界 |
| --- | --- |
| 网络调用 | Retrofit 常负责接口适配，OkHttp 管连接、HTTP 调度、拦截与缓存。区分 DNS、连接、TLS、读写和整体调用超时。客户端取消后，服务端有可能已完成写操作 |
| 缓存与条件请求 | HTTP 缓存按响应头、缓存配置与请求语义工作，`ETag` 可配合条件请求。业务离线缓存另有账号和查询维度、过期与清除策略 |
| 分页 | 使用 cursor 或服务端 token，统一过滤条件，去重主键，区分 refresh/append 状态。Paging + `RemoteMediator` 时，数据与 remote keys 在同一 Room 事务更新 |
| 持久化 | DataStore 适合小型配置，Room 适合结构化查询、事务和索引，文件适合媒体与大对象。数据库迁移验证跨历史版本的真实数据样本 |
| 权限与凭据 | 检查 exported 组件、URI grant、权限降级和日志脱敏。Android Keystore 用于保护加密密钥，凭据数据由受保护的本地方案管理，明确退出和备份语义 |

### 参考回答与追问

> 列表先观察 Room，界面用同一个 `UiState` 表达内容、刷新和错误。远端返回后在事务中更换缓存和分页 cursor，进程恢复也能看到一致的数据。非幂等写操作使用服务端接受的幂等键，客户端离线保存待同步记录，重试后按确认结果推进状态。

**Q19｜五个请求同时 401，如何避免同时刷新 token？** 在认证层共享单飞 refresh，同账号请求复用结果。发起刷新前重读当前 token，确认失败请求到底用了哪一代。重发有上限，刷新本身不再经过相同刷新逻辑，登出或换账号使旧结果失效。

**Q20｜为什么 `Room` 已经存好结果，列表仍可能显示上一条搜索？** SQL 查询和分页有自己的完成顺序。UI 订阅按查询与账号切换，写库与读库都按条件隔离，网络结果带请求代次，检查旧订阅是否还会往屏幕状态回写。

**Q21｜分页刷新如何避免吞数据或重复？** 先明确 cursor 与过滤条件的作用域，Room 以稳定 ID 去重，选好具有稳定次序的排序键。刷新更新数据和游标的过程放进事务，并覆盖并发 append、服务端重复页和末页场景。

<a name="android-8"></a>

## 第八章 性能、稳定性与工程化

### 从指标到证据

| 现象 | 第一轮确认 | 拿到证据后改什么 |
| --- | --- | --- |
| 首屏慢 | 分冷暖热，使用接近 release 的包和 Macrobenchmark，分别看 TTID/TTFD，再看 Perfetto 启动轨迹 | 延后非关键初始化，精简首屏布局，减少同步 I/O，验证 Baseline Profiles 编译收益 |
| 滑动卡顿 | 对比刷新率、机型、版本和列表数据，使用 FrameTimeline、JankStats 等找长帧 | 根据应用主线程、RenderThread、GPU 或合成侧证据处理绑定、布局、上传和绘制 |
| ANR | 先分输入分发、组件回调等类型，再看主线程栈、线程状态、锁和跨进程依赖 | 移除阻塞，缩锁或调整锁序，减少同步 Binder，隔离有边界的工作线程池 |
| OOM、泄漏 | 区分托管异常、原生分配、图形资源和系统低内存杀进程，串联进退页、PSS 与 Heap Dump | 移除长寿命引用，缩小解码尺寸、缓存开销或并发峰值，验证重复运行时的回收 |
| 崩溃 | 按版本、机型和栈聚类，保留上下文，使用对应构建的 R8 mapping 或 native 符号还原 | 先止损再确定最小触发条件，补针对性回归，灰度观察同口径分母与失败率 |

ANR 的超时依赖触发类型、系统版本及设备配置。输入分发超时常按约 5 秒讨论，线上主线程栈可能在抓取前已恢复，需结合系统记录、锁持有者、Binder 对端和调度数据。统计关注分位数及用户感知指标，例如按场景和设备分桶看帧耗时，而非仅看全量平均值。

### 构建、发布与验证

- Gradle/AGP 按 build type 与 product flavor 组合 variants。AAB 是发布产物，Google Play 按设备生成可安装 APK 组合。混淆规则定位到反射或序列化等真实入口，release 测试覆盖裁剪后行为，并保存 mapping 和 native symbols。
- 状态归约、重试决策和业务规则用单测。Room migration、缓存和真实数据库事务用集成测试。导航、手势和系统状态恢复用设备测试。Macrobenchmark 在接近生产的构建上对比启动、滚动和帧数据。
- 灰度按应用版本、系统、机型和实验组拆指标。回滚方案考虑数据库兼容、协议版本和开关可达性。Baseline Profiles 预先引导特定路径编译，收益以真实关键路径的 benchmark 为准。

### 参考回答与追问

> 我先选定设备、构建和固定操作，复现问题并抓一份有用户动作标记的轨迹。看长帧或启动节点出在哪一段，再沿主线程、RenderThread、Binder 对端或调度找实际等待。修改后用相同数据重跑，对比分位数和错误率，确认指标变化来自目标路径。

**Q22｜同一个线上 ANR 栈出现 `nativePollOnce` 应该怎么查？** 抓栈时线程可能已经回到等待消息。用 ANR 报告中的类型、时间和线程记录找超时之前的窗口，再用系统及应用线程轨迹确认曾经的耗时。缺证据时按复现条件补采样。

**Q23｜为什么把初始化都改异步后 TTFD 变差？** 工作被挪到其他线程后仍消耗 CPU、磁盘和锁，也可能被首屏依赖再次等待。把工作按首帧前、首屏可用前、空闲后排序，只启动真正需要的依赖，分别比对两种启动指标。

**Q24｜为什么仅看 FPS 容易漏掉问题？** 平均 FPS 会稀释少量长帧和输入延迟，跨刷新率也难直接比较。结合帧截止时间、长帧分布、交互场景与机型分组，检查主线程和合成线程究竟哪侧迟到。

<a name="android-9"></a>

## 第九章 综合设计与面试题库

### 现场题：设计一个支持抢占、分页、离线和进程恢复的搜索页

1. 明确契约。搜索词变化时新查询生效，同一查询的分页有序。缓存按账号和归一化搜索词区分，未登录与登录缓存隔离。缓存过期时允许先展示并明确刷新状态。
2. 串起所有权。`SavedStateHandle` 保存查询词或路由 ID。ViewModel 管查询和屏幕状态，Repository 管查询缓存与远端同步，Room 是读路径，UI 仅渲染状态并发动作。
3. 处理竞争。对输入去抖，忽略相同查询，切换时取消旧工作并校验结果所属查询。刷新和分页用明确的代次与 cursor，防止旧分页补到新首屏。
4. 定义恢复和验证。已有内容时刷新失败保留旧列表。离线写入保留请求 ID。覆盖慢旧请求、快速切关键词、换账号、旋转与进程恢复，采集首个结果时间、缓存命中和长帧率。

> 90 秒回答：我会用 UI 状态描述查询、内容、刷新和追加结果。输入经 ViewModel 变成带代次的查询，Repository 先提供本地结果，再将有效的远端结果事务写库，UI 通过 Flow 持续得到一致快照。系统恢复时只存查询词与滚动锚点，业务数据从 Room 读回来。对旧请求从取消和写入校验两端防护，最后用快速输入、刷新与分页冲突、杀进程恢复三组用例验证。

### 快问快答

| 题目 | 回答要点 |
| --- | --- |
| Q25｜ANR 与掉帧怎么区分？ | 掉帧是显示时序未达标，ANR 是系统发现组件或输入等未在相应时间内响应。长阻塞可能先掉帧再 ANR，证据来源和门槛不同 |
| Q26｜LiveData 和 StateFlow 如何迁移？ | 保留生命周期感知，显式提供初始状态和等值语义。分析重放、收集重启和一次性操作的交付需求 |
| Q27｜什么时候需要 `HandlerThread`？ | API 依赖带 Looper 的专用线程，或需要与该线程相关的串行消息处理时使用。优先确认能否通过已有调度器满足任务与取消需求 |
| Q28｜Application 能持有 ViewModel 吗？ | ViewModel 的默认价值在于跟随逻辑 UI owner。跨页面共享业务状态可由符合进程或会话寿命的仓库管理，UI 消失时正确释放页面工作 |
| Q29｜Compose 和 View 怎么渐进迁移？ | 从边界清晰且可测的页面或组件接入，统一状态契约、主题和无障碍，规定两侧宿主释放策略，用相同场景对比构建、首屏与滚动 |
| Q30｜什么情况需要数据库事务？ | 多表写入、分页 cursor 与数据同步、离线队列与业务状态同时推进，都需要定义原子可见和失败回滚边界 |
| Q31｜线上的版本升级如何验证？ | 用历史真实结构样本覆盖 Room migration、账号切换、由 AAB 生成的设备 APK 行为与进程恢复，按灰度数据观察启动、崩溃和业务成功率 |
| Q32｜如何选多模块拆分边界？ | 先按业务所有权和变更频率定边界，再检查依赖方向、资源可见性和可独立测试性，控制共享模块扇出 |
| Q33｜接入 RN 页面时如何划分生命周期？ | 宿主 Activity/Fragment 提供窗口和系统生命周期，RN Runtime 与 Surface 各有寿命。明确路由、权限回调、线程和销毁边界，跨平台侧以稳定 ID 恢复状态 |

### 官方材料与源码入口

- AOSP 应用侧与系统服务代码，从所关注的 Android 版本 tag 搜 `ActivityThread`、`ViewRootImpl`、`Choreographer`、`ActivityTaskManagerService`。 [AOSP frameworks/base](https://android.googlesource.com/platform/frameworks/base/) · [Binder 概览](https://source.android.com/docs/core/architecture/ipc/binder-overview)
- Jetpack 状态所有权与数据流。 [Android 应用架构指南](https://developer.android.com/topic/architecture) · [保存界面状态](https://developer.android.com/topic/libraries/architecture/saving-states)
- Compose 三阶段、状态身份与性能。 [Compose phases](https://developer.android.com/develop/ui/compose/phases) · [Lifecycle of composables](https://developer.android.com/develop/ui/compose/lifecycle)
- 启动、ANR 与帧轨迹。 [App startup time](https://developer.android.com/topic/performance/vitals/launch-time) · [ANR](https://developer.android.com/topic/performance/vitals/anr) · [FrameTimeline](https://perfetto.dev/docs/data-sources/frametimeline)
- 语言与协程。 [Kotlin 语言文档](https://kotlinlang.org/docs/home.html) · [Android 协程最佳实践](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)
- 对照 UIKit、SwiftUI 和 Swift Concurrency 的执行链路。 [iOS Native](iOS.md)
