# iOS Native 面试准备

主线题是“用户点开列表详情后，事件如何分发，异步结果由谁保存，UIKit 或 SwiftUI 又如何让新内容显示在屏幕上”。沿这条链路复习应用生命周期、Swift 与 Objective-C、并发、图形栈、数据层和工程实践。每章包含参考回答和可继续深入的追问。

## 目录

1. [系统分层、应用启动与 Scene](#ios-1)
2. [Swift、Objective-C Runtime 与 ARC](#ios-2)
3. [RunLoop、GCD 与 Swift Concurrency](#ios-3)
4. [UIKit 事件、布局与屏幕显示](#ios-4)
5. [SwiftUI 身份、依赖与状态](#ios-5)
6. [业务架构、网络与持久化](#ios-6)
7. [性能、稳定性与工程化](#ios-7)
8. [综合设计与面试题库](#ios-8)

<a name="ios-1"></a>

## 第一章 系统分层、应用启动与 Scene

> 面试官：点按桌面图标后，哪些工作发生在 `main` 之前？AppDelegate 与 SceneDelegate 分别管什么？第一个画面和首屏可用怎么区分？

| 层 | 典型能力 | 责任 |
| --- | --- | --- |
| 应用代码 | Swift、Objective-C、业务模块 | 业务、导航、状态与数据 |
| UI 框架 | UIKit、SwiftUI | 界面、布局、事件、无障碍与场景管理 |
| 系统框架 | Foundation、Core Foundation、Core Animation、Metal | 基础类型、事件循环、图层提交与图形能力 |
| 运行时与操作系统 | dyld、Swift/ObjC Runtime、Darwin/XNU | 装载链接、运行时元数据、线程、进程和虚拟内存 |

```text
桌面发起应用启动 → 系统建立应用进程
  → dyld 映射 Mach-O 和依赖、执行必要的 fixups 与初始化工作
  → main / 由 @main 生成的入口 → UIKit 或 SwiftUI 建立应用环境
  → App 级启动回调 → 建立或连接 Scene → 窗口与根界面
  → UI 布局与图层事务提交 → 首个应用界面显示 → 页面业务状态可用
```

`pre-main` 的典型成本包括动态库依赖、装载与修正引用、Objective-C `+load` 和相关静态初始化器。现代 dyld 的共享缓存、预计算与延迟机制会影响不同系统版本的实际成本，需要用真机 App Launch 轨迹验证。首屏前 AppDelegate、Scene 创建、根控制器和同步数据加载同样可能很慢。系统 Launch Screen 用来衔接启动，首个应用帧和首屏真正可交互还应拆开衡量。

### 生命周期和恢复

| 层次 | 常见入口 | 状态的 owner |
| --- | --- | --- |
| 进程与应用 | `UIApplicationDelegate` 的启动和进程级事件 | 共享配置、账号会话、进程级服务 |
| UI Scene | Scene-enabled UIKit 的 `scene(_:willConnectTo:options:)`、活跃和后台回调；SwiftUI 的 `Scene` 与 `scenePhase` | 当前窗口、导航栈、每个窗口独立的选中项和草稿上下文 |
| ViewController | `loadView`、`viewDidLoad`、`viewWillAppear`、`viewDidAppear` 等 | 控制器视图、绑定、转场期间工作 |
| 数据层 | 数据库、文件、Keychain | 重启后仍需存在的数据与凭据 |

一个进程可以维护多个 `UISceneSession`，某个窗口退出前台时，另一窗口可能仍活跃。UIKit 的首次视图加载和每次出现是两套回调。出现、消失或布局回调可能反复执行，交互式转场也可能取消；用转场协调器及最终状态决定不可逆操作。冷启动和运行中的 URL、Universal Link 都应进入统一路由，并保留触发目标 Scene 和登录恢复所需的轻量信息。系统可直接挂起或结束应用，关键写入在状态变化时持久化。

### 参考回答与追问

> 我先分进程是否创建、Scene 是否新建、内容是否可用。冷启动经过 dyld 装载和初始化，再由应用入口到 AppDelegate、Scene、根界面。AppDelegate 管进程级服务，Scene 管独立窗口与导航。优化时我用 App Launch trace 看 `pre-main` 与首帧，再用 signpost 量首个可用内容。

**Q01｜把初始化从 `+load` 挪到 `didFinishLaunching` 为什么仍可能没有改善？** 两处都可能阻塞首帧。先明确是谁消费初始化结果，再将非首屏工作改成按需或首帧后执行，检查 CPU、I/O 与锁是否仍与首屏竞争。

**Q02｜为什么 `viewDidLoad` 不适合处理每次返回页面的刷新？** 它对某个已载入的 View 生命周期只在载入后触发。返回时通常走 appearance 生命周期。刷新是否发生应由缓存新鲜度、页面真正可见和在途请求共同决定。

**Q03｜如何恢复多窗口页面？** 按 Scene session 保留导航 ID、筛选和滚动锚点，场景重连时重新加载数据。如果两个场景可编辑同一草稿，持久层还需要版本或冲突合并规则。应用进程级单例无需承担每个窗口的选中状态。

<a name="ios-2"></a>

## 第二章 Swift、Objective-C Runtime 与 ARC

### Swift 基础与派发

| 知识点 | 面试要点 |
| --- | --- |
| 值语义与引用语义 | `struct`、`enum` 可按值传递，`class` 有对象身份。值成员含引用时，多个值可以共享该对象。通过值语义 API 封装引用型存储时，需要保护可观察行为 |
| Copy-on-Write | Array 等类型可以先共享存储，修改时在需要保持值语义时复制。切片可能让较大的底层存储继续存活。实际成本用 Allocations 和数据规模验证 |
| Optional | `Optional<T>` 表达存在或缺失，常见操作有 `if let`、`guard let`、`map` 和 `flatMap`。使用强解包时由业务或类型保证不变量 |
| 泛型、`some`、`any` | 泛型保留类型关系并可能被特化。`some P` 将具体类型隐藏于 API 后但仍维持单一底层类型身份，`any P` 是可以承载不同符合类型的存在类型，能力受协议和上下文约束 |
| 派发 | Swift 可用静态派发、类方法表、协议 witness table 和 ObjC 消息派发。编译器可做去虚拟化，语言语义取决于声明与调用点。协议要求和 extension 才声明的方法要单独判断 |
| `Codable` 与错误 | 并非所有 JSON 字段都适合 Optional。区分缺失、空值和类型错误。网络 DTO 到域模型做校验，安排向前兼容、错误分类和日志脱敏 |

```swift
protocol ScreenTitle {
    func requiredTitle() -> String
}

extension ScreenTitle {
    func requiredTitle() -> String { "Default requirement" }
    func extensionTitle() -> String { "Protocol extension" }
}

struct SearchTitle: ScreenTitle {
    func requiredTitle() -> String { "Search" }
    func extensionTitle() -> String { "Search extension" }
}

let title: any ScreenTitle = SearchTitle()
// requiredTitle() 使用 SearchTitle 的协议实现。
// extensionTitle() 在协议类型上匹配 extension 中的成员。
```

### Objective-C 消息与观察

```text
常见实例消息：objc_msgSend(receiver, selector, ...)
  → 运行时根据接收者的对象信息定位其类
  → 查实现缓存、类方法记录及父类链
  → 对找不到的实现，进入动态方法解析与消息转发路径
  → 仍无法处理时触发 unrecognized selector
```

缓存保存 selector 到方法实现 `IMP` 的映射。消息转发在常见对象路径中可涉及 `resolveInstanceMethod:`、`forwardingTargetForSelector:`、`methodSignatureForSelector:` 与 `forwardInvocation:`。向 `nil` 发送消息时，应按返回类型和 ABI 分析；对象返回常为 `nil`。KVC 通过 key 访问属性或调用方法，遵循查找规则。传统自动 KVO 可由运行时生成子类实现通知，在可观察的 setter 路径外修改存储可能绕过通知。用整套观察 API 的 token/生命周期义务管理注册、释放与线程。

ARC 在编译期插入引用所有权相关操作，运行时处理引用计数与销毁。`weak` 在对象释放后自动归零，适用于随时可能结束的对象。安全的 `unowned` 用于生命周期确有保证的引用，目标提前释放后访问会触发运行时错误。`autoreleasepool` 缩短大量 Objective-C/桥接临时对象延迟释放的窗口，强引用持有的对象仍需由 owner 释放。

### 参考回答与追问

> ARC 处理引用所有权，环需要从对象图上找。例如控制器持有回调持有者，回调又捕获控制器，两条强引用就让页面退出后仍然存活。我会先用 Memory Graph 找引用链，再决定弱捕获、移除观察、取消长任务，或把任务的所有者上移。长寿命对象保留页面对象通常要让回调随页面解绑。

**Q04｜闭包里加 `[weak self]` 后为什么页面依然无法释放？** 如果在长寿命 Task 开头把 `self` 升成强引用，再跨多个 `await` 或无限序列一直持有，生命周期仍被拖长。应让数据任务有独立 owner，或每次实际更新 UI 时再读取弱引用，同时提供真实取消点。

**Q05｜协议 extension 默认实现为何有时走我的函数，有时走默认函数？** 看方法是否写在协议要求中，调用点的静态类型是什么。协议要求可经 witness 选择具体实现。只声明在 extension 的方法，在协议类型调用点按静态可见成员解析。

**Q06｜Objective-C 方法交换有哪些工程风险？** 修改运行时方法表可能影响整个类和继承链。关注多组件重复交换、执行顺序、签名一致性和系统升级。优先利用明确的委托、组合或受控注入，确需使用时限定作用域并验证不同版本。

<a name="ios-3"></a>

## 第三章 RunLoop、GCD 与 Swift Concurrency

### RunLoop 的工作方式

```text
主线程进入 RunLoop → 选择 mode → 处理可运行的 Source / Timer
  → 一轮中在相应位置通知 Observer → 等待事件或计时器
  → 输入、端口消息或显式唤醒 → 继续处理 → 下一轮
```

RunLoop 组织指定线程上的输入源、计时器和观察者。主线程由 UI 框架维持事件循环，工作线程需要按实际需求运行自己的 loop。Sources、Timers、Observers 注册到特定 mode。`common` modes 是由一组被标记为 common 的模式构成的注册机制。滚动跟踪切换模式时，只在默认模式的 `Timer` 可能暂缓。把定时器加入 common modes 前，应确认滚动时工作是否仍有必要且足够轻量。

| 机制 | 责任和常见陷阱 |
| --- | --- |
| GCD Queue | 串行队列保证其提交工作依次执行，并发队列可重叠执行。队列抽象与物理线程不是一一对应。`sync` 等待完成，当前串行队列同步提交给自己可死锁 |
| QoS 与背压 | QoS 表达任务服务优先级倾向。高优工作等待低优锁或磁盘，仍可能延迟。并发图片解码、网络请求和数据库操作需要在边界限制并发 |
| Swift `async` 与 `await` | `async` 允许挂起，`await` 标出潜在挂起点。恢复可能在不同线程，具体由 actor 隔离和执行器决定。同步重计算即使包在异步函数里也会占用当前执行器 |
| `Task` / `async let` / Task Group | `async let`、Task Group 有结构化父子关系。`Task {}` 是非结构化任务，可继承调用处适用的 actor 隔离、优先级与 task-local 值，但需拥有可取消的任务寿命，`Task.detached` 不自动继承这些上下文 |
| Actor / `@MainActor` | Actor 隔离可变状态，串行执行隔离片段。在 `await` 挂起时，其他任务可能进入同一 actor。`@MainActor` 定义 UI 状态与调用隔离，重活应移到合适服务与执行环境 |
| `Sendable` 与取消 | `Sendable` 描述值能安全跨并发域传递，`@unchecked Sendable` 将验证责任交给实现者。取消是协作式的，使用检查及可取消 API。在 continuation 包装里约束回调和取消只能结算一次 |

### 参考回答与追问

> 我会用 `@MainActor` 管页面状态，把网络和存储交给各自有明确定义的服务。搜索项更改时取消上一任务，并记录请求 ID。`await` 回来后重新检查 ID 和取消状态，再发布结果。因为挂起期间用户可以继续操作，actor 允许其他隔离任务插入，跨挂起点的不变量需要重新验证。

**Q07｜为什么 `Task {}` 包起来后 UI 还是卡？** 从主 actor 上下文创建的任务可以继承隔离，首个挂起前的同步解码、排序或数据库操作仍可能运行在主线程。先定位卡点，再让服务使用合适的执行上下文并设并发限制。Swift 语言模式和相关隔离设置也会影响 `async` 函数的执行语义。

**Q08｜Actor 里面有没有竞态？** Actor 提供受隔离状态的互斥访问。业务竞态仍可能发生，例如 `await fetch()` 前的余额、版本或 token 在恢复前改变。把检查与更新放在同一段不挂起的隔离代码里，或挂起后验证版本。

**Q09｜`DispatchQueue.main.sync` 为什么有时没事？** 从后台线程提交时，只要主线程能继续处理队列就能返回。若从主队列同步提交给自己，或主线程同时等着调用方，会形成等待环。用异步接口或 `await MainActor.run`，并明确结果的异步交付顺序。

<a name="ios-4"></a>

## 第四章 UIKit 事件、布局与屏幕显示

> 面试官：用户点击单元格，异步请求返回，接着给 `UILabel` 设置 `text`。从输入到像素，哪些地方运行在应用主线程，哪些工作交给系统渲染？

```text
系统输入 → UIApplication / UIWindow 分发 UIEvent
  → Window 在 View 树中 hit-test，选出触摸目标，手势识别器同步介入
  → 控件 target-action / 手势回调 / 响应者方法
  → 更新页面状态 → 主线程修改 UILabel / 约束等 UIKit 状态
  → 按需更新约束、布局、内容与图层属性
  → Core Animation 事务提交图层和内容变化给系统渲染服务
  → 渲染服务组织合成，GPU 等图形环节参与输出 → 屏幕显示
```

### Hit-testing、手势与响应者链

- `hitTest(_:with:)` 按层级判断可命中对象，`point(inside:with:)` 处理局部坐标判定。典型 UIKit 实现从前面的子视图向后尝试，隐藏、禁用交互或透明度过低的视图会被过滤。子视图即使可见地画到父 View 外，父 View 默认命中范围也可能挡住触摸。
- UIKit 通常把同一触摸序列交给初次命中的视图。手势识别器有独立状态机，依附视图及其后代的触摸可参与手势识别。识别器可延迟或取消视图触摸，`require(toFail:)` 和 delegate 可控制先后与同时识别。
- Hit-test 决定触摸目标，responder chain 解决逐级交付或动作路由，可经过 View、控制器、Window、Application 等。控件的 target-action 可以直接指定对象，目标为 `nil` 时可走响应者查找逻辑。

### Layout、Display 和 Commit

| 阶段 | 常见 API | 面试需要区分 |
| --- | --- | --- |
| 约束更新 | `setNeedsUpdateConstraints()`、`updateConstraints()` | 约束表达关系，优先级解决可选条件。Intrinsic size、content hugging 与 compression resistance 影响内容保留尺寸 |
| 布局 | `setNeedsLayout()`、`layoutIfNeeded()`、`layoutSubviews()` | 前者标记延迟布局，`layoutIfNeeded()` 使对应子树在有待处理布局时立即布局。反复同步布局会阻塞关键帧 |
| 重绘 | `setNeedsDisplay()`、`draw(_:)` | 标记自绘内容失效。改变已有图层的某些属性时可以复用内容，由后续合成呈现 |
| 事务与呈现 | `CALayer`、`CATransaction` | model layer 记录目标属性，presentation layer 反映动画中的在途显示状态。隐式事务通常随主线程运行循环提交，具体调度时序以 trace 为准 |

动画中读 `frame` 通常读的是 model 状态，可用 presentation layer 读取当前近似呈现属性。基于 Auto Layout 的动画通常先把当前布局落实，再改变约束常量，在动画代码中安排共同父 View 进行布局。60 Hz 给出约 16.7 ms 的刷新间隔，120 Hz 约为 8.3 ms。应用提交和渲染服务各有时序，刷新率可能动态切换。

### 列表复用与身份

`UITableView` / `UICollectionView` 复用 cell，要在配置时完整处理占位、错误、选中态和异步请求。`prepareForReuse` 适合取消单元格工作和清理瞬时状态，但重配也可能不经历复用，需要配置阶段自行维护幂等。Diffable Data Source 用稳定的 section/item identifier 表达身份，显示变化可按 API 选择 reload/reconfigure。`IndexPath` 只描述当前列表位置，异步回写以业务 ID 校验。抱怨滚动卡顿时拆分 cell prepare、图片下采样/解码、约束计算与合成开销。

### 参考回答与追问

> Window 在 View 树上做 hit-test，手势识别器和控件把触摸转成动作。数据回来后，我在 MainActor 更新页面，UIKit 按需重新布局或绘制，再由 Core Animation 提交图层事务。应用可能延迟提交，系统渲染侧也可能漏掉显示截止时间。用 Animation Hitches 先分是 commit hitch 还是 render hitch，再看主线程、图层数量或 GPU 相关轨迹。

**Q10｜悬浮按钮看得见却点不到，先查什么？** 检查窗口层级、父视图命中范围、透明度、`isUserInteractionEnabled` 和覆盖视图，再看手势是否取消了控件触摸。若按钮画到父 View 外，调整布局或明确扩展受控的命中边界。

**Q11｜动画每帧修改约束和改 `transform` 有什么区别？** 约束更新可能触发每帧求解与重摆子树。变换已有图层在不少场景可复用已有内容，仍需根据遮罩、阴影和合成成本验证，并检查视觉区域与交互区域是否一致。

**Q12｜列表异步图片什么时候校验 ID？** 在主 actor 实际设置图片前，用当前配置的 item ID 或配置代次校验。重配时设置占位并取消上一个订阅，同时明确共享请求的引用计数，避免取消一个 cell 时连带取消其他使用者。

<a name="ios-5"></a>

## 第五章 SwiftUI 身份、依赖与状态

> 面试官：`@State` 更新时哪些 `body` 会被重新计算？列表重排为什么会导致一行的输入状态跑到另一行？

```text
用户事件 → 修改状态或可观察属性
  → 对应依赖失效 → 框架按依赖重新评估相关 body
  → 按 View 身份延续状态并更新界面表示
  → 布局、绘制与呈现按变更发生
```

SwiftUI 的 `View` 值是界面描述。`body` 可反复求值，状态存储的存续取决于框架所识别的身份。由类型和分支结构形成结构身份，也可用 `ForEach` 的 ID 或 `.id(...)` 提供显式身份。改变身份通常结束旧状态寿命，会影响焦点、动画和相关任务。Apple 公开说明了身份、生命周期、依赖与布局协议，内部图结构和调度细节应视作实现细节。

### 状态所有权与 Observation

| API | 用法与生命周期 |
| --- | --- |
| `@State` / `@Binding` | `@State` 适合当前 View 身份拥有的本地状态，也常用于持有 Observation 模型。`@Binding` 提供读写另一处状态的入口，存储由其原 owner 持有 |
| `@Observable` / `@Bindable` | iOS 17 起可使用 Observation。SwiftUI 可跟踪 `body` 执行时访问的可观察属性。需要可写 Binding 时可通过 `@Bindable` 生成。观察机制与并发隔离是两件事 |
| `@StateObject` / `@ObservedObject` | `ObservableObject` 路线中，`@StateObject` 按 View 身份管理创建并持有对象。`@ObservedObject` 常用于观察传入对象，创建与持有由外部 owner 管理 |
| `@Environment` / `@EnvironmentObject` | 父层注入跨层使用的值或模型。区分账号级、Scene 级与子树级生命周期，关闭窗口时只释放属于该窗口的工作 |
| `.task(id:)` | SwiftUI 管理与视图相关的异步任务。ID 变化会重启，视图离开后框架可取消。任务仍需协作取消，并防止过期结果覆盖新状态 |
| `@SceneStorage` / `@AppStorage` | `@SceneStorage` 适合每个 Scene 的轻量可恢复 UI 值，`@AppStorage` 适合可由 UserDefaults 承载的偏好设置。业务草稿、大数据和凭据用各自的持久层 |

```swift
struct SearchScreen: View {
    @State private var query = ""
    @State private var model = SearchModel()

    var body: some View {
        TextField("Search", text: $query)
        List(model.items) { item in
            Text(item.title)
        }
        .task(id: query) {
            await model.load(query: query)
        }
    }
}
```

此示例假设 `SearchModel` 是页面拥有的 `@Observable` 模型，`load` 已处理取消和请求身份，条目实现 `Identifiable` 且 ID 来自业务。项目最低支持 iOS 16 等版本时，可用 `ObservableObject` 与 `@StateObject` 实现同一责任分配。

SwiftUI 布局可从父提议尺寸、子返回尺寸、父选择摆放位置来解释。Modifier 顺序改变嵌套关系，`padding().background()` 与 `background().padding()` 覆盖区域不同。跨 UIKit 可用 `UIHostingController` 或 `UIViewRepresentable`。`makeUIView` 创建宿主视图，`updateUIView` 按当前状态同步，Coordinator 处理 delegate 回传时要避免同一状态反复回写。

### 参考回答与追问

> SwiftUI 用身份维持状态，用依赖决定哪些界面描述需要重新评估。`body` 重新计算后，框架再根据变化更新相关布局与呈现。列表用稳定业务 ID 表示条目身份，搜索任务用查询词作为 `.task(id:)` 的一部分，模型再校验旧请求结果。调优要结合依赖范围、`body` 成本、布局和实际掉帧。

**Q13｜为什么在 `body` 里创建对象或发请求容易出问题？** `body` 可能反复求值。创建成本高或依赖身份的对象放到明确的 owner，界面相关异步工作放任务修饰符，持久业务操作由模型或仓库启动。

**Q14｜列表用 `UUID()` 当 ID 后为什么动画和状态异常？** 每次生成新 ID 相当于为框架定义新条目。框架结束旧状态寿命，并可能将更新呈现为删除和插入。ID 由稳定业务字段或模型创建时的一次生成值提供。

**Q15｜SwiftUI 更新多时怎样缩小范围？** 先用 Instruments 找频繁或昂贵的更新，定位宽范围观察、无效触发和 `body` 中重计算。将读取移动到真正依赖它的子 View，减少大状态扇出，再看列表身份或布局是否仍是主要成本。

<a name="ios-6"></a>

## 第六章 业务架构、网络与持久化

### 用详情页串起依赖方向

```text
UIKit / SwiftUI ── 用户动作 ──→ MainActor 状态模型
       ↑                           │
       └──────── 页面 State ──────┘
                                   ↓
                          Repository / 业务用例
                              ↙             ↘
                        本地读写层          URLSession / API

URL / 用户导航 → Router 或 Coordinator → 对应 Scene 的导航状态
```

MVC 可用于轻量 UIKit 页面，由控制器管理视图和交互。状态、错误、并行任务变复杂时，可用 MVVM 或单向状态模型集中描述页面状态。Router/Coordinator 管深链、转场和返回路径，业务模型负责数据与规则。Use Case 适合跨页面复用或复杂的业务规则，网络和数据库由 Repository 承担缓存与一致性。UIKit 和 SwiftUI 可以共享业务模型，适配各自的生命周期和导航。

从业务域切 SPM targets 时，接口沿依赖方向放在使用者或共享边界，具体实现由应用入口装配。把 HTTP payload、数据库模型和领域语义分开，可独立处理接口升级与本地迁移。依赖反转用于实际可变的边界，例如 API、数据库、时间和 scheduler，便于测试取消、超时与重试。

| 能力 | 高频考点 |
| --- | --- |
| `URLSession` | 处理连接与 HTTP 请求，使用 `URLRequest` 控制 method、缓存和超时。网络错误、HTTP 4xx/5xx 与业务错误分别建模，收到响应后显式校验状态码 |
| 缓存与重试 | `URLCache` 依 HTTP 语义与策略工作。业务缓存另管理账号、查询、新鲜度和合并规则。根据幂等性、状态码、服务端提示与退避策略重试 |
| UserDefaults / Keychain | UserDefaults 适合少量偏好。凭据使用 Keychain，并确认 accessibility、访问组以及登出或换账号时的生命周期 |
| SQLite / Core Data / SwiftData | SQLite 控制 SQL、索引和事务。Core Data 是对象图与持久化框架，常可使用 SQLite store，context 有队列约束；跨 context 使用合适的对象 ID 或值快照。SwiftData 从 iOS 17 起可用，遵守 `ModelContext`/`ModelActor` 隔离与模型迁移规则 |
| 文件、媒体与图片 | cache 目录内容可由系统清理，用户文档按相应位置和保护等级管理。图片管线分下载、内存/磁盘缓存、按尺寸下采样、解码和主线程呈现 |
| 后台任务 | `BGAppRefreshTask`、`BGProcessingTask` 由系统决定调度时机。较大文件上传下载适用 background `URLSession`，用稳定标识重连会话与恢复状态。用户强制退出等情形需要按系统行为处理 |

### 参考回答与追问

> 离线详情以本地数据为读路径，进入时先展示缓存并标记新鲜度，网络返回后写入持久层，再更新页面状态。建模时把无数据、旧内容刷新中、已保存和待同步拆清。数据按账号与资源 ID 隔离，重试依赖服务端认可的幂等键，退出登录时让旧 token 和旧结果一并失效。

**Q16｜`URLSession` 没有抛错就意味着 HTTP 成功吗？** 传输成功也可能得到 HTTP 401 或 500。将 `URLResponse` 验证为 HTTP 响应，并根据状态码、载荷和请求语义决定解析、刷新认证、重试或提示。

**Q17｜解决 Core Data 在后台导入时的并发崩溃，要改什么？** 在正确的 context 队列内通过 `perform` 执行，跨 context 使用已可解析的持久对象 ID 或值快照。明确后台保存后的合并方向，测试冲突策略和主 context 的更新成本。

**Q18｜何时用 `BGTaskScheduler`，何时用 background `URLSession`？** 定期刷新与整理可由系统调度的任务走 `BGTaskScheduler`，上传下载的大文件可交给系统后台传输。前者无法承诺精确时刻，后者还需管理进程重建后的事件交付、进度与幂等。

<a name="ios-7"></a>

## 第七章 性能、稳定性与工程化

### 从用户现象回到证据

| 现象 | 工具和证据 | 落地动作 |
| --- | --- | --- |
| 启动慢 | Instruments App Launch、`os_signpost`、MetricKit 启动数据 | 按 `pre-main`、首帧、首屏可用拆分。检查动态库、同步磁盘、主线程初始化和首屏依赖 |
| 卡顿与掉帧 | Hangs / Time Profiler / Animation Hitches，区分应用 commit 与 render 阶段 | 主线程侧优化计算、Auto Layout 与图片解码，渲染侧查看图层组合、离屏成本、素材大小和 GPU 压力 |
| 内存增长 | Memory Graph 查持有链，Allocations 确认对象分布和回收，VM Tracker/Xcode 真机数据区分占用类型 | 分泄漏、缓存、解码峰值和系统内存压力，核对页面反复进出和并发图片数量 |
| 崩溃或系统终止 | Xcode Organizer、崩溃报告、MetricKit 诊断、系统退出原因 | 保留与构建 UUID 匹配的 dSYM。区分业务异常、线程访问错误、watchdog 与高内存导致的 jetsam，再按版本与设备聚类 |
| 触摸延迟或高耗电 | Time Profiler、能耗与网络轨迹，结合真机温度和网络 | 查高频轮询、频繁唤醒、下载与解码并发，设置缓存、批处理和背压 |

`EXC_BAD_ACCESS` 可由野指针、错误跨线程访问等造成，先看符号化栈与寄存器上下文，复现后按类型用 Address Sanitizer、Thread Sanitizer 或 Zombies。ARC 页面泄漏和 jetsam 需要不同证据，系统回收进程也可能没有普通异常栈。优化比较使用接近生产的真机构建，固定机型、数据、操作与缓存状态，检查 P50/P95、触发覆盖与采样口径。订阅 MetricKit 指标时按系统实际交付机制解读。

### 构建、签名和验证

- 工程里的 target 定义产物与依赖，scheme 决定运行、测试、分析和归档方式，configuration 控制编译链接选项。Swift Package 用于能力拆分。归档后保留对应 dSYM，符号化前核对 UUID 和实际架构。
- Code Signing 用于应用身份和完整性，provisioning profile 约束 App ID、授权能力和签名资格，适用时还含设备规则。Push、Associated Domains、App Groups 等要检查应用签名后的 entitlements 与服务端配置。
- 用 Swift Testing 或 XCTest 覆盖状态转移、重试、取消和模型转换。Repository 集成测试覆盖数据库迁移与并行写。用 XCUITest 在设备验证深链、权限、后台恢复和交互转场。发布时检查灰度版本、会话分母与可回滚的数据迁移。

### 参考回答与追问

> 我先把线上问题按系统、应用版本和机型分桶，用固定操作让真机重现。对卡顿先区分主线程 hang、应用提交延迟和渲染延迟。找到该次用户动作对应的 trace，再定位布局、解码、锁或 GPU 的时间。优化后用同构建与数据复测，再看灰度中的真实用户指标。

**Q19｜主线程采样栈看起来很空，为什么还有掉帧？** 样本可能错过短高峰，应用也可能等待资源或被调度延迟。屏幕延迟还可能发生在渲染服务或 GPU。结合 signpost、Animation Hitches 与系统线程调度检查对应帧。

**Q20｜怎么减少超大图片带来的内存峰值？** 在解码前根据目标点数与屏幕 scale 算像素并用 Image I/O 下采样。限制同时解码的数量，统一 bitmap 缓存成本，再用固定列表数据记录峰值与滚动帧表现。

**Q21｜线上只有地址，没有方法名，先做什么？** 拿实际发布构建的 dSYM 和崩溃报告，核对 UUID、架构与二进制映像。完成符号化再判断栈顶与调用线程，根据退出原因区分普通崩溃、watchdog 和内存终止。

<a name="ios-8"></a>

## 第八章 综合设计与面试题库

### 现场题：设计一个多窗口可恢复、支持离线草稿和后台附件上传的详情页

1. 划分状态。账号会话由应用级 owner 持有，详情 ID、导航与滚动锚点由 Scene 持有，页面展示状态由 MainActor 模型持有，草稿和文件传输进度持久化。
2. 定义数据一致性。Repository 按账号和详情 ID 提供本地快照，刷新与提交携带资源版本。两个窗口编辑同一内容时明确覆盖、冲突检测或合并规则。页面根据当前代次接受请求结果。
3. 定义后台和进程恢复。用 background `URLSession` 承载符合条件的附件传输，上传任务与已持久化 ID 关联，重建时重新连接会话。服务器处理幂等键并返回可查询状态。
4. 验证失败路径。覆盖两个窗口交替修改、快速离开详情、断网重试、回前台、任务完成后重建与退出登录。采集详情可用时间、上传成功率、恢复失败率和滚动 hitch。

> 90 秒回答：我把状态按账号、Scene、页面和持久化分层。Scene 只保存导航和详情 ID，MainActor 模型从仓库提供的本地快照渲染，联网刷新完成后原子更新本地。草稿和上传 ID 独立存储，传输通过系统会话恢复。每次 UI 回写校验详情 ID 与请求版本，服务端提交同时处理冲突与幂等。上线前用两窗口编辑和进程恢复做端到端验证。

### 快问快答

| 题目 | 回答要点 |
| --- | --- |
| Q22｜RunLoop 与 DispatchQueue 的关系？ | 前者驱动指定线程的事件源和模式，后者用于调度工作。主队列与主线程事件处理协作，一般队列不能等同于某个线程或某个 RunLoop |
| Q23｜`weak` 和 `unowned` 怎么选？ | 目标可能先消失就用 `weak`。使用 `unowned` 需要明确并能验证生命周期不变量 |
| Q24｜为什么 Swift 的数组赋值可能在修改时突然变慢？ | 两份值共享存储时，修改可能触发 copy-on-write。检查持有者、元素数量和分配轨迹 |
| Q25｜`@MainActor` 能防止旧请求覆盖新结果吗？ | 它解决隔离访问。任务可能在 `await` 后以不同顺序恢复，需要取消、请求身份和明确的提交条件 |
| Q26｜怎样避免 UIKit 和 SwiftUI 双向绑定循环？ | 定一个状态 owner，`updateUIView` 幂等应用值，delegate 只上报实际用户变化。用等值检查或更新来源抑制反馈 |
| Q27｜`layoutIfNeeded()` 为什么在动画中有用？ | 隔离当前和目标布局，并让目标 frame 在动画事务中生效。调用在能覆盖受影响约束的共同祖先上 |
| Q28｜Universal Link 从冷启动和热启动怎么统一？ | 分别在系统提供的初始连接选项和运行中回调捕获，转成同一类型的路由动作。解析目标 Scene、参数与登录恢复，并去重 |
| Q29｜AsyncSequence、Combine 和通知怎么选？ | 以消费模型、背压、错误和生命周期为准。AsyncSequence 适合结构化异步迭代，Combine 适合已有发布与组合链，通知适合低耦合广播。需要状态恢复时使用可读取的状态源 |
| Q30｜iOS 安全存储与 HTTPS 怎么答？ | 使用 Keychain 保存凭据并定义设备锁定时的可用性，网络使用受平台支持的 TLS 与信任校验，生产日志去除敏感参数 |
| Q31｜什么时候把模块拆成 Swift Package？ | 功能有明确所有权、依赖和测试边界时再拆。关注公共 API、资源、依赖图和构建实测开销 |
| Q32｜原生应用怎样接入 RN 界面？ | UIKit/SwiftUI 宿主管 Scene、导航与视图挂载，RN 侧管理 Runtime 和 Surface。定义异步调用、UI 更新的主线程边界、权限、取消与窗口销毁后的回调行为 |
| Q33｜如何验证过快连点和交互式返回？ | 导航动作使用页面身份或转场状态去重，检查完成或取消后的最终栈。连续点击、在详情加载期间退出、取消返回手势都应覆盖 |

### 官方材料与源码入口

- 应用与 Scene 的生命周期及启动测量。 [Managing your app’s life cycle](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle) · [Reducing your app’s launch time](https://developer.apple.com/documentation/xcode/reducing-your-app-s-launch-time)
- Swift 的所有权、并发和 API 隔离。 [Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/) · [Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
- ObjC 运行时开源实现与事件循环。 [Apple objc4](https://github.com/apple-oss-distributions/objc4) · [CFRunLoop](https://developer.apple.com/documentation/corefoundation/cfrunloop)
- SwiftUI 身份和依赖，以及渲染性能诊断。 [Demystify SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10022/) · [Explore UI animation hitches and the render loop](https://developer.apple.com/videos/play/tech-talks/10855/)
- 数据传输与监控。 [URLSession](https://developer.apple.com/documentation/foundation/urlsession) · [Background Tasks](https://developer.apple.com/documentation/backgroundtasks) · [MetricKit](https://developer.apple.com/documentation/metrickit)
- 对照 Android View、Compose、Looper 与 Kotlin 协程的执行链路。 [Android Native](Android.md)
