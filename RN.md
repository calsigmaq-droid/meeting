# React Native 大厂面试
## 第一章 RN Runtime 最终整理版
### ⭐ 面试官真实提问方式
> "现在我需要你站在 RN 源码角度，**从点击 setState 开始，一步一步讲清楚，React Native 是怎么把一个 JS 状态，最终变成一个 Android TextView 的。不要只说概念，把每一层干了什么、谁调谁、数据怎么流转，全部说清楚。**"
>

### 完整流程图
```plain
                         JS Runtime (Hermes / JSC / V8)
                                    │
                         setState({ count: 1 })
                                    │
                                    ▼
                           创建 Update 对象
                        （payload: { count: 1 }）
                                    │
                                    ▼
                        加入 Fiber 的 UpdateQueue
                        （链表结构，支持插队）
                                    │
                                    ▼
                      requestUpdateLane() 分配优先级
                    （Sync / Input / Default / Transition / Idle）
                                    │
                                    ▼
                      scheduleUpdateOnFiber() 触发调度
                                    │
                                    ▼
                            Scheduler 接管
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
               时间片分配     任务优先级排序    shouldYield()
                    │               │               │
                    └───────────────┼───────────────┘
                                    ▼
                         Render 阶段（可中断）
                        beginWork() 自顶向下
                       （重新计算每个 Fiber，执行 Diff）
                                    │
                                    ▼
                       completeWork() 自底向上
                    （收集变更，生成 EffectList / Flags）
                                    │
                                    ▼
                         Commit 阶段（不可中断）
                    React 产出变更指令（Flags），例如：
                    • Placement（新增节点）
                    • Update（更新属性）
                    • Delete（删除节点）
                                    │
                                    ▼
                    ┌───────────────┼───────────────┐
                    │                               │
                    ▼                               ▼
         React Native Renderer（旧）    React Native Renderer（新）
                    │                               │
                    ▼                               │
                  Bridge                 │
                    │                               │
                    ▼                               │
              JNI 跨 Runtime                         │
                    │                               │
                    ▼                               │
              UIManager                              │
                    │                               │
                    ▼                               ▼
                  Android View              Fabric（C++ ShadowTree）
                                    │
                                    ▼
                              Mounting 阶段
                                    │
                                    ▼
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              View 创建       属性更新          View 删除
                    │               │               │
                    └───────────────┼───────────────┘
                                    ▼
                          Android View 更新完成
                    （TextView / ImageView / ViewGroup）
```



### 链路中各层职责
| 步骤 | 组件 | 职责 |
| --- | --- | --- |
| ① | `setState()` | 触发状态更新 |
| ② | `UpdateQueue` | 存储更新对象，链表结构 |
| ③ | `requestUpdateLane()` | 分配更新优先级 |
| ④ | `Scheduler` | 时间切片 + 任务调度 |
| ⑤ | `beginWork()` | 自顶向下重新计算 Fiber |
| ⑥ | `completeWork()` | 自底向上收集变更 |
| ⑦ | `Commit` | 生成变更指令（Flags） |
| ⑧ | `React Native Renderer` | React 到 RN 的桥接层 |
| ⑨ | `Bridge / JSI` | 跨 Runtime 通信 |
| ⑩ | `UIManager / Fabric` | 创建/更新/删除 Native View |
| ⑪ | `Android View` | 最终渲染到屏幕 |


---

### 三个最容易引起争论的大厂追问
#### 追问一："Render 阶段和 Commit 阶段，哪个更快？"
正确回答：

> "无法直接比较，但可以说 Render 阶段要做的事情更多更复杂，因为它包含 `beginWork` 和 `completeWork` 两轮完整的遍历，还要执行 Diff、计算 Hooks、生成 EffectList。Commit 阶段只做一件事：把变更指令交给 Renderer。所以**大部分 CPU 时间花在 Render 阶段**，这也是为什么 Render 可以中断而 Commit 不行——因为 Commit 本身很快，没必要中断。"
>

---

#### 追问二："Scheduler 是 React 的还是 RN 的？"
正确回答：

> "Scheduler 属于 React Core，独立于 React Native。它在 `react-reconciler` 包里，是 `scheduler` 这个 NPM 包。它管理的是任务的优先级和时间切片，与具体平台无关。RN 不会也不应该自己实现 Scheduler。"
>

---

#### 追问三："Fabric 之前，RN 的 Shadow Tree 存在哪里？"
正确回答：

> "Fabric 之前，Shadow Tree 有两种存储方式：JS 侧有一棵，Native 侧（Java/ObjC）也有一棵，两边通过 Bridge 同步。这也是旧架构的核心问题之一——**两棵树要保持一致，就得不断通过 Bridge 通信**。Fabric 把 Shadow Tree 统一放到 C++ 层管理，JS 和 Native 通过 JSI 共享同一棵树的内存引用，再也不需要同步了。"
>

---

### 面试最终答案
> "React Native 的渲染流程从 `setState` 开始，先创建一个 `Update` 对象挂到当前 `Fiber` 的 `UpdateQueue` 上，然后通过 `Lane` 分配优先级，再交给 `Scheduler` 来决定何时执行。`Render` 阶段由 `beginWork` 和 `completeWork` 两轮遍历完成，重新计算 Fiber 树并生成变更指令，这个过程是可以中断的。到了 `Commit` 阶段，变更指令被一次性提交给 `React Native Renderer`，如果是旧架构就走 `Bridge` 序列化成 JSON 传给 `UIManager` 创建 `Android View`；如果是新架构就通过 `JSI` 直接调用 `Fabric` 的 C++ 层，最终 `Mount` 到 `Android` 屏幕上。这条链路的本质是：**React 只负责'算出差异'，RN 负责'落实到原生 View'，两者的分界线就是 Commit 阶段。**"
>

---

### 定位图：第一章在整个 RN 架构中的位置
```plain
                    JavaScript
                   (Business Code)
                          │
                          ▼
                   Hermes Runtime
                          │
                          ▼
             ╔═════════════════════════╗
             ║   React Runtime        ║  ← 第一章覆盖范围
             ║ (Hooks/Fiber/Scheduler)║
             ╚═════════════════════════╝
                          │
                          ▼
                  React Native Renderer
                          │
                          ▼
          ┌───────────────┴───────────────┐
          │                               │
      Old Architecture                New Architecture
   Bridge + UIManager            JSI + Fabric + TurboModule
          │                               │
          ▼                               ▼
                   Android Native Layer
       (View、JNI、C++、Java/Kotlin)
```

Lane（优先级的一个小点）

React 18 引入，更新分优先级：

```plain
SyncLane        ← 最高，必须立即
InputLane       ← 用户输入
DefaultLane     ← 默认
TransitionLane  ← 过渡（可慢）
IdleLane        ← 空闲时执行
```

`setState` 第一步是 `requestUpdateLane()` 拿优先级。

高低版本

<font style="color:rgb(15, 17, 21);">优势① 优先级调度（Lane）</font>

| <font style="color:rgb(15, 17, 21);">低版本（RN 0.62）</font> | <font style="color:rgb(15, 17, 21);">高版本（RN 0.69+）</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">所有更新一视同仁</font> | <font style="color:rgb(15, 17, 21);">用户点击 > 输入 > 搜索 > 空闲</font> |
| <font style="color:rgb(15, 17, 21);">高优任务被低优阻塞</font> | <font style="color:rgb(15, 17, 21);">高优任务插队执行</font> |
| <font style="color:rgb(15, 17, 21);">卡顿感知明显</font> | <font style="color:rgb(15, 17, 21);">交互更流畅</font> |


**<font style="color:rgb(15, 17, 21);">举例：</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">用户在输入框打字，同时有个大列表在渲染。</font>

+ <font style="color:rgb(15, 17, 21);">低版本：打字会卡，因为列表渲染占用了主线程</font>
+ <font style="color:rgb(15, 17, 21);">高版本：输入事件优先级高，打断列表渲染，先响应用户</font>

#### <font style="color:rgb(15, 17, 21);">优势② 可中断渲染（Concurrent Rendering）</font>
| <font style="color:rgb(15, 17, 21);">低版本（RN 0.62）</font> | <font style="color:rgb(15, 17, 21);">高版本（RN 0.69+）</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">Render 不可中断</font> | <font style="color:rgb(15, 17, 21);">Render 可中断/恢复</font> |
| <font style="color:rgb(15, 17, 21);">大列表渲染阻塞 UI</font> | <font style="color:rgb(15, 17, 21);">分片执行，让出主线程</font> |
| <font style="color:rgb(15, 17, 21);">白屏/卡顿风险高</font> | <font style="color:rgb(15, 17, 21);">更平滑</font> |


**<font style="color:rgb(15, 17, 21);">举例：</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">1000 个列表项渲染。</font>

+ <font style="color:rgb(15, 17, 21);">低版本：一次渲染完，期间 UI 无响应</font>
+ <font style="color:rgb(15, 17, 21);">高版本：分片渲染，每帧让出时间给用户交互</font>

---

<font style="color:rgb(15, 17, 21);">优势③ 自动批处理（Automatic Batching）</font>

```plain
// 低版本 React 16
setCount(1)  // → 触发一次渲染
setName('a') // → 再触发一次渲染
// 总共渲染 2 次

// 高版本 React 18
setCount(1)  // ┐
setName('a') // ├→ 合并为 1 次渲染
// 总共渲染 1 次
```

**<font style="color:rgb(15, 17, 21);">影响：</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">高版本性能更好，不必要的重复渲染更少。</font>

<font style="color:rgb(15, 17, 21);">优势④ 更新的可预测性</font>

| <font style="color:rgb(15, 17, 21);">低版本（RN 0.62）</font> | <font style="color:rgb(15, 17, 21);">高版本（RN 0.69+）</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">更新立即执行</font> | <font style="color:rgb(15, 17, 21);">更新按优先级执行</font> |
| <font style="color:rgb(15, 17, 21);">行为简单但粗暴</font> | <font style="color:rgb(15, 17, 21);">行为复杂但可控</font> |
| <font style="color:rgb(15, 17, 21);">难以优化</font> | <font style="color:rgb(15, 17, 21);">可以精细化调优</font> |


<font style="color:rgb(15, 17, 21);">"我们目前用的是 RN 0.62，跑在 React 16 上，所以 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">requestUpdateLane</font>`<font style="color:rgb(15, 17, 21);"> 这套 Lane 机制在项目里其实没有启用。但我了解 React 18 引入这套机制之后，对 RN 带来的核心收益主要是</font>**<font style="color:rgb(15, 17, 21);">优先级调度</font>**<font style="color:rgb(15, 17, 21);">和</font>**<font style="color:rgb(15, 17, 21);">可中断渲染</font>**<font style="color:rgb(15, 17, 21);">。比如用户输入和列表渲染不再互相阻塞，大列表的渲染体验会明显更好。如果我们升级到 0.69+，</font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">setState</font>`<font style="color:rgb(15, 17, 21);"> 的底层行为会有本质变化，不再是一口气渲染完，而是按 Lane 优先级交给 Scheduler 去分片执行。"</font>

## 第二节：Bridge 到底怎么通信？（深入拆解）
### <font style="color:rgb(15, 17, 21);">面试追问路线图</font>
<font style="color:rgb(15, 17, 21);">text</font>

```plain
你回答：JS 通过 Bridge 调用 Native
         ↓
面试官：具体怎么调用？
         ↓
你回答：NativeModules
         ↓
面试官：NativeModules 是怎么生成的？
         ↓
你回答：BatchedBridge + MessageQueue
         ↓
面试官：JS 把参数传过去是什么格式？
         ↓
你回答：moduleID + methodID + args
         ↓
面试官：具体数据结构是什么？
         ↓
你回答：平行数组（不是 JSON）
         ↓
面试官：为什么要设计成平行数组？
         ↓
（进阶追问）
         ↓
面试官：为什么不每次直接调用？
         ↓
面试官：JS 和 Native 为什么不能同线程？
```

---

### <font style="color:rgb(15, 17, 21);">第一步：NativeModule 注册（RN 0.62）</font>
<font style="color:rgb(15, 17, 21);">RN 启动时，扫描所有 ReactPackage，每个 Package 提供一批 NativeModule，RN 把所有模块收集起来，生成一个"模块通讯录"。之后 JS 调用 NativeModules.Toast 时，RN 直接在通讯录里找到对应的 Java 类，然后调用它的方法。</font>

### <font style="color:rgb(15, 17, 21);">第二步：JS 如何拿到 NativeModules？</font>
#### <font style="color:rgb(15, 17, 21);">❌</font><font style="color:rgb(15, 17, 21);"> 常见错误回答</font>
<font style="color:rgb(15, 17, 21);">"JS 收到 JSON 配置表"</font>

#### <font style="color:rgb(15, 17, 21);">✅</font><font style="color:rgb(15, 17, 21);"> 正确流程</font>
<font style="color:rgb(15, 17, 21);">启动时，C++ Bridge 生成 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">__fbBatchedBridgeConfig</font>`<font style="color:rgb(15, 17, 21);">：</font>

```plain
global.__fbBatchedBridgeConfig = {
    remoteModuleConfig: [
        ["Toast", ["show", "hide"]],
        ["Network", ["get", "post"]]
    ]
}
```

<font style="color:rgb(15, 17, 21);">JS 侧 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">NativeModules.js</font>`<font style="color:rgb(15, 17, 21);"> 通过 </font>**<font style="color:rgb(15, 17, 21);">genModule</font>**<font style="color:rgb(15, 17, 21);"> 动态生成函数：</font>

```plain
// Libraries/BatchedBridge/NativeModules.js（简化）
function genModule(config, moduleID) {
    let module = {};
    let methods = config[1]; // ["show", "hide"]
    for (let i = 0; i < methods.length; i++) {
        let methodName = methods[i];
        module[methodName] = function(...args) {
            BatchedBridge.enqueueNativeCall(
                moduleID,    // 5
                i,           // 0
                args
            );
        };
    }
    return module;
}
```

<font style="color:rgb(15, 17, 21);">生成后，你就可以写：</font>

<font style="color:rgb(15, 17, 21);">NativeModules.Toast.show("hello");</font>

#### <font style="color:rgb(15, 17, 21);">❗</font><font style="color:rgb(15, 17, 21);">重点纠正</font>
| <font style="color:rgb(15, 17, 21);">错误理解</font> | <font style="color:rgb(15, 17, 21);">正确实现</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">用 Proxy</font> | <font style="color:rgb(15, 17, 21);">用</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">genModule 动态函数生成</font>** |
| <font style="color:rgb(15, 17, 21);">传 JSON</font> | <font style="color:rgb(15, 17, 21);">传</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">moduleID + methodID</font>** |
| <font style="color:rgb(15, 17, 21);">每次都反射查找</font> | **<font style="color:rgb(15, 17, 21);">提前绑定 ID</font>** |


### <font style="color:rgb(15, 17, 21);">第三步：JS 调用 Native 实际发生什么？</font>
<font style="color:rgb(15, 17, 21);">NativeModules.Toast.show("hello")</font>

<font style="color:rgb(15, 17, 21);">实际执行：</font>

```plain
BatchedBridge.enqueueNativeCall(
    5,          // moduleID（Toast）
    0,          // methodID（show）
    ["hello"]   // args
)
```

<font style="color:rgb(15, 17, 21);">进入 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">MessageQueue</font>`<font style="color:rgb(15, 17, 21);">：</font>

```plain
// MessageQueue.js（简化）
class MessageQueue {
    _callsModuleIDs = [];   // [5]
    _callsMethodIDs = [];   // [0]
    _callsParams = [];      // [["hello"]]
    
    enqueueNativeCall(moduleID, methodID, params) {
        this._callsModuleIDs.push(moduleID);
        this._callsMethodIDs.push(methodID);
        this._callsParams.push(params);
    }
}
```

#### <font style="color:rgb(15, 17, 21);">为什么叫"平行数组"？</font>
<font style="color:rgb(15, 17, 21);">不是：</font>

```plain
// ❌ 不是这样
[
    { moduleID: 5, methodID: 0, params: ["hello"] }
]
```

<font style="color:rgb(15, 17, 21);">而是：</font>

```plain
// ✅ 三个数组并列存储
moduleIDs: [5, 7, 2]
methodIDs: [0, 1, 3]
params:    [["hello"], ["url"], [100]]
```

---

### <font style="color:rgb(15, 17, 21);">第四步：为什么要 Batch？</font>
#### <font style="color:rgb(15, 17, 21);">❌</font><font style="color:rgb(15, 17, 21);"> 错误回答</font>
<font style="color:rgb(15, 17, 21);">"为了减少网络请求" / "5ms 定时器攒一批"</font>

#### <font style="color:rgb(15, 17, 21);">✅</font><font style="color:rgb(15, 17, 21);"> 正确回答</font>
<font style="color:rgb(15, 17, 21);">不是定时器，而是</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">JS Event Loop 的 flush 时机</font>**<font style="color:rgb(15, 17, 21);">。</font>

<font style="color:rgb(15, 17, 21);">触发条件：</font>

<font style="color:rgb(15, 17, 21);">text</font>

```plain
JS 执行完当前 Call Stack
    ↓
没有 pending JS work
    ↓
nativeFlushQueueImmediate() 被调用
```

#### <font style="color:rgb(15, 17, 21);">为什么必须 Batch？</font>
**<font style="color:rgb(15, 17, 21);">核心原因：跨 Runtime 调用极贵。</font>**

<font style="color:rgb(15, 17, 21);">每次</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">JS → C++ → Java</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">都要经历：</font>

| <font style="color:rgb(15, 17, 21);">成本类型</font> | <font style="color:rgb(15, 17, 21);">具体内容</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">Runtime Crossing</font> | <font style="color:rgb(15, 17, 21);">JS Engine → C++ → Java，context switch</font> |
| <font style="color:rgb(15, 17, 21);">JNI Cost</font> | <font style="color:rgb(15, 17, 21);">method lookup、参数 boxing/unboxing</font> |
| <font style="color:rgb(15, 17, 21);">Marshalling</font> | <font style="color:rgb(15, 17, 21);">JS Object → folly::dynamic → ReadableArray</font> |
| <font style="color:rgb(15, 17, 21);">GC 压力</font> | <font style="color:rgb(15, 17, 21);">频繁创建临时对象</font> |


**<font style="color:rgb(15, 17, 21);">Batch 的本质：减少 Runtime Crossing 次数。</font>**

<font style="color:rgb(15, 17, 21);">text</font>

```plain
不 Batch：100 次调用 → 100 次 JNI
Batch：   100 次调用 → 1 次 JNI
```

---

### <font style="color:rgb(15, 17, 21);">第五步：Bridge 真实传输结构（源码级）</font>
<font style="color:rgb(15, 17, 21);">JS → Native 的数据：</font>

| <font style="color:rgb(15, 17, 21);">错误理解</font> | <font style="color:rgb(15, 17, 21);">正确实现</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">JSON 字符串</font> | **<font style="color:rgb(15, 17, 21);">folly::dynamic</font>** |
| <font style="color:rgb(15, 17, 21);">JSONObject</font> | **<font style="color:rgb(15, 17, 21);">ReadableNativeArray</font>** |


#### <font style="color:rgb(15, 17, 21);">JS → C++ 层</font>
<font style="color:rgb(15, 17, 21);">JS 的数组经过 JSI 绑定，变成 C++ 的：</font>

<font style="color:rgb(15, 17, 21);">cpp</font>

<font style="color:rgb(15, 17, 21);">folly::dynamic</font>

<font style="color:rgb(15, 17, 21);">支持类型：</font>

<font style="color:rgb(15, 17, 21);">cpp</font>

<font style="color:rgb(15, 17, 21);">int, double, string, array, object, bool, null</font>

<font style="color:rgb(15, 17, 21);">实际传输的是：</font>

<font style="color:rgb(15, 17, 21);">cpp</font>

```plain
folly::dynamic[
    moduleIDs,   // [5]
    methodIDs,   // [0]
    params,      // [["hello"]]
    callID       // 1
]
```

#### <font style="color:rgb(15, 17, 21);">C++ → Java 层</font>
<font style="color:rgb(15, 17, 21);">C++ 的</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">folly::dynamic</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">通过 JNI 转成：</font>

<font style="color:rgb(15, 17, 21);">java</font>

<font style="color:rgb(15, 17, 21);">ReadableNativeArray</font>

**<font style="color:rgb(15, 17, 21);">不是 JSONObject，不是 JSONArray。</font>**

<font style="color:rgb(15, 17, 21);">Java 层收到的就是</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">ReadableNativeArray</font>`<font style="color:rgb(15, 17, 21);">：</font>

<font style="color:rgb(15, 17, 21);">java</font>

```plain
ReadableNativeArray args = ...;
String text = args.getString(0); // "hello"
```

---

### <font style="color:rgb(15, 17, 21);">第六步：Java 如何执行？</font>
```plain
CatalystInstanceImpl
    ↓
JavaModuleWrapper
    ↓
JavaMethodWrapper
    ↓
Method.invoke()
    ↓
@ReactMethod
    ↓
Toast.show()
```

<font style="color:rgb(15, 17, 21);">参数转换靠</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">ArgumentExtractor</font>`<font style="color:rgb(15, 17, 21);">：</font>

<font style="color:rgb(15, 17, 21);">参数不一致时，RN 不会做转换或容错，而是直接在 Native 侧的 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">ArgumentExtractor</font>`<font style="color:rgb(15, 17, 21);"> 或 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">JavaMethodWrapper</font>`<font style="color:rgb(15, 17, 21);"> 中抛出 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">IllegalArgumentException</font>`<font style="color:rgb(15, 17, 21);">，比如参数数量不匹配或类型不匹配。由于 Bridge 通信是异步的，JS 侧不会立即收到异常反馈，所以这种错误通常需要通过日志排查，或者用 Promise / Callback 的错误回调来捕获。这也说明 NativeModule 的方法签名必须和 JS 调用严格保持一致，RN 没有动态类型转换机制。</font>

```plain
@ReactMethod
public void show(String text) {
    Toast.makeText(context, text, ...).show();
}
```

`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">String</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">从</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">ReadableArray</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">中提取。</font>

## <font style="color:rgb(15, 17, 21);">第三节：完整调用链（源码级最终版）</font>
```plain
JS 代码
NativeModules.Toast.show("hello")
    ↓
NativeModules.js（genModule 动态生成）
    ↓
BatchedBridge.enqueueNativeCall(moduleID, methodID, args)
    ↓
MessageQueue（平行数组存储：moduleIDs / methodIDs / params）
    ↓
JS EventLoop flush（call stack 清空后触发）
    ↓
nativeFlushQueueImmediate()
    ↓
C++ Bridge（JSI 绑定）
    ↓
folly::dynamic（C++ 动态类型容器）
    ↓
JNI 跨 Runtime 调用
    ↓
ReadableNativeArray（Java 侧接收）
    ↓
CatalystInstanceImpl（分发）
    ↓
JavaModuleWrapper（查找模块）
    ↓
JavaMethodWrapper（查找方法）
    ↓
@ReactMethod 注解方法（参数由 ArgumentExtractor 转换）
    ↓
ToastModule.show("hello")  // 真正的 Native 执行
```

## <font style="color:rgb(15, 17, 21);">第四节：面试分水岭——设计动机 + 架构取舍</font>
```plain
你回答：Bridge 用 MessageQueue 批处理
        ↓
面试官：为什么不每次直接调用？
        ↓
面试官：JNI 调用到底贵在哪？
        ↓
面试官：为什么不用共享内存？
        ↓
面试官：JS 和 Native 为什么不能同线程？
```

---

### <font style="color:rgb(15, 17, 21);">追问一：为什么不每次直接调用？</font>
#### <font style="color:rgb(15, 17, 21);">❌</font><font style="color:rgb(15, 17, 21);"> 错误回答</font>
<font style="color:rgb(15, 17, 21);">"为了性能优化"</font>

#### <font style="color:rgb(15, 17, 21);">✅</font><font style="color:rgb(15, 17, 21);"> 正确回答</font>
<font style="color:rgb(15, 17, 21);">每次</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">JS → Native</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">调用都要经历：</font>

<font style="color:rgb(15, 17, 21);">text</font>

```plain
JS thread
    ↓ pause
switch to native thread
    ↓
JNI method lookup
    ↓
parameter marshalling
    ↓
execute Java method
    ↓
switch back to JS thread
    ↓ resume
```

<font style="color:rgb(15, 17, 21);">这是一整套</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">Runtime Crossing</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">流程。</font>

**<font style="color:rgb(15, 17, 21);">每次调用都完整走一遍，100 次调用 = 100 倍开销。</font>**

<font style="color:rgb(15, 17, 21);">Batch 的核心目标是：</font>

**<font style="color:rgb(15, 17, 21);">把 100 次 Runtime Crossing 减少到 1 次。</font>**

---

### <font style="color:rgb(15, 17, 21);">追问二：JNI 调用到底贵在哪？</font>
| <font style="color:rgb(15, 17, 21);">成本</font> | <font style="color:rgb(15, 17, 21);">说明</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">Method Lookup</font> | <font style="color:rgb(15, 17, 21);">每次调用需要查找 method ID（需缓存）</font> |
| <font style="color:rgb(15, 17, 21);">Parameter Boxing</font> | <font style="color:rgb(15, 17, 21);">int → jint，String → jstring</font> |
| <font style="color:rgb(15, 17, 21);">Thread State Change</font> | <font style="color:rgb(15, 17, 21);">从 JS 线程切换到 Native 线程</font> |
| <font style="color:rgb(15, 17, 21);">GC Barrier</font> | <font style="color:rgb(15, 17, 21);">跨 Runtime 的对象引用需要 GC 管理</font> |
| <font style="color:rgb(15, 17, 21);">Marshalling</font> | <font style="color:rgb(15, 17, 21);">JS Object → C++ → Java Object</font> |


**<font style="color:rgb(15, 17, 21);">单次 JNI 调用可能只要几微秒，但 60fps 动画每帧都调就是灾难。</font>**

---

### <font style="color:rgb(15, 17, 21);">追问三：为什么不用共享内存？</font>
| <font style="color:rgb(15, 17, 21);">方案</font> | <font style="color:rgb(15, 17, 21);">问题</font> |
| --- | --- |
| <font style="color:rgb(15, 17, 21);">JS heap </font><font style="color:rgb(15, 17, 21);">↔</font><font style="color:rgb(15, 17, 21);"> Native heap 共享</font> | <font style="color:rgb(15, 17, 21);">内存模型不同，GC 不一致</font> |
| <font style="color:rgb(15, 17, 21);">共享 C++ 层对象</font> | <font style="color:rgb(15, 17, 21);">JS 无法直接操作 C++ 对象</font> |
| <font style="color:rgb(15, 17, 21);">直接指针传递</font> | <font style="color:rgb(15, 17, 21);">JS GC 无法管理 Native 内存</font> |


#### <font style="color:rgb(15, 17, 21);">根本原因：</font>
**<font style="color:rgb(15, 17, 21);">JS 和 Native 的 GC 是两套独立系统，无法安全共享对象引用。</font>**

---

### <font style="color:rgb(15, 17, 21);">追问四：JS 和 Native 为什么不能同线程？</font>
#### <font style="color:rgb(15, 17, 21);">标准答案：</font>
<font style="color:rgb(15, 17, 21);">JS 引擎设计决定它必须跑在</font>**<font style="color:rgb(15, 17, 21);">单线程 Event Loop</font>**<font style="color:rgb(15, 17, 21);">：</font>

<font style="color:rgb(15, 17, 21);">text</font>

```plain
JS 线程特点：
- 事件循环驱动
- 无抢占调度
- 不可并行执行多个 JS Context

Native 线程特点：
- 抢占式多任务
- UI 线程 + 工作线程池
- OS 级线程调度
```

#### <font style="color:rgb(15, 17, 21);">如果合并：</font>
```plain
JS 跑在 UI 线程
    ↓
JS 执行时间长 → UI 卡顿
OR
UI 操作时间长 → JS 无法执行 → 事件堆积
```

**<font style="color:rgb(15, 17, 21);">所以 RN 的设计是：</font>**

```plain
JS 逻辑 → JS Thread（独立）
UI 渲染 → UI Thread（主线程）
通信方式 → Bridge（异步）
```

<font style="color:rgb(15, 17, 21);">这是架构层面的</font>**<font style="color:rgb(15, 17, 21);">强制隔离</font>**<font style="color:rgb(15, 17, 21);">，不是设计失误。</font>

## <font style="color:rgb(15, 17, 21);">第五节：面试标准答案（完整背诵版）</font>
### <font style="color:rgb(15, 17, 21);">如果面试官问："Bridge 到底怎么通信的？"</font>
<font style="color:rgb(15, 17, 21);">React Native 的 Bridge 本质是一个</font>**<font style="color:rgb(15, 17, 21);">跨 Runtime 的批量调度系统</font>**<font style="color:rgb(15, 17, 21);">，而不是传统的 RPC 或 JSON 通信机制。</font>

<font style="color:rgb(15, 17, 21);">JS 侧通过 MessageQueue 将 Native 调用转换为</font>**<font style="color:rgb(15, 17, 21);">平行数组结构</font>**<font style="color:rgb(15, 17, 21);">（moduleIDs、methodIDs、params 分开存储），在 JS EventLoop 结束时统一 flush，通过 JSI 转为 C++ 的 folly::dynamic，再通过 JNI 进入 Java 层，最终通过 CatalystInstance 分发到对应的 NativeModule。</font>

<font style="color:rgb(15, 17, 21);">设计 Batch 的核心原因不是简单的性能优化，而是为了</font>**<font style="color:rgb(15, 17, 21);">减少 JS Runtime 和 Native Runtime 之间的跨边界调用次数</font>**<font style="color:rgb(15, 17, 21);">。每次跨 Runtime 都涉及线程切换、参数 marshalling、JNI 开销和 GC 压力。</font>

<font style="color:rgb(15, 17, 21);">同时由于 JS 和 Native 的</font>**<font style="color:rgb(15, 17, 21);">内存模型与线程模型完全不同</font>**<font style="color:rgb(15, 17, 21);">，JS 是单线程 Event Loop，Native 是多线程抢占式调度，因此无法使用共享内存或直接函数调用，只能通过 Bridge 做异步解耦通信。这也是后来 JSI 和 Fabric 出现的原因。</font>

## <font style="color:rgb(15, 17, 21);">📊</font><font style="color:rgb(15, 17, 21);"> 本章考点地图</font>
| <font style="color:rgb(15, 17, 21);">考点</font> | <font style="color:rgb(15, 17, 21);">难度</font> | <font style="color:rgb(15, 17, 21);">出现频率</font> |
| --- | --- | --- |
| <font style="color:rgb(15, 17, 21);">Bridge 为什么存在</font> | <font style="color:rgb(15, 17, 21);">⭐⭐</font> | <font style="color:rgb(15, 17, 21);">100%</font> |
| <font style="color:rgb(15, 17, 21);">NativeModule 注册流程</font> | <font style="color:rgb(15, 17, 21);">⭐⭐⭐</font> | <font style="color:rgb(15, 17, 21);">80%</font> |
| <font style="color:rgb(15, 17, 21);">MessageQueue 平行数组</font> | <font style="color:rgb(15, 17, 21);">⭐⭐⭐⭐</font> | <font style="color:rgb(15, 17, 21);">60%</font> |
| <font style="color:rgb(15, 17, 21);">Batch 的原因</font> | <font style="color:rgb(15, 17, 21);">⭐⭐⭐⭐</font> | <font style="color:rgb(15, 17, 21);">90%</font> |
| <font style="color:rgb(15, 17, 21);">folly::dynamic / ReadableArray</font> | <font style="color:rgb(15, 17, 21);">⭐⭐⭐⭐</font> | <font style="color:rgb(15, 17, 21);">50%</font> |
| <font style="color:rgb(15, 17, 21);">为什么不用共享内存</font> | <font style="color:rgb(15, 17, 21);">⭐⭐⭐⭐⭐</font> | <font style="color:rgb(15, 17, 21);">40%</font> |
| <font style="color:rgb(15, 17, 21);">JS 和 Native 为什么不同线程</font> | <font style="color:rgb(15, 17, 21);">⭐⭐⭐⭐⭐</font> | <font style="color:rgb(15, 17, 21);">30%</font> |




## 第三章：JSI 完整版
### 📍 本章定位图
```plain
                    JavaScript
                   (Business Code)
                          │
                          ▼
                   Hermes Runtime
                          │
                          ▼
                   React Runtime
                          │
                          ▼
                 React Native Renderer
                          │
                          ▼
          ┌───────────────┴───────────────┐
          │                               │
      Old Architecture                New Architecture
      Bridge + UIManager        ╔═══════════════════════╗
                                ║   JSI（本章内容）     ║
                                ║   + Fabric            ║
                                ║   + TurboModule       ║
                                ╚═══════════════════════╝
          │                               │
          ▼                               ▼
                   Android Native Layer
```

JSI 出现的位置：**替代 Bridge，成为 JS ****↔**** C++ ****↔**** Native 的通信层。**



## 第一节：为什么 Bridge 一定会失败？
### Bridge 的完整通信路径
```plain
JS Object（Hermes 堆中）
        │
        ▼
JSON.stringify()      ← CPU 密集
        │
        ▼
JSON 字符串
        │
        ▼
JNI 跨 Runtime        ← 线程切换
        │
        ▼
JSON.parse()          ← CPU 密集
        │
        ▼
Java Object（ART 堆中）
```

### Bridge 的真正瓶颈
很多人以为是 JNI 慢。

**其实 JNI 不是最大的问题。**

真正的瓶颈是：

> **JS Object ****↔**** JSON ****↔**** Java Object 的两次转换。**
>

每次通信都要：

| 步骤 | 操作 | 成本 |
| --- | --- | --- |
| ① | JS Object → JSON 字符串 | 遍历对象、序列化 |
| ② | JSON 字符串 → Java Object | 解析、构建对象 |
| ③ | 反向同样再来一遍 | 同上 |


**10000 个 Marker 传一次 = 10000 次转换。**

### Facebook 的结论
> **"The Bridge became the bottleneck."**
>

不是 Bridge 实现不好，而是**架构决定了它一定会慢**。

## 第二节：JSI 是什么？
### ❌ 常见错误回答
> "JSI 是一个更快的 Bridge。"
>

### ✅ 正确理解
JSI 的全称是 **JavaScript Interface**。

它本质上是：

> **一套 JavaScript Runtime 的 C++ API 标准。**
>

不是通信层，而是**接口层**。

### 用一句话解释
```plain
JSI = JS 引擎的"标准化 C++ 操作手册"
```

它定义了：

```cpp
// 如何创建 JS 对象
jsi::Object obj(runtime);

// 如何读取 JS 属性
jsi::Value name = obj.getProperty(runtime, "name");

// 如何调用 JS 函数
jsi::Function fn = ...;
jsi::Value result = fn.call(runtime, args);
```

**任何 JS 引擎（Hermes、JSC、V8），只要实现这套接口，RN 就能用。**

## 第三节：为什么 JSI 不需要 JSON？
### Bridge 模式（基于消息）
```plain
JS:  "我要调用 Toast.show('hello')"
      ↓
序列化成消息 → 发送 → 接收 → 解析
```

### JSI 模式（基于共享 Runtime）
```cpp
// Native 直接拿到 JS Runtime 的引用
jsi::Runtime& runtime = ...;

// 直接读取 JS 对象
jsi::String str = runtime.global()
    .getProperty(runtime, "name")
    .asString(runtime);

// 直接调用 JS 函数
jsi::Function fn = ...;
fn.call(runtime, args);
```

### 画图对比
**Bridge：**

```latex
JS Runtime           C++/Java
     │                   │
   {name:"Tom"}          │
     │                   │
     ├─ 序列化 ─────────→│
     │                   ├─ 反序列化
     │                   │
     │                   ├─ 执行
     │                   │
     │←─ 序列化 ─────────┤
     │                   │
  收到结果                │
```

**JSI：**

```latex
JS Runtime ←──── 共享 ────→ C++/Java
     │                        │
   {name:"Tom"}               │
     │                        │
     ├─ 直接通过 JSI API 访问 ─┤
     │                        │
  拿到结果                     │
```

**核心区别：JSI 不需要"复制+转换"，而是"直接访问"。**

## 第四节：Runtime 到底是什么？
### 很多人不懂 Runtime
面试官问：

> "Runtime 是什么？"
>

### ✅ 回答
Runtime 是 JS 引擎内部的一个**执行环境容器**。

它里面装着：

```plain
Runtime（执行环境）
    ├── Global Object（globalThis）
    ├── 所有 JS 对象（Object、Array、Function...）
    ├── 执行栈（Call Stack）
    ├── 堆内存（Heap）
    └── 内置函数（console、setTimeout...）
```

### 在代码层面
```cpp
// Hermes 内部
class HermesRuntime : public jsi::Runtime {
    // 维护所有 JS 对象
    // 管理 GC
    // 执行 JS 代码
};
```

### 画图
```latex
┌─────────────────────────────────┐
│         HermesRuntime           │
│  ┌───────────────────────────┐  │
│  │   Global Object           │  │
│  │   ├── console             │  │
│  │   ├── setTimeout          │  │
│  │   ├── myVariable: "hello" │  │
│  │   └── myFunction: fn()    │  │
│  ├───────────────────────────┤  │
│  │   Heap（所有 JS 对象）    │  │
│  │   ├── Object1             │  │
│  │   ├── Array1              │  │
│  │   └── Function1           │  │
│  └───────────────────────────┘  │
│          执行栈                  │
│           GC                     │
└─────────────────────────────────┘
```

### 一句话总结
> **Runtime = JS 引擎里那个"装着所有 JS 东西的大盒子"。**
>

JSI 给了 Native 一个**打开这个盒子的钥匙**。

## 第五节：HostObject 到底是什么？
### 先回忆 Bridge
JS 调用 Native 方法时，要经过消息队列。

但如果 Native 能直接**变成一个 JS 对象**呢？

### HostObject 的定义
```cpp
// C++ 侧
class CameraHostObject : public jsi::HostObject {
public:
    // 当 JS 访问 camera.xxx 时，会调用这个方法
    jsi::Value get(jsi::Runtime& rt, const jsi::PropNameID& name) override {
        std::string propName = name.utf8(rt);
        
        if (propName == "takePhoto") {
            // 返回一个 HostFunction
            return jsi::Function::createFromHostFunction(
                rt,
                jsi::PropNameID::forUtf8(rt, "takePhoto"),
                0,
                [](jsi::Runtime& rt, ...) -> jsi::Value {
                    // 真正执行拍照逻辑
                    return jsi::String::createFromUtf8(rt, "photo.jpg");
                }
            );
        }
        
        return jsi::Value::undefined();
    }
};
```

### JS 侧的使用
```javascript
// JS 侧
const camera = new NativeObject(CameraHostObject);

// 这一行直接进入 C++ 的 HostObject::get
const result = camera.takePhoto();

// 没有 JSON，没有 Bridge，没有 JNI（除非 C++ 再调 Java）
```

### 画图
```latex
JS 侧                          C++ 侧
  │                               │
camera.takePhoto()                │
  │                               │
  ├──────────────────────────────→│ HostObject::get("takePhoto")
  │                               │
  │←──────────────────────────────┤ 返回 HostFunction
  │                               │
执行 HostFunction                  │
  │                               │
  ├──────────────────────────────→│ C++ 执行拍照逻辑
  │                               │
  │←──────────────────────────────┤ 返回结果
  │                               │
拿到结果                          │
```

### 一句话总结
> **HostObject 让 C++ 对象看起来像一个 JS 对象，JS 访问它的属性/方法时，直接进入 C++ 函数，不需要任何序列化。**
>

## 第六节：HostFunction 又是什么？
### 简单版
HostObject 是"对象"。

HostFunction 是"函数"。

### 注册一个 HostFunction
```cpp
// C++ 侧
auto multiply = jsi::Function::createFromHostFunction(
    runtime,
    jsi::PropNameID::forUtf8(runtime, "multiply"),
    2,  // 参数个数
    [](jsi::Runtime& runtime, 
       const jsi::Value& thisVal,
       const jsi::Value* args, 
       size_t count) -> jsi::Value {
        
        double a = args[0].asNumber();
        double b = args[1].asNumber();
        
        return jsi::Value(a * b);
    }
);

// 挂到 global 上
runtime.global().setProperty(runtime, "multiply", std::move(multiply));
```

### JS 侧使用
```javascript
// JS 侧
const result = multiply(2, 3);  // 6

// 直接同步返回，没有异步消息
```

### Bridge vs JSI
|  | Bridge | JSI |
| --- | --- | --- |
| 调用方式 | 发送消息 | 直接函数调用 |
| 参数传递 | 序列化为 JSON | 直接传 Value |
| 返回值 | 异步回调 | 同步返回 |
| 性能 | 慢 | 快 |


## 第七节：为什么 JSI 支持同步调用？
### Bridge 为什么必须是异步？
```latex
JS 调用 Native
    ↓
发送消息到队列
    ↓
JS 继续执行（不等结果）
    ↓
Native 执行完，通过回调返回
```

如果 Bridge 是同步的：

```latex
JS 调用 Native
    ↓
JS 线程等待
    ↓
Native 执行（可能 3 秒）
    ↓
JS 线程恢复
    ↓
整个 RN 卡死 3 秒
```

所以 Bridge **被迫异步**。

### JSI 为什么可以同步？
因为 JSI 调用是**直接函数调用**：

```latex
JS 调用 multiply(2, 3)
    ↓
直接进入 C++ 函数
    ↓
C++ 计算完立即返回
    ↓
JS 拿到结果，继续执行
```

**如果 C++ 函数里不 sleep、不卡 IO，就不会阻塞。**

### 但是有一个陷阱
```cpp
// ❌ 千万不要这样写
auto badFunction = jsi::Function::createFromHostFunction(
    runtime,
    ...,
    [](...) -> jsi::Value {
        std::this_thread::sleep_for(std::chrono::seconds(5));
        return jsi::Value(42);
    }
);
```

JS 调用会**卡死 5 秒**。

### 一句话总结
> **JSI 支持同步，但同步不等于"一定快"。如果 C++ 层执行耗时操作，JS 一样会卡死。所以同步只适合轻量级、快速返回的操作（如读取 MMKV、获取设备信息等）。**
>

## 第八节：为什么 TurboModule 必须建立在 JSI 上？
### 老架构 NativeModule
```latex
JS
 │
 ▼
Bridge（序列化 JSON）
 │
 ▼
JNI
 │
 ▼
Java NativeModule
```

问题：

+ 每次调用都要序列化
+ 只能异步
+ 启动时加载所有模块（即使没用）

### 新架构 TurboModule
```latex
JS
 │
 ▼
JSI
 │
 ▼
C++ TurboModule（直接访问）
 │
 ▼
Java（按需调用）
```

三个核心改进：

| 对比 | NativeModule | TurboModule |
| --- | --- | --- |
| 通信方式 | Bridge 消息 | JSI 直接调用 |
| 同步/异步 | 只能异步 | 可同步可异步 |
| 加载方式 | 启动时全部加载 | 按需懒加载 |


### 为什么叫 Turbo？
> 不是"涡轮加速"的意思。
>

真正含义是：**模块可以被 JS 直接引用，像普通 JS 对象一样调用，不需要通过 Bridge。**

<font style="color:rgb(15, 17, 21);">TurboModule 必须建立在 JSI 上，因为 JSI 解决了旧架构中最核心的两个障碍：</font>

1. **<font style="color:rgb(15, 17, 21);">类型边界问题</font>**<font style="color:rgb(15, 17, 21);">：旧架构中 JS 和 Native 无法直接持有对方的对象引用，只能通过 Bridge 传 JSON 消息。JSI 允许 C++ 对象（HostObject）直接暴露给 JS，JS 调用它时就是一次普通的函数调用，不需要序列化，不需要走消息队列。</font>
2. **<font style="color:rgb(15, 17, 21);">同步调用能力</font>**<font style="color:rgb(15, 17, 21);">：因为 JSI 调用是同步函数调用，JS 线程会等待 C++ 层执行完成再继续，所以 TurboModule 可以支持同步方法。这在旧架构中是不可能的，因为 Bridge 是异步消息队列。</font>
3. **<font style="color:rgb(15, 17, 21);">按需加载</font>**<font style="color:rgb(15, 17, 21);">：旧架构所有模块在启动时就要把配置表注入 JS，TurboModule 通过 JSI 的懒加载机制，只有 JS 真正</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">require()</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">某个模块时才初始化和绑定，未使用的模块完全不加载。</font>

<font style="color:rgb(15, 17, 21);">所以 TurboModule 不是“Bridge 的加速版”，而是 </font>**<font style="color:rgb(15, 17, 21);">“通信模型的根本改变”</font>**<font style="color:rgb(15, 17, 21);"> ——从消息传递变成了函数调用。这也是为什么它只能建立在 JSI 之上的根本原因。</font>**<font style="color:rgb(15, 17, 21);">是的，旧架构中模块确实也是在启动时通过 </font>**`**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">ReactPackage</font>**`**<font style="color:rgb(15, 17, 21);"> 加载的，但它们被“全部实例化”并“全部注入到 JS 侧”，而 TurboModule 的懒加载本质是“只注册 Factory，不创建实例，等 JS 真正用到时才创建”。	</font>**

## 第九节：为什么 Fabric 必须建立在 JSI 上？
### Fabric 需要大量同步操作
Fabric 是 RN 的新渲染系统，它需要：

1. **同步布局测量**

```latex
JS 计算布局 → 需要知道 Native 测量结果
如果走 Bridge：发消息 → 等回传 → 慢
如果走 JSI：同步拿到测量结果 → 快
```

2. **Shadow Tree 同步**

```latex
Fabric 在 C++ 层维护 Shadow Tree
JS 通过 JSI 直接操作这棵树
不需要序列化
```

3. **同步 Commit**

```latex
JS 触发更新 → 同步提交到 Fabric C++ 层
不需要排队等 Bridge
```

### 画图
```latex
JS 侧                          C++ 侧
  │                               │
setState()                        │
  │                               │
  ▼                               │
Fiber 计算                        │
  │                               │
  ▼                               │
Commit                            │
  │                               │
  ├────────── JSI ──────────────→│ Fabric ShadowTree
  │                               │
  │←────────── JSI ──────────────┤ 同步返回
  │                               │
  ▼                               │
继续执行                          │
```

### 一句话总结
> **Fabric 需要 JS 和 Native 之间的高频、低延迟通信，Bridge 做不到，JSI 可以。**
>

## 第十节：C++ 为什么是核心？
### 很多人困惑
> "为什么 JSI 用 C++，不直接用 Java？"
>

### 答案
因为 RN 要**跨平台**。

```latex
JSI（C++ API）
    ├── Android 实现 → JNI → Java/Kotlin
    └── iOS 实现 → Objective-C++ → Swift/ObjC
```

如果 JSI 用 Java 实现，iOS 怎么办？

如果 JSI 用 Objective-C 实现，Android 怎么办？

**C++ 是唯一能同时跑在 Android 和 iOS 上的语言。**

### 分层架构
```latex
┌────────────────────────────────────────┐
│   JS 引擎（Hermes / JSC）              │
│   实现了 JSI 接口                       │
├────────────────────────────────────────┤
│   JSI（C++ API 标准）                  │
│   ├── jsi::Runtime                     │
│   ├── jsi::Object                      │
│   ├── jsi::HostObject                  │
│   └── jsi::Function                    │
├────────────────────────────────────────┤
│   C++ 层（Fabric、TurboModule）        │
├────────────────────────────────────────┤
│   JNI / Objective-C++ 桥接              │
├────────────────────────────────────────┤
│   平台层（Android / iOS）              │
└────────────────────────────────────────┘
```



## 第十一节：JSI 有没有缺点？（高阶开放题）
### ✅ 优点
+ 快（无需序列化）
+ 同步支持
+ 跨平台（C++ 标准）
+ 可扩展

### ❌ 缺点和风险
**① 同步调用可能阻塞 JS 线程**

```cpp
// 如果 C++ 层做耗时操作，JS 线程会被卡住
```

**② 内存管理复杂**

```cpp
// HostObject 被 JS 引用，但 C++ 也持有指针
// 谁负责释放？GC 和手动管理如何协调？
```

**③ 崩溃风险更高**

Bridge 崩溃：JS 侧抛异常。

JSI 崩溃：C++ 段错误 → 整个 App 闪退。

**④ 调试更困难**

Bridge 可以看 JSON 消息。

JSI 是直接函数调用，难以追踪。

### 面试回答
> "JSI 解决了 Bridge 的性能瓶颈，但也引入了新的复杂度：C++ 内存管理需要更谨慎，同步调用如果使用不当会阻塞 UI，而且 C++ 层崩溃会直接导致 App 闪退，不像 Bridge 的异常可以被 JS 捕获。所以 JSI 是性能优化，但不是银弹。"
>

## 第十二节：完整对比总结
|  | Bridge（旧） | JSI（新） |
| --- | --- | --- |
| 本质 | 消息队列 | Runtime API |
| 通信方式 | 发送/接收消息 | 直接函数调用 |
| 数据格式 | JSON / folly::dynamic | jsi::Value |
| 序列化 | 需要 | 不需要 |
| 线程模型 | JS 线程 ↔ Native 线程 | JS 线程直接进入 C++ |
| 同步/异步 | 只能异步 | 可同步可异步 |
| 性能 | 慢 | 快 |
| 内存管理 | GC 各自管理 | JS GC + C++ 手动管理 |
| 崩溃风险 | 低（异常可捕获） | 高（段错误会闪退） |
| 调试难度 | 中 | 高 |


## 第十三节：面试标准答案
### 问题：JSI 是什么？为什么比 Bridge 快？
> JSI 全称 JavaScript Interface，它是一套 JavaScript Runtime 的 C++ API 标准，而不是一个通信层。Hermes、JSC 等引擎只要实现这套 API，RN 就能通过统一的接口操作 JS 对象。
>
> 相比 Bridge，JSI 快在三个层面：
>
> 第一，**不需要序列化**。Bridge 每次通信都要把 JS Object 转成 JSON，再转成 Java Object，涉及两次转换和内存拷贝。JSI 直接操作 Runtime 中的 jsi::Value，没有中间格式。
>
> 第二，**支持同步调用**。Bridge 基于消息队列，必须异步。JSI 是直接函数调用，Native 可以同步返回结果，适合轻量级高频操作。
>
> 第三，**减少跨 Runtime 切换**。Bridge 每次调用都要从 JS 线程切换到 Native 线程。JSI 的 HostObject 和 HostFunction 机制让 JS 可以直接进入 C++ 层执行，减少了上下文切换。
>
> TurboModule 和 Fabric 都建立在 JSI 之上，本质上是因为它们都需要 JS 和 Native 之间高频、低延迟的通信，而 Bridge 的序列化+异步模型无法满足这个需求。
>

## 📊 本章考点地图
| 考点 | 难度 | 出现频率 |
| --- | --- | --- |
| JSI 是什么 | ⭐⭐ | 100% |
| 和 Bridge 的区别 | ⭐⭐⭐ | 100% |
| 为什么不需要 JSON | ⭐⭐⭐ | 80% |
| HostObject / HostFunction | ⭐⭐⭐⭐ | 60% |
| 为什么支持同步 | ⭐⭐⭐⭐ | 70% |
| 和 TurboModule 的关系 | ⭐⭐⭐ | 60% |
| 和 Fabric 的关系 | ⭐⭐⭐ | 50% |
| C++ 内存管理风险 | ⭐⭐⭐⭐⭐ | 30% |
| 为什么 C++ 是核心 | ⭐⭐⭐⭐ | 40% |


## 第四章：JSI + JNI（完整版）
## 第一节：JSI 去掉了什么？
### ✅ 正确答案
JSI 去掉的是：

```latex
Bridge（消息队列 + JSON 序列化）
```

不是：

```latex
JNI
```

### 对比图
**Bridge 时代：**

```plain
JS
 │
 ▼
Bridge（MessageQueue + JSON 序列化）
 │
 ▼
JNI
 │
 ▼
Java
```

**JSI 时代：**

```plain
JS
 │
 ▼
JSI（直接函数调用，无序列化）
 │
 ▼
C++
 │
 ▼
JNI
 │
 ▼
Java
```

### 为什么 JNI 还在？
因为 Android 的系统能力（Camera、Location、Bluetooth、Toast 等）仍然在 Java Framework 中。

C++ 不能直接调用这些 Java API，必须通过 JNI。

### 一句话总结
> **JSI 替代的是 Bridge 的消息通信模型，而不是 JNI。JNI 依然存在，但调用次数大幅减少，且不再有 JSON 序列化开销。**
>

## 第二节：为什么一定要经过 C++？
### 有人会问
> "为什么 JSI 不设计成 JS 直接调 Java？"
>

### 答案：跨平台
```plain
                    JSI（C++ API）
                           │
         ┌─────────────────┴─────────────────┐
         │                                   │
    Android                               iOS
         │                                   │
    JNI（C++ → Java）              ObjC++（C++ → ObjC）
         │                                   │
    Java/Kotlin                      Objective-C/Swift
```

如果 JSI 直接设计成 JS → Java：

+ iOS 怎么办？
+ 需要维护两套完全不同的实现

**C++ 是唯一能同时运行在 Android 和 iOS 上的编译型语言。**

### 另外三个原因
| 原因 | 说明 |
| --- | --- |
| Hermes 本身就是 C++ | JS 引擎是 C++ 写的，JSI 直接和引擎同层 |
| Fabric 是 C++ | 新渲染系统在 C++ 层管理 Shadow Tree |
| Yoga 是 C++ | 布局引擎本身就是 C++ |


### 一句话总结
> **C++ 是 RN 新架构的"通用语"，Android 和 iOS 都能理解，所以所有核心逻辑都放在 C++ 层，平台差异通过 JNI/ObjC++ 适配。**
>

## 第三节：HostFunction 调 Java 到底发生什么？
### 完整流程
```plain
JS 代码
Camera.takePhoto()
        │
        ▼
Hermes Runtime 识别：这是 HostFunction
        │
        ▼
执行 C++ HostFunction
        │
        ▼
C++ 通过 JNI 调用 Java
        │
        ▼
Java CameraModule.takePhoto()
        │
        ▼
Android Camera API
```

### 代码级示例
```cpp
// C++ 侧：注册 HostFunction
auto takePhoto = jsi::Function::createFromHostFunction(
    runtime,
    jsi::PropNameID::forUtf8(runtime, "takePhoto"),
    0,
    [](jsi::Runtime& runtime, 
       const jsi::Value& thisVal,
       const jsi::Value* args, 
       size_t count) -> jsi::Value {
        
        // 1. 获取 JNIEnv
        JNIEnv* env = AttachCurrentThread();
        
        // 2. 查找 Java 类
        jclass clazz = env->FindClass("com/example/CameraModule");
        
        // 3. 查找 Java 方法
        jmethodID method = env->GetMethodID(clazz, "takePhoto", "()Ljava/lang/String;");
        
        // 4. 调用 Java 方法
        jstring result = (jstring)env->CallObjectMethod(javaObj, method);
        
        // 5. 转换结果返回给 JS
        const char* utf = env->GetStringUTFChars(result, nullptr);
        return jsi::String::createFromUtf8(runtime, utf);
    }
);
```

### 和 Bridge 对比
|  | Bridge | JSI |
| --- | --- | --- |
| JS → C++ | 通过 MessageQueue 发消息 | 直接执行 HostFunction |
| 参数传递 | JSON 序列化 | jsi::Value 直接传 |
| C++ → Java | 仍然 JNI | 仍然 JNI |
| 有无序列化 | 有 | 无 |


## 第四节：Runtime 到底保存什么？（源码级）
### 面试追问
> "你说 JSI 直接操作 Runtime，那 Runtime 里到底有什么？"
>

### 答案
Runtime 是 JS 引擎的执行环境容器，里面包含：

```plain
jsi::Runtime
    │
    ├── Global Object（globalThis）
    │   ├── console
    │   ├── setTimeout
    │   ├── setInterval
    │   ├── 所有 JS 全局函数
    │   └── 所有 Native 暴露的对象（HostObject）
    │
    ├── 堆内存
    │   ├── jsi::Object
    │   ├── jsi::String
    │   ├── jsi::Array
    │   ├── jsi::Function
    │   └── jsi::Symbol
    │
    ├── 执行栈（Call Stack）
    │
    └── 垃圾回收器（GC）
```

### JS 值到 jsi 类型的映射
| JS 代码 | Hermes 内部表示 |
| --- | --- |
| `let a = 100` | `jsi::Value(100)` |
| `let s = "hello"` | `jsi::String` |
| `let obj = {}` | `jsi::Object` |
| `let arr = []` | `jsi::Array` |
| `function fn() {}` | `jsi::Function` |


### JSI 如何"直接访问"
```cpp
// Native 拿到 Runtime 引用后
jsi::Runtime& rt = ...;

// 直接读取全局变量
jsi::Value val = rt.global().getProperty(rt, "myVariable");

// 直接调用 JS 函数
jsi::Function fn = rt.global().getPropertyAsFunction(rt, "myFunction");
jsi::Value result = fn.call(rt, arg1, arg2);
```

**不需要序列化，因为操作的是同一个 Runtime 里的对象。**

## 第五节：JavaVM 和 JNIEnv
### 面试高频题
> "JavaVM 和 JNIEnv 有什么区别？"
>

### JavaVM
```cpp
JavaVM* vm;
```

+ 代表整个 Java 虚拟机
+ **进程唯一**
+ 可以跨线程使用
+ 用于线程 attach/detach

### JNIEnv
```cpp
JNIEnv* env;
```

+ 代表一个线程的 JNI 执行环境
+ **线程私有**
+ 包含 JNI 函数表（FindClass、GetMethodID、CallObjectMethod 等）
+ 包含 Local Reference Table

### 画图
```latex
┌──────────────────────────────────────────────────┐
│                  进程                             │
│  ┌────────────────────────────────────────────┐  │
│  │           JavaVM（唯一）                   │  │
│  │  负责：JVM 生命周期、线程管理              │  │
│  └────────────────────────────────────────────┘  │
│                      │                           │
│         ┌────────────┼────────────┐              │
│         ▼            ▼            ▼              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ JNIEnv   │ │ JNIEnv   │ │ JNIEnv   │        │
│  │ (线程1)  │ │ (线程2)  │ │ (线程3)  │        │
│  ├──────────┤ ├──────────┤ ├──────────┤        │
│  │LocalRef  │ │LocalRef  │ │LocalRef  │        │
│  │Table     │ │Table     │ │Table     │        │
│  └──────────┘ └──────────┘ └──────────┘        │
└──────────────────────────────────────────────────┘
```

### 关键规则
```cpp
// ❌ 错误：缓存 JNIEnv
static JNIEnv* cachedEnv = nullptr;

// ✅ 正确：缓存 JavaVM，每次使用时 attach
static JavaVM* cachedVm = nullptr;

void callJava() {
    JNIEnv* env;
    cachedVm->AttachCurrentThread(&env, nullptr);
    // 使用 env
    // 不需要 detach（Android 会自动处理）
}
```

## 第六节：为什么不能缓存 JNIEnv？（面试必问）
### 错误答案
> "缓存 JNIEnv 会让程序变慢。"
>

### 正确答案
**JNIEnv 是线程私有的。**

```plain
JNIEnv 内部包含：
    ├── JNI 函数表（指向具体实现）
    └── Local Reference Table（局部引用表）
```

每个线程有自己的 Local Reference Table。

如果线程 A 的 JNIEnv 被线程 B 使用：

```latex
线程 A 的 JNIEnv
    │
    ├── LocalRef Table（线程 A）
    │
线程 B 拿着 A 的 JNIEnv 创建 LocalRef
    │
    ▼
LocalRef 被记录到 A 的 Table 里
    │
    ▼
线程 A 结束 → 释放 Table → 线程 B 的引用失效 → Crash
```

### 正确做法
```cpp
// ✅ 缓存 JavaVM
static JavaVM* g_javaVM = nullptr;

// 在任何线程中使用
JNIEnv* env = nullptr;
if (g_javaVM->GetEnv((void**)&env, JNI_VERSION_1_6) != JNI_OK) {
    g_javaVM->AttachCurrentThread(&env, nullptr);
}
// 使用 env...
// Android 上不需要显式 Detach（会自动处理）
```

## 第七节：引用管理（高频 Crash 根源）
### 三种引用类型
| 类型 | 生命周期 | 使用场景 |
| --- | --- | --- |
| **LocalRef** | 当前线程、当前 JNI 调用期间 | 临时使用，用完即弃 |
| **GlobalRef** | 手动释放前一直存在 | 缓存 Java 对象、跨线程共享 |
| **WeakGlobalRef** | 手动释放前一直存在，允许 GC | 缓存但允许 Java 回收 |


### ❌ 常见错误 1：忘记释放 LocalRef
```cpp
for (int i = 0; i < 10000; i++) {
    jstring str = env->NewStringUTF("hello");
    // 使用 str...
    // ❌ 忘记删除 LocalRef
}
// 结果：LocalRef Table 溢出 → Crash
```

### ✅ 修复
```cpp
for (int i = 0; i < 10000; i++) {
    jstring str = env->NewStringUTF("hello");
    // 使用 str...
    env->DeleteLocalRef(str);
}
```

### ❌ 常见错误 2：生命周期管理错误
```cpp
// ❌ 错误：直接缓存 LocalRef
static jstring g_cachedString = nullptr;

void init() {
    jstring str = env->NewStringUTF("hello");
    g_cachedString = str;  // LocalRef，线程结束就失效
}

void use() {
    // g_cachedString 可能已被回收 → Crash
}
```

### ✅ 修复：使用 GlobalRef
```cpp
// ✅ 正确：使用 GlobalRef
static jstring g_cachedString = nullptr;

void init() {
    jstring str = env->NewStringUTF("hello");
    g_cachedString = (jstring)env->NewGlobalRef(str);
    env->DeleteLocalRef(str);
}

void use() {
    // 安全使用 g_cachedString
}
```



## 第八节：两个 GC 怎么配合？（高阶题）
### 面试追问
> "Hermes 有 GC，Java 也有 GC，HostObject 怎么保证两边都能正确回收？"
>

### 问题描述
```latex
┌─────────────────────────────────────────────┐
│              Hermes（JS GC）                 │
│  ┌─────────────────────────────────────┐    │
│  │ JS 持有 HostObject 引用             │    │
│  └─────────────────────────────────────┘    │
│                    │                         │
│                    ▼                         │
│  ┌─────────────────────────────────────┐    │
│  │ C++ HostObject 持有 Java GlobalRef  │    │
│  └─────────────────────────────────────┘    │
│                    │                         │
└────────────────────┼─────────────────────────┘
                     ▼
┌─────────────────────────────────────────────┐
│              ART（Java GC）                  │
│  ┌─────────────────────────────────────┐    │
│  │ Java Object（被 GlobalRef 持有）    │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

### 风险 1：JS GC 先回收
```plain
JS 释放 HostObject
    ↓
C++ 析构函数执行
    ↓
必须释放 Java GlobalRef
    ↓
否则 Java 对象无法被 GC → 内存泄漏
```

### 风险 2：Java GC 先回收
```plain
Java GC 回收了对象
    ↓
C++ 还持有 GlobalRef？→ 已经是野指针
    ↓
C++ 调用这个对象的方法 → Crash
```

### 解决方案
```cpp
// 使用 WeakGlobalRef + 每次使用时检查
class HostObjectWrapper {
    std::shared_ptr<JavaObject> javaObj;  // 引用计数
    
    ~HostObjectWrapper() {
        // 释放 GlobalRef
        env->DeleteGlobalRef(javaObjRef);
    }
};
```

### 面试回答
> "JS 和 Java 的 GC 是独立的，所以 HostObject 必须在析构时释放 Java GlobalRef，否则会导致 Java 内存泄漏。同时如果使用 WeakGlobalRef，每次使用前要检查 Java 对象是否还存活，避免野指针。Facebook 在 JSI 源码里用了大量 RAII 和智能指针来管理这些生命周期。"
>

## 第九节：完整调用链（最终版）
```plain
JS 侧：Camera.takePhoto()
                │
                ▼
Hermes Runtime 识别：这是 HostFunction
                │
                ▼
执行 C++ HostFunction 回调
                │
                ▼
获取 JNIEnv（从 JavaVM Attach）
                │
                ▼
FindClass（查找 Java 类，有缓存）
                │
                ▼
GetMethodID（查找方法，有缓存）
                │
                ▼
CallObjectMethod（JNI 调用）
                │
                ▼
Java CameraModule.takePhoto()
                │
                ▼
Android Camera API
                │
                ▼
返回结果给 C++
                │
                ▼
jsi::String::createFromUtf8（转成 JS String）
                │
                ▼
JS 拿到结果
```



## 第十节：面试标准答案
### 问题：JSI 去掉了 Bridge，那 JNI 呢？
> JSI 去掉的是 Bridge 的消息通信模型，而不是 JNI。
>
> JSI 提供的是 JavaScript Runtime 的 C++ 接口，JS 可以通过 HostFunction 和 HostObject 直接进入 C++ 层，不需要 JSON 序列化和 MessageQueue 批量通信。
>
> 但 Android 的系统能力（Camera、Location、Bluetooth 等）仍然在 Java Framework 中，所以 C++ 最终还是要通过 JNI 调用 Java。
>
> 因此 Bridge 时代的链路是：
>
> JSI 时代变成了：
>
> 性能提升主要来自：
>
> 1. 去掉 JSON 序列化/反序列化
> 2. 去掉 MessageQueue 批量通信
> 3. 减少跨 Runtime 切换次数
> 4. 支持同步调用
>
> JNI 本身的调用成本依然存在，但次数大幅减少，而且每次调用的数据不需要序列化，直接通过 jsi::Value 传递。
>

```plain
JS → JSON → JNI → Java
```

```plain
JS → Runtime → C++ → JNI → Java
```

### 关键加分句
> "JNI 并没有消失，它从'每次通信都要用'变成了'只在真正需要访问 Java Framework 时用'。这也是为什么 RN 新架构把越来越多的逻辑（Fabric ShadowTree、Yoga Layout）下沉到 C++ 层——减少 JNI 调用次数，比优化单次 JNI 调用更有效。"
>

## **第五章：Fabric（完整版）**
## **第一节：为什么 Facebook 要推翻 UIManager？**
### **先看老架构的渲染流程**
```plain
React Commit
    │
    ▼
createView(123, "View")   ← 命令1
    │
    ▼
Bridge（JSON 序列化）
    │
    ▼
UIManager（Java）
    │
    ▼
new ViewGroup(context)    ← 真正创建 View
```

### **UIManager 的本质**
**UIManager 像是一个****遥控器****：**

```plain
JS：按下"创建 View"按钮
    ↓
Bridge：传递指令
    ↓
UIManager：执行指令
    ↓
Android：创建 View
```

**它是命令式的。**

### **命令式的问题**
```latex
JS 发指令：创建 View A
JS 发指令：创建 View B
JS 发指令：删除 View A
JS 发指令：修改 View B 的颜色
JS 发指令：创建 View C
...
```

**UIManager 不知道整体布局。**

**它只知道****一个个零散的命令****。**

**就像：**

> **老板每 5 分钟给你一个任务，你不知道最终要交付什么。**
>

### **一句话总结**
> **UIManager 最大的问题不是 Java，也不是 Bridge，而是它根本不知道"UI 最终应该长什么样"。**
>

## **第二节：UIManager 的另一个致命问题**
### **两棵树的不一致**
**老架构里，有两棵 Shadow Tree：**

```plain
┌──────────────────────┐     ┌──────────────────────┐
│   JS 侧 Shadow Tree  │     │  Native 侧 Shadow Tree│
│                      │     │                      │
│  React 维护          │     │  UIManager 维护      │
│  是"声明式"的        │     │  是"命令式"的        │
└──────────────────────┘     └──────────────────────┘
          │                            │
          └────────── Bridge ──────────┘
                    （同步两棵树）
```

**两棵树要保持一致，需要不断通过 Bridge 通信。**

### **问题**
```plain
JS 侧 Shadow Tree 更新
    │
    ▼
Bridge 发指令给 Native
    │
    ▼
Native 侧 Shadow Tree 更新
```

**Bridge 的序列化 + 异步通信，导致两棵树之间永远有****延迟****和****不一致的风险****。**

### **一句话总结**
> **UIManager 时代有两棵树，靠 Bridge 保持同步。Fabric 时代只有一棵树，在 C++ 里，JS 和 Native 共享同一棵树的引用。**
>

## **第三节：Fabric 的核心思想**
### **从"命令式"到"声明式"**
| **旧架构（UIManager）** | **新架构（Fabric）** |
| --- | --- |
| **告诉 Native ****"怎么改"** | **告诉 Native ****"最终长什么样"** |
| `**createView**`**、**`**updateView**` | **整棵 ShadowTree** |
| **像遥控器** | **像快递员送完整蓝图** |
| **命令式** | **声明式（和 React 一致）** |


### **画图对比**
**旧架构（命令式）：**

```plain
JS：                Native：
                   
"创建 View" ─────→ 创建 View
"创建 Text" ─────→ 创建 Text
"修改颜色" ─────→ 修改颜色
"删除 View" ─────→ 删除 View
"创建 Image" ───→ 创建 Image
```

**新架构（声明式）：**

```plain
JS：                          Native：
                                
"UI 长这样：View 里面有         （等待）
 Text 和 Image"
         │
         ▼
      计算 Diff
         │
         ▼
"只需要做 1 个变更" ─────→ 执行 1 个操作
```

## **第四节：ShadowNode 到底是什么？**
### **不是 Android View**
**很多人以为 ShadowNode 就是 Android View 的包装。**

**不是的。**

```plain
ShadowNode ≠ Android View
```

### **ShadowNode 是 C++ 数据对象**
```cpp
class ShadowNode {
    // 不包含任何 Android View 引用
    Props props;          // 属性（width、height、color...）
    LayoutMetrics layout; // 布局信息
    ShadowNode::List children; // 子节点列表
    State state;          // 状态
};
```

### **不同组件的 ShadowNode**
| **JSX** | **ShadowNode 类型** |
| --- | --- |
| `**<View>**` | `**ViewShadowNode**` |
| `**<Text>**` | `**ParagraphShadowNode**`**（包含文本布局）** |
| `**<Image>**` | `**ImageShadowNode**` |
| `**<ScrollView>**` | `**ScrollViewShadowNode**` |


### **ShadowNode 的特点**
+ **轻量（只有数据，没有 View 对象）**
+ **可以快速创建和销毁**
+ **在 C++ 层，JS 和 Native 共享**

### **画图**
```latex
┌─────────────────────────────────────────────────────────────┐
│                    Fabric C++ 层                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                 ShadowTree                           │  │
│  │                    │                                 │  │
│  │              ┌─────┴─────┐                          │  │
│  │              ▼           ▼                          │  │
│  │      ViewShadowNode  ViewShadowNode                  │  │
│  │         │               │                           │  │
│  │    ┌────┴────┐     ┌────┴────┐                     │  │
│  │    ▼         ▼     ▼         ▼                     │  │
│  │  Text     Image  Text     Image                    │  │
│  │                                                    │  │
│  │  都是 C++ 对象，没有 Android View！                 │  │
│  └───────────────────────────────────────────────────────┘  │
│                          │                                 │
│                    Mount（JNI）                            │
│                          ▼                                 │
│              ┌───────────────────────┐                    │
│              │    Android View       │                    │
│              │   (真正的 TextView)   │                    │
│              └───────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
```



## **第五节：为什么要双缓冲？（+ Concurrent）**
### **问题：如果直接修改当前树**
```plain
当前屏幕显示：Tree A
    │
JS 触发更新
    │
直接修改 Tree A（加节点、删节点、改属性）
    │
用户看到：Tree A 在变化过程中出现"闪烁"或"错位"
```

**因为修改不是原子操作。**

### **解决方案：双缓冲**
```plain
当前屏幕显示：Current Tree（旧）
                    │
JS 触发更新
                    │
克隆一份：WorkInProgress Tree（新）   ← 在"后台"计算
                    │
所有修改都发生在 WorkInProgress 上
                    │
计算完成 ✓
                    │
一次 Swap：Current ← WorkInProgress
                    │
用户看到：完整的新 UI（没有中间状态）
```

### **和 React 的对比**
|  | **React Fiber** | **RN Fabric** |
| --- | --- | --- |
| **双缓冲** | **current **↔** workInProgress** | **current **↔** workInProgress** |
| **用途** | **更新 DOM** | **更新 ShadowTree** |
| **为什么** | **支持 Concurrent Rendering** | **支持 Concurrent Rendering** |


### **为什么 Fabric 支持 Concurrent？**
**因为计算都在 C++ 的 ShadowTree 上，Android 屏幕没有被修改。**

```plain
时间线：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
帧1:  开始计算 ShadowTree
帧2:  计算中（用户点击，Scheduler 暂停）
帧3:  继续计算（用户无交互）
帧4:  计算完成
帧5:  一次 Mount 到屏幕  ← 只有这一刻修改 Android View
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**旧架构做不到，因为 Bridge 的指令一旦发出，UIManager 就开始创建 View 了。**

## **第六节：Mount 到底是什么？**
### **React Commit vs Fabric Mount**
**很多人分不清。**

```latex
React Commit（React Core 的事）
    │
    ▼
产出变更指令（Flags：Insert、Update、Delete）
    │
    ▼
──────────────── 分界线 ────────────────
    │
    ▼
Fabric Mount（RN 的事）
    │
    ▼
真正创建/更新/删除 Android View
```

### **Mount 的过程**
```plain
ShadowTree 计算完成
    │
    ▼
Diff：比较 Current 和 WorkInProgress
    │
    ▼
得到变更清单：
    ├── Insert: 节点A
    ├── Update: 节点B 颜色变红
    └── Delete: 节点C
    │
    ▼
批量 Mount（一次 JNI 调用，带所有变更）
    │
    ▼
Android View 更新完成
```

### **为什么 Mount 要"批量"？**
**如果是逐个操作：**

```plain
JNI #1: 创建 View A
JNI #2: 更新 View B 颜色
JNI #3: 删除 View C
```

**3 次 JNI 调用。**

**批量 Mount：**

```plain
JNI #1: [创建A, 更新B, 删除C]
```

**1 次 JNI 调用。**

### **一句话总结**
> **React Commit 产出"变更指令"，Fabric Mount 执行"变更指令"。React 负责算，Fabric 负责做。**
>

## **第七节：为什么 Fabric 全部是 C++？**
### **旧架构**
```latex
React Renderer
    │
    ├── Android：UIManager（Java）
    └── iOS：UIManager（Objective-C）

两套实现 → 两倍的 Bug → 两倍的维护成本
```

### **新架构**
```latex
Fabric（C++）
    │
    ├── Android：JNI 适配层（极小）
    └── iOS：ObjC++ 适配层（极小）

一套实现 → 共享 90% 代码
```

### **优势**
| **维度** | **旧架构** | **新架构（Fabric）** |
| --- | --- | --- |
| **核心代码** | **Java + ObjC 两套** | **C++ 一套** |
| **维护成本** | **高** | **低** |
| **Bug 修复** | **两边分别修** | **修一次全平台生效** |
| **性能优化** | **两边分别优化** | **优化一次全平台生效** |


### **一句话总结**
> **C++ 让 RN 第一次真正实现了"一次实现，两端运行"（核心层）。**
>

## **第八节：真实大厂场景（3000 Marker 掉帧分析）**
### **面试官可能会问**
> **"地图页面有 3000 个 Marker，每秒刷新 20 次，为什么老架构会掉帧？新架构怎么解决？"**
>

### **老架构的问题分析**
```plain
3000 个 Marker 刷新
    │
    ▼
React Render（JS 线程）  ← ① 计算成本
    │
    ▼
3000 个 Bridge 消息       ← ② 序列化成本
    │
    ▼
JNI 调用                  ← ③ 跨 Runtime 成本
    │
    ▼
UIManager 逐个处理        ← ④ 逐条执行成本
    │
    ▼
3000 个 View 更新         ← ⑤ Android 渲染成本
```

**每一层都有成本，叠加起来 = 严重掉帧。**

### **Fabric 的解决方案**
```plain
3000 个 Marker 刷新
    │
    ▼
React Render（JS 线程）  ← 计算成本依然存在
    │
    ▼
ShadowTree Diff（C++）   ← 只计算真正变化的 Marker
    │
    ▼
如果只有 20 个变化
    │
    ▼
一次 JNI 调用，批量 Mount 20 个变更
    │
    ▼
20 个 View 更新（不是 3000 个）
```

**关键优化：不是 3000 个都改，而是只改真正变化的部分。**

### **为什么能只改 20 个？**
**因为 Fabric 有完整的 ShadowTree：**

```plain
上一帧的 ShadowTree     →    当前帧的 ShadowTree
（3000 个 Marker）            （3000 个 Marker）
                                  │
                                  ▼
                              Diff 对比
                                  │
                                  ▼
                         只有 20 个变了
```

**UIManager 做不到，因为它没有完整的树，只有零散的命令。**

Fabric 并没有新增 React 层的 Diff，React Fiber 的 Reconciliation 仍然发生在 JS 层。Fabric 新增的是 **Mounting 阶段的 Mutation Calculation**。React Commit 后会生成一棵新的 C++ ShadowTree，在 `ShadowTree::commit()` 中调用 `calculateShadowViewMutations()`，比较新旧 ShadowTree，生成最小的 `ShadowViewMutationList`，最终转换成 `MountItem` 在 UI 线程执行。这样 Native 不再依赖 JS 通过 Bridge 下发 `createView`、`updateView` 等命令，而是根据自己维护的 ShadowTree 自主生成最小的 UI 更新操作。这也是 Fabric 能支持 JSI、同步调用和 Concurrent Rendering 的基础。

它的核心价值不是优化 React Diff，而是让 Native 基于完整的 C++ ShadowTree 自主计算最小的 UI 更新集合（Mutation），从命令驱动架构转变为状态驱动架构，这是 Fabric 新架构的根本变化。

## **第九节：Fabric 性能提升总结**
| **优化点** | **旧架构（UIManager）** | **新架构（Fabric）** |
| --- | --- | --- |
| **通信方式** | **Bridge + JSON** | **JSI + C++ 直调** |
| **树的管理** | **JS + Native 两棵树** | **C++ 一棵树共享** |
| **更新方式** | **命令式（逐条指令）** | **声明式（Diff 后批量）** |
| **是否双缓冲** | **否** | **是** |
| **支持 Concurrent** | **否** | **是** |
| **平台代码共享** | **低（Java + ObjC）** | **高（C++ 共享 90%）** |
| **大列表场景** | **全部更新** | **只更新变化部分** |


## **第十节：面试标准答案**
### **问题：为什么 Fabric 比 UIManager 快？**
> **Fabric 不是简单地去掉了 Bridge，而是****重写了整个 React Native 的 Renderer 架构****。**
>
> **旧架构的 UIManager 采用****命令式****更新，React Commit 后通过 Bridge 把 **`**createView**`**、**`**updateView**`**、**`**deleteView**`** 等命令逐个发送给 UIManager，UIManager 再逐条执行。这个过程需要 JSON 序列化、消息队列、多次 JNI 调用，而且 UIManager 不知道完整的 UI 树，只能按指令执行。**
>
> **Fabric 则采用****声明式****渲染，在 C++ 层维护一棵完整的 ShadowTree。JS 触发更新后，Fabric 克隆一棵新树进行 Diff，只计算真正变化的部分，最后通过****一次性批量 Mount**** 更新 Android View。**
>
> **关键提升有五点：**
>
> 1. **去掉了 Bridge****：JSI 直接调用，无序列化**
> 2. **只有一棵树****：在 C++ 共享，JS 和 Native 不需要同步两棵树**
> 3. **双缓冲****：后台计算，前台原子切换**
> 4. **支持 Concurrent****：计算可以中断，不阻塞主线程**
> 5. **批量 Mount****：一次 JNI 调用完成所有变更，不是逐个操作**
>
> **所以 Fabric 更快，不是某一个优化，而是整个渲染管线从命令式变成声明式的架构升级。**
>

### **关键加分句**
> **"而且 Fabric 把核心逻辑从 Java/ObjC 移到了 C++，让 Android 和 iOS 共享了 90% 的渲染代码，这也是为什么 Facebook 愿意花五六年重写——它不仅在解决性能问题，也在解决生态维护问题。"**
>

## 第六章：Concurrent Rendering 为什么 Fabric 才能支持（完整版）
## 第一节：Concurrent 到底是什么？
### ❌ 常见错误理解
> "并发渲染 = 多线程一起渲染"
>

### ✅ 正确理解
Concurrent Rendering 的核心是：

> **Render 阶段可以中断和恢复。**
>

不是多个线程，而是**同一个线程上的任务交错执行**。

```plain
旧模式（同步）：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┌─────────────────── Render 完成 ───────────────────┐
│                    │                               │
无法中断             │                               │
                    ▼                               │
              用户交互排队                            │
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

新模式（Concurrent）：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┌─── Render ───┐    ┌─── Render ───┐    ┌─── Render ───┐
│  计算 100 个  │    │  用户点击响应 │    │  继续计算     │
│  Fiber        │    │              │    │  剩余 200 个  │
└───────────────┘    └──────────────┘    └───────────────┘
     暂停              高优任务插队          恢复
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 一句话总结
> **Concurrent = 可中断 + 可恢复 + 优先级调度，不是多线程。**
>

## 第二节：为什么叫 Concurrent 不叫 Parallel？
面试官可能会追问：

> "Concurrent 和 Parallel 有什么区别？"
>

|  | Concurrent（并发） | Parallel（并行） |
| --- | --- | --- |
| 执行方式 | 同一线程交错执行 | 多线程同时执行 |
| 核心 | 任务切换 | 多核并行 |
| RN 里 | Render 可中断 | JS 仍然是单线程 |
| 例子 | 先算 A 一半，再算 B，再回来算 A | 线程1算A，线程2算B |


### 标准回答
> React Native 的 JS 线程始终是单线程，不存在 Parallel。Concurrent 指的是 **多个更新任务在同一线程上交错执行**，通过 Scheduler 控制时间切片和优先级。
>

---

## 第三节：为什么老架构不能暂停？
### 老架构的 Commit 是"破坏性"的
```plain
React Commit
    │
    ▼
Bridge：createView(123)
    │
    ▼
UIManager：new TextView(context)   ← Android View 已经创建了！
    │
    ▼
Bridge：updateView(123, "color", "red")
    │
    ▼
UIManager：textView.setColor(red)   ← 已经开始修改了！
```

**一旦开始创建 View，就无法回头。**

### 举个例子
```plain
页面有 1000 个 View
    │
    ▼
UIManager 创建到第 300 个
    │
    ▼
用户突然点击按钮
    │
    ▼
能暂停吗？不能！因为：
   - 第 300 个 View 已经显示了
   - 屏幕现在是"半棵树"状态
   - 如果停在这里，UI 是坏掉的
```

### 为什么不能恢复？
```plain
第 300 个 View 已经创建
    │
    ▼
屏幕显示：前 300 个 View 可见，后 700 个还没创建
    │
    ▼
如果恢复：从第 301 个继续创建
    │
    ▼
最终结果：屏幕上出现 1000 个 View
    │
    ▼
看起来没问题？
    │
    ▼
但问题是：用户在第 300 个 View 创建时点击了按钮
    │
    ▼
点击事件已经触发了 React 状态更新
    │
    ▼
这个更新是"基于第 300 个 View 时的状态"算出来的
    │
    ▼
但最终渲染结果包含了"后 700 个 View 创建完成"之后的变更
    │
    ▼
状态和 UI 不一致！
```

**这就是为什么 Commit 必须原子——要么全做，要么全不做。**

### 一句话总结
> **老架构的 Commit 一旦开始就修改了原生 View，无法回滚或暂停，所以不支持 Concurrent。**
>

## 第四节：Fabric 为什么可以暂停？
### Fabric 的 Commit 是"非破坏性"的
```plain
React 触发更新
    │
    ▼
Fabric：在 WorkInProgress Tree 上计算
    │
    ▼
算 300 个节点 → 暂停（屏幕上什么都没变）
    │
    ▼
继续计算 → 完成
    │
    ▼
一次 Mount → Android View 创建
```

**关键区别：计算过程中，屏幕上的东西没有任何变化。**

### 为什么安全？
```plain
当前屏幕显示：Current Tree（完整）
    │
后台计算：WorkInProgress Tree（在 C++ 中）
    │
暂停：WorkInProgress Tree 是"半成品"
    │
但 Current Tree 没动，屏幕显示依然完整
    │
恢复：继续修改 WorkInProgress Tree
    │
完成：Swap Current ← WorkInProgress
    │
一次 Mount 到屏幕
```

### 画图
```latex
时间线：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
屏幕显示：         Current Tree（完整 UI）
                   │
C++ 层：   开始计算 WorkInProgress Tree
                   │
          计算到 300 个节点 ← 暂停
                   │
屏幕显示：         Current Tree（依然完整）
                   │
C++ 层：   继续计算剩余节点
                   │
          计算完成 ✓
                   │
屏幕显示：         Current Tree（依然完整）
                   │
          ════ 一次 Swap ════
                   │
屏幕显示：         新 UI（原子切换）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 一句话总结
> **Fabric 的所有计算都发生在 WorkInProgress Tree 上，Current Tree 始终完整，所以暂停是安全的。**
>

## 第五节：双缓冲为什么是 Concurrent 的前提？
### 什么是双缓冲？
```plain
┌─────────────────────────────────────────────────────────┐
│                    屏幕显示                             │
│                                                       │
│    ┌─────────────────────────────────────┐            │
│    │      Current Tree（当前显示）       │            │
│    │   View A、View B、View C           │            │
│    └─────────────────────────────────────┘            │
│                      ▲                                │
│                      │                                │
│           ┌─────────┴─────────┐                      │
│           │                   │                      │
│   ┌───────▼──────────┐ ┌─────▼───────────────┐      │
│   │  Current Tree    │ │ WorkInProgress Tree  │      │
│   │  （完整，不变）   │ │  （后台计算，可暂停）│      │
│   └──────────────────┘ └─────────────────────┘      │
│                                                       │
│           Completed → Swap                            │
└─────────────────────────────────────────────────────────┘
```

### 如果没有双缓冲
```plain
只有一个 Tree：
    │
    ▼
开始修改
    │
    ▼
修改到一半 → 暂停
    │
    ▼
Tree 是不完整的
    │
    ▼
屏幕显示半棵树 → UI 坏掉
```

### 结论
> **Concurrent 必须依赖双缓冲，因为只有双缓冲才能保证"修改过程中，屏幕显示一直是完整的"。**
>

## 第六节：Commit 为什么不能暂停？
### 面试必问
> "Render 可以中断，Commit 为什么不行？"
>

### 标准回答
**因为 Commit 开始修改真实 UI。**

```plain
Commit 阶段：
    │
    ▼
创建 View A（已经显示在屏幕上）
    │
    ▼
创建 View B（已经显示在屏幕上）
    │
    ▼
❌ 不能停在这里！因为：
    │
    ├── View A 和 B 已经显示
    ├── View C 还没创建
    ├── 屏幕上是"半棵树"
    └── 无法回滚
```

### 类比
```plain
Render 阶段 = 在图纸上画设计稿
    │
    ├── 可以画一半，休息一下
    ├── 可以擦掉重画
    └── 不会影响真正的建筑
    │
Commit 阶段 = 真正开始盖房子
    │
    ├── 不能盖一半停下来
    ├── 不能盖一半拆掉重来
    └── 必须一次盖完
```

### 一句话总结
> **Render 可中断是因为它在"算"，Commit 不能中断是因为它在"做"。算可以暂停，做不能。**
>

## 第七节：Scheduler 为什么每 5ms 停一次？
### 面试追问
> "Scheduler 为什么选择 5ms 而不是 1ms 或 10ms？"
>

### 标准回答
**因为屏幕刷新率是 60fps，一帧约 16.67ms。**

```plain
一帧（16.67ms）
    │
    ├── React 渲染：5ms
    ├── 浏览器/RN 处理：5ms
    ├── UI 绘制：5ms
    └── 剩余：1.67ms（缓冲）
```

### 为什么是 5ms？
```plain
如果 React 占用太多时间：
    │
    ▼
一帧 16ms 中，React 用了 12ms
    │
    ▼
UI 只有 4ms → 绘制不完
    │
    ▼
掉帧
```

```plain
如果 React 占用太少时间：
    │
    ▼
一帧 16ms 中，React 用了 1ms
    │
    ▼
渲染任务被无限拉长
    │
    ▼
用户感觉卡顿（响应慢）
```

```plain
5ms = 平衡点
    │
    ├── 足够 React 推进一部分任务
    ├── 给 UI 留出足够时间
    └── 用户感觉流畅
```

### 代码层面
```javascript
// Scheduler 的核心逻辑（简化）
function workLoop() {
    while (nextUnitOfWork !== null) {
        // 每次执行 5ms
        const startTime = performance.now();
        while (nextUnitOfWork !== null && 
               performance.now() - startTime < 5) {
            nextUnitOfWork = performUnitOfWork(nextUnitOfWork);
        }
        // 5ms 到了 → 让出主线程
        if (nextUnitOfWork !== null) {
            scheduleCallback(workLoop);  // 下次继续
            return;
        }
    }
}
```

### 一句话总结
> **5ms ≈ 一帧 16ms 的三分之一，保证 React 有足够推进，又不抢占 UI 绘制时间。**
>

## 第八节：为什么 Fabric 必须结合 Lane？
### Lane 解决什么问题？
```plain
场景：用户打字 + 大列表渲染

旧架构：
    ├── 列表渲染开始
    ├── 用户输入
    ├── 输入事件排队等待
    └── 列表渲染完 → 处理输入 → 输入卡顿
```

```plain
新架构（Lane + Fabric）：
    ├── 列表渲染开始（TransitionLane，低优先级）
    ├── 用户输入（SyncLane，高优先级）
    ├── Scheduler 暂停列表渲染
    ├── 立即处理输入
    ├── 输入 Commit 完成
    └── 继续列表渲染
```

### 为什么 Fabric 才能配合 Lane？
```plain
Bridge 时代：
    │
    ▼
createView 命令已经发出
    │
    ▼
UIManager 已经开始创建 View
    │
    ▼
无法"暂停"去处理高优任务
    │
    ▼
Lane 调度了也没用 → 执行不了
```

```plain
Fabric 时代：
    │
    ▼
所有操作都在 ShadowTree 上
    │
    ▼
可以随时暂停
    │
    ▼
Lane 调度 → 立即执行高优任务
    │
    ▼
真正实现优先级调度
```

### 一句话总结
> **Lane 决定"谁先执行"，Fabric 提供"能随时切换执行"的能力。缺一不可。**
>

## 第九节：真实大厂场景（Feed + 输入框）
### 问题
> "首页 Feed 有 500 条数据，同时用户一直在搜索框输入，为什么老架构输入会卡？"
>

### 老架构分析
```plain
用户输入 → setState
    │
    ▼
Feed 正在渲染（500 条数据）
    │
    ▼
JS 线程被 Feed 渲染占用
    │
    ▼
输入事件排队
    │
    ▼
Feed 渲染完成（Bridge 发送 3000 条消息）
    │
    ▼
UIManager 创建 500 个 View
    │
    ▼
输入事件终于被处理
    │
    ▼
用户感觉：打字卡顿
```

### Fabric + Concurrent 分析
```plain
用户输入 → setState（SyncLane，高优先级）
    │
    ▼
Feed 渲染正在执行（TransitionLane，低优先级）
    │
    ▼
Scheduler：检查到高优先级任务
    │
    ▼
暂停 Feed 渲染（WorkInProgress Tree 保存进度）
    │
    ▼
立即执行输入更新
    │
    ▼
输入 Commit 完成（用户看到打字反馈）
    │
    ▼
恢复 Feed 渲染
    │
    ▼
用户感觉：打字流畅
```

### 面试回答
> "老架构的输入卡顿，是因为 Feed 渲染占用了 JS 线程，输入事件只能排队。Concurrent Rendering 通过 Lane 给输入分配更高优先级，Fabric 提供了可中断渲染的能力，让 Scheduler 可以暂停低优先级的 Feed 渲染，先执行高优先级的输入更新。所以用户感知到的不是'变快'，而是'输入响应更快'。"
>

## 第十节：为什么 Android 客户端一定会问这个？
### 因为 Android 工程师天然理解这个模型
Android 开发中，UI 线程也是类似机制：

```plain
Android UI 线程
    │
    ├── Measure（测量）
    ├── Layout（布局）
    ├── Draw（绘制）
    └── 不能中断
```

```plain
Choreographer（编舞者）
    │
    ├── 每 16.67ms 发信号
    ├── 调度 UI 绘制
    └── 和 Scheduler 思想一致
```

```plain
MessageQueue（Android）
    │
    ├── Message 有优先级
    ├── 可以设置延迟
    └── 和 Lane 类似
```

### 如果面试官是 Android 出身，他会这样问
> "你懂 Android 的 Choreographer 和 Looper 吗？RN 的 Scheduler 和它有什么异同？"
>

### 标准回答（加分项）
> Android 的 Choreographer 是基于 Vsync 信号驱动 UI 绘制，每 16.67ms 触发一次。RN 的 Scheduler 也是基于时间切片，每 5ms 检查一次是否应该让出主线程。两者的核心思路都是**在 UI 渲染和业务逻辑之间做时间分片**，保证用户交互不被阻塞。区别在于，Android 是 Native 层面的线程调度，RN 是在 JS 单线程中模拟出来的协作式调度。
>

## 第十一节：面试标准答案
### 问题：为什么 Fabric 才能支持 Concurrent Rendering？
> Concurrent Rendering 的核心不是多线程，而是 **Render 阶段可以中断和恢复**。
>
> 旧架构中，React Commit 后立即通过 Bridge 把 `createView`、`updateView` 等命令发送给 UIManager，原生 View 已经开始创建，因此无法安全中断。就像盖房子盖到一半不能停，因为结构已经建了。
>
> Fabric 则不同，它在 C++ 中维护 ShadowTree，所有 Render 都发生在后台的 **WorkInProgress Tree** 上，**Current Tree** 始终保持不变，屏幕显示始终完整。因此 Scheduler 可以在任意节点暂停计算，再从 `nextUnitOfWork` 恢复执行。
>
> 等整个 ShadowTree 构建完成后，再**一次性 Commit 并 Mount** 到原生 View。
>
> 所以 Fabric 天然支持 React 18 的 Lane 调度和 Concurrent Rendering，而 UIManager 的命令式更新模型则无法做到。同时，Scheduler 的 5ms 时间切片设计、Lane 的优先级调度机制，也只有在 Fabric 的双缓冲架构上才能真正生效。
>

### 关键加分句
> "可以说，Fabric 是把 React Fiber 架构的思想，带到了 Native 渲染层。React Fiber 在 JS 层实现了可中断的 Reconciler，Fabric 在 C++ 层实现了可中断的 ShadowTree。两者配合，才真正实现了端到端的 Concurrent Rendering。"
>

## 第七章：RN 性能优化（完整版）
## 第一节：FlatList 为什么掉帧？（命中率 100%）
### 面试官
> "为什么 FlatList 会卡？"
>

### ❌ 错误回答（只能拿 20 分）
> "数据太多了。"
>

### ✅ 正确回答
第一步先分：

> **到底是谁卡？是 JS Thread 还是 UI Thread？**
>

```plain
RN 有两个线程：
    │
    ├── JS Thread：执行 JS 代码、Diff、计算
    └── UI Thread：测量、布局、绘制原生 View
```

### 场景 1：JS Thread 卡
```jsx
renderItem={({item}) => {
    // 每个 Item 都执行一次
    const parsed = JSON.parse(item.data);     // ① 解析
    const sorted = parsed.sort(...);          // ② 排序
    const formatted = dateFormat(item.time);  // ③ 格式化
    return <Text>{formatted}</Text>;
}}
```

100 个 Item → 100 次 JSON.parse → JS 线程被占满 → 滚动事件来不及处理 → 掉帧。

### 场景 2：UI Thread 卡
```jsx
renderItem={({item}) => (
    <View>
        <Image source={{uri: item.url}} />  // 图片解码
        <View>
            <View>
                <View>   // 层级太深
                    <Text>{item.text}</Text>
                </View>
            </View>
        </View>
    </View>
)}
```

JS 很快，但 Android 测量 + 布局 + 绘制 100 个 View 超过了 16ms → UI 掉帧。



## 第二节：怎么定位？（字节必问）
### 第一步：打开 Performance Monitor
```plain
React Native Debugger / Flipper
    │
    ▼
Performance Monitor
    │
    ├── JS FPS
    └── UI FPS
```

### 判断逻辑
| 现象 | 结论 | 优化方向 |
| --- | --- | --- |
| JS FPS 低 + UI FPS 正常 | JS 线程卡 | 优化 renderItem 计算、减少重渲染 |
| JS FPS 正常 + UI FPS 低 | UI 线程卡 | 优化 View 层级、图片、布局 |
| 两者都低 | 双重问题 | 先解决 JS，再解决 UI |


### 第二步：使用 Android Profiler
```latex
Android Studio → Profiler
    │
    ├── CPU：看哪个方法耗时
    ├── Memory：看是否内存泄漏导致 GC
    └── GPU：看绘制是否超时
```

### 第三步：使用 Flipper
```latex
Flipper → React Native
    │
    ├── 查看组件树
    ├── 查看渲染次数
    └── 查看 Bridge 通信量（老架构）
```

## 第三节：renderItem 为什么会一直重新执行？
### 面试官追问
> "为什么滚动一下 FlatList，所有的 Item 都重新 render 了？"
>

### 根本原因
```jsx
<FlatList
    data={data}
    renderItem={({item}) => <Item data={item} />}  // ← 这是新函数
/>
```

每次父组件 render：

```javascript
// 第一次 render
renderItem = () => <Item />

// 第二次 render
renderItem = () => <Item />  // 地址不同！
```

FlatList 检测到 `renderItem` prop 变了 → 全部重新渲染。

### 解决方案
```jsx
// ✅ 用 useCallback 缓存
const renderItem = useCallback(({item}) => {
    return <Item data={item} />;
}, []);  // 依赖为空，永远不变

<FlatList
    data={data}
    renderItem={renderItem}
/>
```

### 但是！面试官会继续追
> "用了 `useCallback` 为什么还是重新渲染？"
>

```jsx
// ❌ 错误：Item 没有 memo
const Item = ({data}) => {
    return <Text>{data.text}</Text>;
};

// ✅ 正确：Item 用 memo 包裹
const Item = React.memo(({data}) => {
    return <Text>{data.text}</Text>;
});
```

### 完整优化
```jsx
// 1. 缓存 renderItem
const renderItem = useCallback(({item}) => {
    return <MemoizedItem data={item} />;
}, []);

// 2. memo 包裹 Item
const MemoizedItem = React.memo(({data}) => {
    return <Text>{data.text}</Text>;
});

// 3. 使用
<FlatList
    data={data}
    renderItem={renderItem}
/>
```



## 第四节：key 为什么不能用 index？（★★★★★）
### 案例
```jsx
// ❌ 错误
<FlatList
    data={data}
    keyExtractor={(item, index) => index.toString()}  // 用 index
/>
```

### 问题
```latex
初始数据：
    A (index: 0)
    B (index: 1)
    C (index: 2)

在头部插入 X：
    X (index: 0)  ← 新
    A (index: 1)  ← index 变了！
    B (index: 2)  ← index 变了！
    C (index: 3)  ← index 变了！

React 认为所有 Item 的 key 都变了 → 全部重新创建 → 掉帧
```

### 正确做法
```jsx
// ✅ 用业务唯一 ID
<FlatList
    data={data}
    keyExtractor={(item) => item.id.toString()}  // 用 ID
/>
```

```latex
初始数据：
    A (id: 1)
    B (id: 2)
    C (id: 3)

在头部插入 X：
    X (id: 4)  ← 新
    A (id: 1)  ← 没变
    B (id: 2)  ← 没变
    C (id: 3)  ← 没变

React 只创建 X，其他复用 → 流畅
```



## 第五节：getItemLayout 为什么快？
### 没有 getItemLayout
```latex
滚动到第 900 项
    │
    ▼
FlatList：我需要知道第 900 项的位置
    │
    ▼
从第 0 项开始测量：
    0 → 1 → 2 → ... → 899
    │
    ▼
终于找到第 900 项的位置
    │
    ▼
滚动过去
```

O(n) 时间复杂度。

### 有 getItemLayout
```jsx
// 如果所有 Item 高度固定
const getItemLayout = (data, index) => ({
    length: 80,        // Item 高度固定
    offset: 80 * index, // 直接计算
    index,
});

<FlatList
    data={data}
    getItemLayout={getItemLayout}
/>
```

```latex
滚动到第 900 项
    │
    ▼
getItemLayout：offset = 80 × 900 = 72000
    │
    ▼
直接定位到 72000
    │
    ▼
O(1) 时间复杂度
```

### 一句话总结
> `getItemLayout`** 让 FlatList 不需要测量就能知道每个 Item 的位置，从 O(n) 变成 O(1)。**
>

## 第六节：removeClippedSubviews 为什么快？
 `windowSize` 和 `removeClippedSubviews` 都是在减少屏幕外元素带来的开销，但优化层级不同。`windowSize` 控制的是 React/Fiber 和 ShadowNode 的数量，减少 JS Diff、Commit 和布局计算；`removeClippedSubviews` 控制的是 Native View 是否挂载到 View 树中，减少 Android 的 Measure、Layout、Draw 和事件分发成本。前者优化 React 层，后者优化 Native 渲染层，两者通常配合使用。

<font style="color:rgb(15, 17, 21);">开启 </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">removeClippedSubviews</font>`

```plain
windowSize 还是 21
React Fiber：210 个
ShadowNode：210 个
但 Android ViewGroup 只挂载：20~30 个 View
```

### 问题
```latex
100 个 Item
屏幕只能看到 10 个
    │
    ▼
但 Android 可能绘制了全部 100 个
    │
    ▼
浪费 CPU/GPU
```

### removeClippedSubviews
```jsx
<FlatList
    data={data}
    removeClippedSubviews={true}  // 开启
/>
```

```latex
100 个 Item
    │
    ▼
屏幕外 90 个 → detach（不绘制）
屏幕内 10 个 → attach（绘制）
    │
    ▼
只绘制可见的 10 个
```

### 和 Android RecyclerView 对比
```plain
Android RecyclerView
    │
    ├── ViewHolder 复用
    └── 只创建可见 View

RN removeClippedSubviews
    │
    ├── 屏幕外 View 不绘制
    └── 类似 RecyclerView 的回收机制
```

### 坑
+ 动画 View 被 remove 可能闪
+ 不是默认开启



## 第七节：FlashList 为什么快？（★★★★★ 最近高频）
### 面试官
> "FlashList 和 FlatList 有什么区别？为什么 FlashList 更快？"
>

### ❌ 错误回答
> "FlashList 用了 RecyclerView。"
>

### ✅ 正确回答（4 个核心原因）
**① 更准确的 Viewport 预测**

```plain
FlatList：滚动时才知道需要渲染哪些
FlashList：提前计算滚动方向，预渲染
```

**② 更高效的 Cell 复用**

```latex
FlatList：普通复用
FlashList：类似 RecyclerView 的 ViewHolder 池
```

**③ 减少 JS 布局计算**

```latex
FlatList：Layout 计算在 JS 层
FlashList：更多计算在 Native 层
```

**④ 更智能的 Virtualization**

```latex
FlatList：全量虚拟化
FlashList：按需分块虚拟化
```

### 加分句（Android 视角）
> "FlashList 的底层设计思想其实和 Android RecyclerView 非常类似。RecyclerView 通过 ViewHolder 复用和 LayoutManager 的精准布局管理实现了高性能长列表。FlashList 则是把同样的思想应用到了 React Native 的跨平台场景中，通过更积极的 Cell 复用、更准确的 Item 尺寸预测和更少的 JS 布局计算，降低了创建 View 和布局测量的成本。这也是为什么很多 Android 出身的 RN 开发者更容易理解 FlashList 的价值。"
>

### 何时用
| 场景 | 推荐 |
| --- | --- |
| 100 条以内 | FlatList 足够 |
| 100-500 条 | FlatList + 优化 |
| 500+ 条 | FlashList |
| 无限滚动 | FlashList |
| 复杂 Item | FlashList |


## 第八节：真实线上案例（完整分析流程）
### 问题
> "首页 Feed 1000 条数据，滑动掉帧。"
>

### 第一步：定位
```latex
打开 Performance Monitor
    │
    ├── JS FPS：45（偏低）
    └── UI FPS：58（正常）

结论：JS 线程卡
```

### 第二步：分析 JS 卡的原因
检查 renderItem：

```jsx
renderItem={({item}) => {
    // 每个 Item 都执行
    const processed = processData(item);  // ① 数据处理
    const tags = item.tags.map(...);      // ② 循环
    const date = moment(item.time);       // ③ 日期库（重）
    return (
        <FeedItem 
            data={processed}
            tags={tags}
            date={date}
            onPress={handlePress}  // ④ 每次新函数
        />
    );
}}
```

### 第三步：针对性优化
```jsx
// ① 数据提前处理
const processedData = useMemo(() => {
    return data.map(item => ({
        ...item,
        processed: processData(item),
        tags: item.tags.map(...),
        date: moment(item.time)
    }));
}, [data]);

// ② renderItem 只做渲染
const renderItem = useCallback(({item}) => {
    return <FeedItem 
        data={item}
        onPress={handlePress}
    />;
}, []);

// ③ FeedItem 用 memo
const FeedItem = React.memo(({data, onPress}) => {
    // 只渲染，不做计算
});

// ④ 关键用 useCallback
const handlePress = useCallback((id) => {
    navigation.push('Detail', {id});
}, []);
```

### 第四步：验证
```latex
重新打开 Performance Monitor
    │
    ├── JS FPS：58（恢复正常）
    └── UI FPS：60（正常）

结论：优化完成
```



## 第九节：优化优先级（面试回答结构）
面试官追问：

> "如果让你优化一个掉帧的 FlatList，你的优先级是什么？"
>

### 标准回答（按优先级排序）
```plain
① 先定位：
   看 JS FPS 和 UI FPS，确定是哪个线程的问题

② 如果是 JS 卡：
   ├── renderItem 用 useCallback
   ├── Item 用 memo
   ├── 数据处理提前做（useMemo）
   ├── key 用业务 ID
   └── 减少 setState 频率

③ 如果是 UI 卡：
   ├── 减少 View 层级
   ├── 图片用缓存 + 尺寸控制
   ├── getItemLayout
   ├── removeClippedSubviews（小心动画）
   └── 考虑 FlashList

④ 数据量大：
   ├── 分页加载
   ├── 后端分页
   └── FlashList
```



## 第十节：面试标准答案
### 问题：FlatList 为什么会卡？怎么优化？
> 我会先判断掉帧发生在哪个线程，而不是直接优化。React Native 涉及 JS Thread 和 UI Thread 两个线程。
>
> 如果 **JS FPS 下降**，通常是 `renderItem` 中存在大量同步计算、频繁创建对象、函数引用变化导致重复渲染，或者列表状态更新过于频繁。我会用 `useCallback` 缓存 `renderItem`，用 `React.memo` 包装 Item，用 `useMemo` 预处理数据，用业务 ID 作为 `key`。
>
> 如果 **UI FPS 下降**，更多是图片解码、View 层级过深、布局和绘制成本过高导致。我会用 `getItemLayout` 减少测量，用 `removeClippedSubviews` 避免绘制屏幕外 View，减少层级深度，控制图片尺寸。
>
> 如果数据量特别大（500+），我会考虑 **FlashList**，它在 Cell 复用、布局预测和虚拟化策略上比 FlatList 更激进，底层思想和 Android RecyclerView 类似。
>
> 最关键的是：**先定位，再优化。一上来就加 memo 和 useCallback，有时候是没用的。**
>

### 关键加分句
> "而且 JS 卡和 UI 卡有时会互相影响——JS 算慢了，UI 线程就要等 JS 的数据，导致 UI FPS 也跟着掉。所以一定要先看 Performance Monitor，找到真正的根因。"
>

## 第八章：为什么 Reanimated 比 Animated 快？（完整版）
## 第一节：一个真实线上问题
### 场景
首页有一个 Header，随着 Scroll 不断缩放：

```jsx
<Animated.View
    style={{
        transform: [{
            scale: scrollY.interpolate({
                inputRange: [0, 100],
                outputRange: [1, 1.5]
            })
        }]
    }}
/>
```

上线后发现：**滑动时掉帧。**

### ❌ 错误分析
> "JS 线程卡。"
>

只是结果，不是根因。

### ✅ 正确思路
先画流程，找到**为什么 JS 线程会卡**。

## 第二节：Animated（JS Driver）怎么工作？
### 完整流程
```plain
用户滑动 ScrollView
        │
        ▼
Native 触发 Scroll 事件
        │
        ▼
Bridge（序列化）           ← ① 跨 Runtime
        │
        ▼
JS Thread 接收事件         ← ② 到 JS
        │
        ▼
执行 interpolate 计算      ← ③ 计算动画值
        │
        ▼
Bridge（序列化）           ← ④ 再次跨 Runtime
        │
        ▼
Native 更新 View           ← ⑤ 渲染
```

### 问题
**每一帧都要完整走一遍！**

```plain
60 FPS = 每秒 60 次 Bridge 往返
        = 60 次序列化
        = 60 次 JS 执行
        = 60 次 JNI 调用
```

### 如果 JS 线程忙
```plain
JS 线程正在：
    ├── 渲染 FlatList
    ├── 处理网络请求
    └── 执行复杂计算

Scroll 事件到达 → 排队等待
    │
    ▼
等待 100ms → 动画跳过 6 帧
    │
    ▼
掉帧
```

### 一句话总结
> **JS Driver 的问题是：动画的每一帧都依赖 JS 线程，而 JS 线程可能被其他任务阻塞。**
>

## 第三节：useNativeDriver 为什么快一点？
### 原理
**启动时一次性下发动画配置，Native 独立执行。**

```plain
启动动画时：
    JS → Bridge → Native
    发送：{ opacity: 0 → 1, duration: 500ms }

运行时：
    Native 自己计算每一帧
    ↓
    不需要再经过 JS
```

### 流程对比
|  | JS Driver | Native Driver |
| --- | --- | --- |
| 每帧通信 | 是（60次/秒） | 否 |
| JS 阻塞影响 | 会掉帧 | 不影响 |
| Bridge 压力 | 高 | 极低 |


### 限制
```jsx
// ✅ 支持的属性
opacity
transform（scale、rotate、translate）
backgroundColor

// ❌ 不支持的属性
width
height
flex
padding
margin
// 这些涉及 Layout，需要 React 参与
```

### 为什么 Layout 属性不支持？
```plain
Layout 变化 → 触发重新测量
    │
    ▼
需要更新 ShadowTree
    │
    ▼
需要 React 参与
    │
    ▼
Native Driver 无法独立完成
```

### 一句话总结
> **Native Driver 把"简单动画"交给 Native 独立执行，但"复杂动画"和"Layout 动画"仍然需要 JS 参与。**
>

## 第四节：Reanimated 为什么完全不卡？
### 核心思想
> **把动画逻辑从业务 JS Thread 移到独立的 UI Runtime。**
>

```plain
旧方案（Animated）：
    Scroll → Bridge → JS Thread → Bridge → Native
                       ↑
                  会被阻塞

新方案（Reanimated）：
    Scroll → UI Runtime → JSI → Fabric
              ↑
         完全独立，不受 JS 阻塞影响
```

### 关键差异
|  | Animated | Reanimated |
| --- | --- | --- |
| 执行位置 | 业务 JS Thread | 独立的 UI Runtime |
| 通信方式 | Bridge（序列化） | JSI（直接调用） |
| 是否受 JS 阻塞 | 是 | 否 |
| 每帧开销 | 高（序列化+跨线程） | 低（JSI 直调） |


### 一句话总结
> **Reanimated 把动画从业务 JS 线程中"隔离"出来，跑在独立的 UI Runtime 中，所以即使业务 JS 卡顿，动画依然流畅。**
>

## 第五节：Worklet 到底是什么？（面试命中率最高）
### ❌ 错误回答
> "Worklet 就是 JS 函数。"
>

### ✅ 正确回答
Worklet 是一个**可以被 Reanimated 编译器提取并运行在 UI Runtime 中的 JS 函数**。

### 代码示例
```jsx
const animatedStyle = useAnimatedStyle(() => {
    // 这是一个 Worklet
    return {
        opacity: sharedValue.value,
        transform: [{ scale: sharedValue.value }]
    };
});
```

### 编译过程
```plain
第一次运行（JS Thread）：
    │
    ▼
Reanimated 编译器识别 Worklet
    │
    ▼
提取函数体（AST 解析）
    │
    ▼
转换为字节码（Bytecode）
    │
    ▼
发送到 UI Runtime
    │
    ▼
以后都在 UI Runtime 执行
```

### 运行时
```plain
Scroll 事件触发
    │
    ▼
UI Runtime 执行 Worklet（不是业务 JS Thread）
    │
    ▼
更新 SharedValue
    │
    ▼
JSI 直接调用 Fabric
    │
    ▼
Native View 更新
```

### 面试标准回答
> "Worklet 本质是一个标记函数，Reanimated 在编译时把它提取出来，转换成字节码，放到独立的 UI Runtime 中执行。这样动画逻辑就不在业务 JS 线程上跑了，即使业务 JS 被阻塞，动画依然可以 60fps 运行。"
>

## 第六节：UI Runtime 到底是什么？
### 很多人不知道
Reanimated 创建了**第二个 JS Runtime**。

```plain
┌─────────────────────────────────────────────────────────┐
│                    App 进程                             │
│                                                         │
│  ┌─────────────────┐    ┌─────────────────────────┐    │
│  │   业务 JS Thread │    │    UI Runtime           │    │
│  │                  │    │   （Reanimated 创建）    │    │
│  │  ┌────────────┐  │    │                         │    │
│  │  │ React      │  │    │  ┌───────────────────┐  │    │
│  │  │ 业务逻辑   │  │    │  │ Worklet 1         │  │    │
│  │  │ 网络请求   │  │    │  │ Worklet 2         │  │    │
│  │  │ 列表渲染   │  │    │  │ SharedValue       │  │    │
│  │  └────────────┘  │    │  └───────────────────┘  │    │
│  └─────────────────┘    └─────────────────────────┘  │
│          │                          │                 │
│          │    完全独立，互不阻塞     │                 │
│          └──────────────────────────┘                 │
└─────────────────────────────────────────────────────────┘
```

### 为什么需要两个 Runtime？
```latex
业务 JS Thread：只管业务逻辑
    ├── React 渲染
    ├── 网络请求
    ├── 列表滚动
    └── 用户交互

UI Runtime：只管动画
    ├── 手势处理
    ├── 动画计算
    └── 直接更新 UI
```

### 线程隔离的意义
```plain
业务 JS Thread 卡 500ms
    │
    ▼
业务 UI 不更新（列表不动、按钮没反应）
    │
    ▼
但 UI Runtime 还在运行
    │
    ▼
动画还在 60fps
    │
    ▼
用户感觉：部分交互卡，但动画流畅
```

### 一句话总结
> **Reanimated 通过创建独立的 UI Runtime，实现了动画计算和业务逻辑的线程隔离，解决了 Animated 依赖业务 JS Thread 导致掉帧的问题。**
>

## 第七节：SharedValue 为什么不用 setState？
### 如果动画也用 setState
```jsx
// ❌ 错误
const [opacity, setOpacity] = useState(0);

// 每帧都调用
setOpacity(newValue);  // 触发 React 渲染流程
```

每次 `setState` 都触发：

```plain
setState
    │
    ▼
创建 Update
    │
    ▼
Scheduler 调度
    │
    ▼
Fiber Diff
    │
    ▼
Commit
    │
    ▼
更新 View
```

**60fps = 60 次完整的 React 渲染流程 → CPU 爆炸。**

### SharedValue 的工作方式
```jsx
// ✅ 正确
const opacity = useSharedValue(0);

// 动画中直接修改
opacity.value = newValue;
```

```latex
SharedValue 变化
    │
    ▼
UI Runtime 检测到变化
    │
    ▼
触发依赖的 Worklet 重新执行
    │
    ▼
直接更新 UI（不经过 React）
```

### 对比
|  | setState | SharedValue |
| --- | --- | --- |
| 触发流程 | 完整 React 渲染 | 直接更新 |
| 是否经过 Fiber | 是 | 否 |
| 是否 Diff | 是 | 否 |
| 是否经过 Bridge/JSI | Bridge（旧）/ JSI（新） | JSI |
| 60fps 代价 | 极高 | 低 |


### 一句话总结
> **SharedValue 的变化直接驱动 UI Runtime 更新 UI，不经过 React 的 Fiber 和 Diff 流程，所以可以做到 60fps 不卡。**
>

## 第八节：JSI 为什么是 Reanimated 的关键？
### 如果没有 JSI
```plain
UI Runtime
    │
    ▼
想要更新 Native View
    │
    ▼
只能走 Bridge（序列化）
    │
    ▼
又回到老架构的问题：序列化 + JNI 成本
```

### 有了 JSI
```plain
UI Runtime
    │
    ▼
直接通过 JSI 调用 Fabric
    │
    ▼
无序列化、无 Bridge、直接操作 ShadowTree
    │
    ▼
极低延迟
```

### 画图
```latex
┌─────────────────────────────────────────────────────────┐
│                      旧架构                             │
│                                                         │
│  UI Runtime → Bridge → JSON → JNI → UIManager → View  │
│               ↑                                        │
│          序列化开销                                      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                      新架构                             │
│                                                         │
│  UI Runtime → JSI → Fabric → ShadowTree → View         │
│               ↑                                        │
│          直接调用，无序列化                              │
└─────────────────────────────────────────────────────────┘
```

### 一句话总结
> **JSI 是 Reanimated 能绕过 Bridge、实现高性能动画的底层基础。没有 JSI，UI Runtime 再快也无法高效更新 Native View。**
>

## 第九节：真实大厂场景（完整分析）
### 问题
首页 Header 随滚动缩放，Animated 掉帧，Reanimated 不掉。

### 完整分析
**Animated 的流程：**

```plain
每一帧：
    Scroll 事件 → Bridge → JS Thread
                              ↓
                        interpolate 计算
                              ↓
                        Bridge → Native
                              ↓
                        更新 View
    │
    ├── 60fps = 60次 Bridge 往返
    ├── 每次都要序列化
    └── JS 被其他任务阻塞 → 掉帧
```

**Reanimated 的流程：**

```plain
启动时：
    编译 Worklet → 发送到 UI Runtime

运行时（每一帧）：
    Scroll 事件 → UI Runtime
                      ↓
                 Worklet 执行（在 UI Runtime）
                      ↓
                 JSI → Fabric
                      ↓
                 更新 View
    │
    ├── 不经过业务 JS Thread
    ├── 不序列化（JSI 直调）
    └── JS 卡不影响动画
```

### 面试回答模板
> "在 Animated 中，滚动驱动的动画每帧都需要把事件从 Native 发送到 JS，在 JS 中计算动画值后再发送回 Native。每次都要经过 Bridge 序列化和跨线程通信，一旦 JS 线程被列表渲染或网络请求阻塞，动画就会掉帧。而 Reanimated 通过 JSI 创建了独立的 UI Runtime，动画 Worklet 直接运行在 UI Runtime 中，用 SharedValue 持有状态，通过 JSI 直接更新 Fabric，整个过程完全不依赖业务 JS 线程。所以即使业务 JS 阻塞 500ms，动画依然能保持 60fps。"
>

## 第十节：Android 视角（你的最大优势）
### Reanimated 的思想和 Android 很像
**Android 的 RenderThread：**

```plain
Android UI 渲染
    │
    ├── UI Thread：处理交互、布局
    └── RenderThread：独立处理绘制
```

**Android 的属性动画：**

```java
ObjectAnimator.ofFloat(view, "alpha", 0f, 1f)
    .setDuration(500)
    .start();
```

+ 动画在 **RenderThread** 或 Choreographer 驱动下执行
+ 不阻塞 UI Thread
+ 即使 UI Thread 卡，动画也可能流畅

**Reanimated 的设计：**

```plain
Reanimated
    │
    ├── 业务 JS Thread = UI Thread
    ├── UI Runtime = RenderThread
    └── 动画在 UI Runtime 独立执行
```

### 面试加分句
> "Reanimated 的设计思路其实和 Android 的 RenderThread 非常相似——把动画计算从主线程（业务 JS Thread）剥离出来，放到独立的执行环境（UI Runtime）中。这样即使主线程繁忙，动画依然能保持流畅。作为一个 Android 出身的开发者，这种线程隔离的设计我很容易理解。"
>

## 第十一节：面试标准答案
### 问题：为什么 Reanimated 比 Animated 快？
> Animated 默认使用 JS Driver，动画的每一帧都需要把事件从 Native 通过 Bridge 发送到 JS，在 JS 中计算动画值后再通过 Bridge 返回 Native 更新 View，因此严重依赖业务 JS Thread。当 JS 线程被列表渲染、网络请求或复杂计算占用时，动画就会掉帧。虽然 `useNativeDriver` 可以把简单动画下发到 Native 独立执行，但支持属性有限。
>
> Reanimated 则通过 JSI 创建了独立的 UI Runtime，动画 Worklet 被编译后运行在这个 UI Runtime 中，不依赖业务 JS Thread。它通过 SharedValue 持有状态，通过 JSI 直接调用 Fabric 更新 View，完全绕过了 Bridge 和业务 JS 线程。
>
> 两者的本质区别是：**Animated 把动画计算放在业务 JS 线程，Reanimated 把动画计算放在独立的 UI Runtime，实现了线程隔离**。这也是为什么 Reanimated 在复杂手势和高频动画场景下明显优于 Animated。
>
> 从 Android 视角看，Reanimated 的设计和 Android 的 RenderThread 很像——把动画从主线程剥离出来，独立执行。
>

## 第九章：RN 首页白屏（完整版）
### 📍 本章定位图
```plain
┌─────────────────────────────────────────────────────────────┐
│                 RN 页面启动完整链路                         │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  阶段一：Native 启动（Application + Activity）      │   │
│  │  可能问题：SDK 初始化、数据库、埋点、网络 SDK      │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  阶段二：Hermes Runtime 初始化                      │   │
│  │  可能问题：Heap、GC、Bytecode 加载                  │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  阶段三：Bundle 加载                                │   │
│  │  可能问题：Bundle 体积大、I/O 慢                    │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  阶段四：JS Entry 执行                              │   │
│  │  可能问题：同步 require、大型依赖                    │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  阶段五：React Render（Fiber）                      │   │
│  │  可能问题：组件层级深、重复 Render                  │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  阶段六：Fabric / UIManager Mount                   │   │
│  │  可能问题：图片解码、布局复杂、层级深                │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**这一章回答的核心问题：线上首页 3 秒白屏，怎么定位，怎么优化。**

## 第一节：一次 RN 页面启动到底经历了什么？
### ❌ 很多人以为
```plain
点击 Icon → RN 页面出来
```

中间发生了什么？不知道。

### ✅ 完整启动链路
```plain
用户点击 App Icon
        │
        ▼
Zygote 进程 fork
        │
        ▼
ActivityThread.main()          ← Android 启动入口
        │
        ▼
Application.attachBaseContext()
        │
        ▼
Application.onCreate()          ← ① Native 启动
        │
        ▼
ReactNativeHost 创建
        │
        ▼
ReactInstanceManager 创建
        │
        ▼
Hermes Runtime 初始化           ← ② Hermes 启动
        │
        ▼
加载 Bundle 文件                 ← ③ Bundle 加载
        │
        ▼
执行 JS Entry（index.js）       ← ④ JS 执行
        │
        ▼
React Fiber 初始化              ← ⑤ React Render
        │
        ▼
Fabric / UIManager Mount        ← ⑥ Mount
        │
        ▼
首屏显示完成
```

### 关键认知
> **首页 3 秒白屏，可能是以上任何一步的问题。第一步永远是"拆"，而不是"猜"。**
>

## 第二节：阶段一 —— Native 启动（很多人忽略）
### 问题
很多 RN 开发直接跳到 Bundle 优化。

实际上 Native 启动可能已经用了 1 秒。

### 常见问题
```java
// Application.onCreate()
public void onCreate() {
    super.onCreate();
    
    SDK.init();              // 网络 SDK
    Database.init();         // 数据库初始化
    Tracking.init();         // 埋点 SDK
    ABTest.init();           // AB 实验
    PushSDK.init();          // Push SDK
    ImageLoader.init();      // 图片库
    // ... 可能 10+ 个 SDK
}
```

每个 SDK 初始化 50-100ms，加起来可能 **500ms-1s**。

### 怎么定位
```latex
Android Studio → Profiler → CPU
    │
    ▼
查看 Application.onCreate() 的耗时
    │
    ▼
找到哪些 SDK 初始化最慢
```

### 优化方案
```java
// 方案1：延迟初始化
new Handler().postDelayed(() -> {
    SDK.init();  // 首屏显示后再初始化
}, 1000);

// 方案2：异步初始化
new Thread(() -> {
    SDK.init();
}).start();

// 方案3：按需初始化
// 只有用到时才初始化
```

### 一句话总结
> **RN 还没启动，Android 层可能已经用了 1 秒。优化 RN 之前，先看 Native 启动。**
>

## 第三节：阶段二 —— Hermes Runtime 初始化
### 真正发生什么
```latex
ReactInstanceManager
    │
    ▼
HermesRuntime 创建
    │
    ├── Heap 分配
    ├── GC 初始化
    ├── 内置对象注册（console、setTimeout...）
    ├── Bytecode 缓存加载
    └── JSI Runtime 初始化
```

### Hermes vs JSC
|  | JSC | Hermes |
| --- | --- | --- |
| 加载方式 | 解析 JS 源码 | 直接加载 Bytecode |
| 启动流程 | Source → Parser → AST → Bytecode | Bytecode → 执行 |
| 启动速度 | 慢（多两步） | 快 |


### 为什么 Hermes 快？
```plain
JSC 启动：
    JS 源码（字符串）
        ↓
    Parser 解析
        ↓
    AST（抽象语法树）
        ↓
    生成 Bytecode
        ↓
    执行

Hermes 启动：
    Bytecode（预编译）
        ↓
    直接执行
```

### 一句话总结
> **Hermes 在构建时就把 JS 编译成 Bytecode，运行时直接执行，省去了 Parse + AST 两步，所以启动更快。**
>

## 第四节：阶段三 —— Bundle 加载
### 问题
这是线上最常见的问题。

```plain
Bundle 15MB
    │
    ▼
Hermes 需要读取 15MB 文件
    │
    ├── 磁盘 I/O
    ├── 内存映射（Memory Mapping）
    └── 解析执行
```

### 为什么 Bundle 越来越大？
```plain
node_modules
    │
    ├── moment.js（600KB，用不到这么多）
    ├── lodash（500KB，只用了 1 个函数）
    ├── 多个 UI 库
    ├── 图片 Base64
    ├── 字体文件
    └── 业务代码
```

### 怎么定位
```latex
Bundle 分析工具：
    │
    ├── react-native-bundle-visualizer
    ├── Metro --profile
    └── source-map-explorer
```

### 优化方案
| 方案 | 效果 |
| --- | --- |
| 替换大型库 | moment → dayjs（600KB → 20KB） |
| 按需导入 | lodash → lodash-es 按需引用 |
| 资源外置 | 图片/字体不打包进 Bundle |
| Split Bundle | 首屏只加载必要代码 |
| Inline Requires | 用到时才 require |


### 一句话总结
> **Bundle 加载是白屏最常出问题的地方，但不要盲目优化，先分析到底什么占用了空间。**
>

## 第五节：阶段四 —— JS Entry 执行
### 很多人忽略
```javascript
// index.js
import { AppRegistry } from 'react-native';
import App from './App';           // ①
import { initTracking } from './tracking';  // ②
import { initABTest } from './abtest';      // ③
import { initNetwork } from './network';    // ④
import './polyfills';              // ⑤
// ... 可能几十个 import
```

**所有这些 import 都是同步执行的！**

### 问题
```plain
执行 index.js
    │
    ▼
import A → 解析 → 执行
    │
    ▼
import B → 解析 → 执行
    │
    ▼
... 几百个模块
    │
    ▼
终于执行到 AppRegistry.registerComponent
```

### Inline Requires
```javascript
// ❌ 传统方式（启动时加载）
import { formatDate } from './utils';

// ✅ Inline Requires（用时加载）
function formatDate(date) {
    const utils = require('./utils');  // 第一次调用时才加载
    return utils.formatDate(date);
}
```

### 效果
```plain
传统方式：
    启动时加载所有模块 → 耗时 500ms

Inline Requires：
    启动时只加载必要的模块 → 耗时 100ms
    其他模块用到时才加载
```

### 一句话总结
> **JS Entry 执行的耗时来自"同步加载了首页不需要的模块"。用 Inline Requires 或 Code Split 可以按需加载。**
>

## 第六节：阶段五 —— React Render
### 问题
```jsx
// 首页组件树
<Provider>
    <Provider>
        <Provider>          // 几十层 Provider
            <Provider>
                <Provider>
                    <NavigationContainer>
                        <RootStack>
                            <BottomTab>
                                <HomeScreen>
                                    <View>
                                        <View>
                                            <View>
                                                <View>
                                                    <Text>Hello</Text>
                                                </View>
                                            </View>
                                        </View>
                                    </View>
                                </HomeScreen>
                            </BottomTab>
                        </RootStack>
                    </NavigationContainer>
                </Provider>
            </Provider>
        </Provider>
    </Provider>
</Provider>

```

**几十层嵌套，Fiber 遍历成本高。**

### 怎么定位
```latex
React DevTools → Profiler
    │
    ▼
查看：
    ├── 首屏渲染耗时
    ├── 组件数量
    ├── 最耗时的组件
    └── 是否有重复 Render
```

### 优化方案
| 问题 | 方案 |
| --- | --- |
| 组件层级深 | 减少 Provider 嵌套，使用组合 |
| 组件数量多 | 懒加载、分块渲染 |
| 重复 Render | React.memo、useMemo、useCallback |
| 初始化计算重 | useEffect 延迟执行 |


### 一句话总结
> **React Render 的耗时来自组件树复杂度。用 React DevTools Profiler 定位最耗时的组件，而不是猜测。**
>

## 第七节：阶段六 —— Fabric / UIManager Mount
### 问题
JS 算完了，交给 Native 创建 View。

```latex
JS：创建 100 个 View
    │
    ▼
Fabric/UIManager：
    ├── 创建 100 个 Android View
    ├── 测量 100 次
    ├── 布局 100 次
    └── 绘制 100 次
    │
    ▼
如果图片很多 → 解码 20 张图 → 更慢
```

### 怎么定位
```latex
Android Studio → Profiler → CPU
    │
    ├── 查看 UI Thread 耗时
    ├── 查看 Layout 耗时
    └── 查看 Draw 耗时
```

### 优化方案
| 问题 | 方案 |
| --- | --- |
| View 数量多 | 减少层级、使用 FlatList |
| 图片解码慢 | 预置小图、WebP、缓存 |
| 布局复杂 | ConstraintLayout 替代嵌套 View |
| 测量次数多 | getItemLayout、固定尺寸 |


### 一句话总结
> **Mount 阶段是 Android 真正的 UI 创建。用 Android Profiler 定位，而不是只在 JS 层看。**
>

## 第八节：真实大厂案例（完整分析流程）
### 问题
> "首页 3 秒白屏，你怎么排查？"
>

### 第一步：拆启动链路 + 打点
```latex
时间线：
    Native 启动：  0ms ───────── 400ms ───┐
    Hermes 初始化：        400ms ─── 600ms ─┐
    Bundle 加载：               600ms ─── 2100ms ─┐
    JS Entry：                        2100ms ─── 2400ms ─┐
    React Render：                          2400ms ─── 2700ms ─┐
    Mount：                                     2700ms ─── 3100ms ─┐
    ──────────────────────────────────────────────────────────────────→
    总耗时：3100ms
```

### 第二步：找到瓶颈
```latex
发现：Bundle 加载用了 1500ms（占比 48%）
```

### 第三步：分析 Bundle
```latex
Bundle 分析工具：
    moment.js：   600KB（用于时间格式化）
    lodash：      500KB（只用了 merge 和 clone）
    业务代码：    8MB
    polyfills：   200KB
    其他：        1.2MB
    总计：        10.5MB
```

### 第四步：制定优化方案
| 问题 | 方案 |
| --- | --- |
| moment.js 大 | 替换为 dayjs（20KB） |
| lodash 大 | 按需导入，只引入 merge 和 clone |
| polyfills | 检查是否都需要 |
| 业务代码 | 开启 Inline Requires |
| 整体 | Code Split，首屏只加载必要代码 |


### 第五步：验证
```latex
优化后：
    Bundle 加载：1500ms → 400ms（减少 1100ms）
    总耗时：3100ms → 1600ms
```

### 关键认知
> **没有"万能优化方案"。每一步都要先打点、定位、分析，再动手。**
>

## 第九节：真正的大厂优化思路（★★★★★）
### 面试官追问
> "如果只能做一件事来优化首屏速度，你会做什么？"
>

### 标准回答（按 ROI 排序）
```plain
① 先打点定位
   不知道瓶颈在哪，优化无从谈起

② Bundle 优化（通常 ROI 最高）
   - 分析 Bundle 组成
   - 替换大型库（moment → dayjs）
   - 按需导入（lodash-es）
   - Inline Requires
   - Code Split

③ Native 启动优化
   - SDK 延迟/异步初始化

④ React 渲染优化
   - 减少组件层级
   - React.memo + useCallback

⑤ Mount 优化
   - 减少 View 层级
   - 图片预加载/缓存
```

### 一句话总结
> **优先级：定位 > Bundle > Native > React > Mount。不要一上来就加 memo。**
>

## 第十节：Android 客户端视角（你的最大优势）
### RN 启动 = Android 启动 + React
```plain
Android 启动流程：
    Zygote → ActivityThread → Application → Activity

RN 只是 Application 里多了一个 ReactInstanceManager
```

### RN 开发 vs Android 出身的 RN 开发
|  | RN 开发 | Android 出身的 RN 开发 |
| --- | --- | --- |
| 关注点 | Bundle、JS | Application、Activity、UI Thread |
| 优势 | React 优化 | 全链路优化 |
| 容易忽略 | Native 启动 | — |
| 容易被问倒 | Profiler 怎么用 | 熟悉 Android 工具 |


### 面试加分句
> "RN 的启动本质上是在 Android 启动的基础上，增加了 Hermes Runtime 初始化和 JS Bundle 加载。所以排查时我会先用 Android Studio Profiler 看 Native 启动是否有阻塞，再看 Hermes 和 Bundle 阶段。很多纯 RN 开发者会忽略 Native 层的问题，但作为 Android 出身的工程师，我会从一开始就把这两层一起考虑。"
>

## 第十一节：面试标准答案
### 问题：用户反馈首页白屏 3 秒，怎么排查？
> 我不会直接猜测原因，而是先**拆启动链路**，分别统计每一段的耗时。
>
> 整个链路包括：Android Native 启动（Application 初始化）→ Hermes Runtime 初始化 → Bundle 加载 → JS Entry 执行 → React Fiber 渲染 → Fabric/UIManager Mount。
>
> 首先，我会用 Android Studio Profiler 看 Native 层是否因为 SDK 初始化阻塞；然后检查 Bundle 大小和加载时间，通过 Bundle 分析工具看看是否有大型库（如 moment、lodash）可以替换或按需加载；接着用 React DevTools Profiler 看首页组件树是否过深、是否存在重复 Render；最后看 Mount 阶段图片解码和布局绘制是否过重。
>
> 定位到具体阶段后，再针对性优化：如果 Bundle 大就做 Code Split 和 Inline Requires；如果 Native 启动慢就做 SDK 延迟初始化；如果 React Render 慢就减少层级加 memo；如果 Mount 慢就优化 View 结构和图片。
>
> 最关键的原则是：**先定位，再优化。不要一上来就猜 Bundle 是唯一问题。**
>

## 第十章：Hermes（人话版总结）
### 核心问题：为什么 RN 不用 V8，自己搞了个 Hermes？
### 一、JS 引擎就是个"翻译官"
JS 代码不能直接在 CPU 上跑，需要有个中间人翻译成机器能懂的东西。

```plain
JS 代码 → [翻译官] → CPU 执行
```

这个翻译官就是 JS 引擎。

RN 以前用 JSC（JavaScriptCore），后来换成 Hermes，其实还可以用 V8——因为 **JSI 让 RN 和引擎解耦了**，想换就换。

---

### 二、V8 很快，但 Facebook 看重的不是"快"
V8 是 Google 的 Chrome 和 Node.js 用的引擎，**运行速度非常快**。

但 Facebook 发现一个核心问题：

> 用户根本不关心你的 JS 跑得有多快，**用户只关心 App 打开要多长时间**。
>

V8 在**冷启动**（第一次打开 App）时很慢，因为需要现场把 JS 代码编译成字节码。

```plain
V8 启动：
JS源码 → 解析 → 生成AST → 生成字节码 → 执行
         ↑
    这3步每次都要做，很慢
```

**Hermes 的思路：**

```plain
构建时提前编译好：
JS源码 → Hermes编译器 → .hbc字节码文件（提前打好包）

启动时：
.hbc字节码 → 直接执行（什么都不用解析）
```

所以 Hermes 的启动速度明显更快。

### 三、JIT？不要了
JIT（Just-In-Time 即时编译）是 V8 的杀手锏。

它在运行时发现某段代码被反复执行，就把它编译成机器码，下次直接跑机器码。

```plain
for (let i = 0; i < 100000; i++) {
  // 这行被反复执行 → JIT 把它编译成机器码 → 后面就飞快
}
```

**但移动 App 有个问题：页面可能打开 10 秒就关了。JIT 还没完成编译，用户已经走了，你编译了个寂寞。**

JIT 还占内存（机器码要存着），对移动端来说不划算。

**而且**：iOS 对 JIT 有限制，第三方 App 不能随便动态生成可执行代码。如果 Hermes 依赖 JIT，那 iOS 就炸了。



### 四、为什么 RN 官网推荐 Hermes？
说白了就是三件事：

```plain
① 启动快（冷启动时间是用户感知的第一印象）
② 包体小（去掉 JIT 省内存）
③ iOS 能用（不依赖动态代码生成，两边统一）
```



### 五、Hermes 不是万能的
如果长时间跑 CPU 密集型任务（比如 AI 推理、大量计算），V8 有 JIT，越跑越快。Hermes 没有 JIT，就一直那么慢。

但 RN 的典型使用场景（UI 渲染、交互、列表滚动）根本用不到那么多 CPU 密集型计算，所以 Hermes 的设计是合理的——**针对移动端场景优化，而不是为了跑分好看**。

### 六、和 Android 的 DEX 类比（Android 面试加分项）
这就像 Android 的 Java/Kotlin：

```plain
.java → .class → .dex（Android 的字节码格式）
```

Java 源码在构建时被编译成 DEX 字节码，App 安装后，ART 运行时直接加载 DEX 执行，不需要手机上再现场编译源码。

Hermes 也是：

```plain
.js → .hbc（Hermes 字节码）
```

构建时编译好，手机端直接执行字节码。

**这是很多 RN 开发者想不到的类比——但如果你是从 Android 转过来的，一眼就能看懂这个设计逻辑。**



### 七、面试答案（一句话版）
> Hermes 不是为了跑得比 V8 快，而是为了**启动更快、内存更小**。它在构建时预编译成字节码，不需要手机端现场解析源码；同时去掉 JIT 省内存，也避开了 iOS 的限制。这是 Facebook 针对移动端场景做的取舍，而不是技术上的全面超越。
>

## 第十一章：Bundle 生命周期（完整版）
### 📍 本章定位图
```plain
┌─────────────────────────────────────────────────────────────┐
│                    Bundle 生命周期                          │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   开发阶段                           │    │
│  │                                                     │    │
│  │  Source Code → Metro → Bundle (index.android.bundle)│    │
│  │                                                     │    │
│  │  Metro 做的 4 件事：                                │    │
│  │  ① 构建依赖图 (Dependency Graph)                   │    │
│  │  ② 代码转换 (Transform: JSX/TS → JS)              │    │
│  │  ③ 分配模块 ID (Module ID)                        │    │
│  │  ④ 打包成 Module Table                            │    │
│  └─────────────────────────────────────────────────────┘    │
│                            │                                │
│                            ▼                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   加载阶段                           │    │
│  │                                                     │    │
│  │  Hermes 直接加载 Bundle (Bytecode)                  │    │
│  │  或 JSC 解析 Bundle (Source)                        │    │
│  └─────────────────────────────────────────────────────┘    │
│                            │                                │
│                            ▼                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   执行阶段                           │    │
│  │                                                     │    │
│  │  require(0) → require(1) → require(2) → ...        │    │
│  │                                                     │    │
│  │  ⚠️ 所有 require 默认同步执行！                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                            │                                │
│                            ▼                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   更新阶段                           │    │
│  │                                                     │    │
│  │  CodePush → 下载新 Bundle → 替换 → 重启            │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

**这一章回答的核心问题：Bundle 是什么？为什么 import 一个库首页就慢了？CodePush 为什么不用发版？**



## 第一节：Bundle 到底是什么？
### ❌ 错误理解
> "Bundle 就是一个 JS 文件。"
>

### ✅ 正确理解
**Bundle 是整个 JS 世界的"快照"——包含了所有代码和依赖关系。**

```plain
你的项目：
    App.js
    ├── Home.js
    │   ├── List.js
    │   │   └── Item.js
    │   └── Header.js
    ├── Detail.js
    ├── utils/
    │   ├── format.js
    │   └── request.js
    ├── node_modules/
    │   ├── react/
    │   ├── react-native/
    │   ├── moment/
    │   └── lodash/
    │
    ▼ Metro 打包
    │
    ┌─────────────────────────────────────────────┐
    │           index.android.bundle              │
    │                                             │
    │  Module 0: "react-native"                   │
    │  Module 1: "react"                         │
    │  Module 2: "moment"                        │
    │  Module 3: "App.js"                        │
    │  Module 4: "Home.js"                       │
    │  Module 5: "utils/format.js"               │
    │  ...                                      │
    │  Module 823: "lodash/merge.js"             │
    └─────────────────────────────────────────────┘
```

### Bundle 的内部结构
```javascript
// 简化版 Bundle
var __r = function(moduleId) {
    // require 实现
};

__r(0);  // react-native
__r(1);  // react
__r(2);  // moment
__r(3);  // App.js
// ...
```

**每个模块都被分配了一个数字 ID，所有模块都在一个文件里。**



## 第二节：Metro 到底做了什么？
### 不是 Webpack
很多人把 Metro 和 Webpack 搞混。

|  | Webpack | Metro |
| --- | --- | --- |
| 目标 | Web 应用 | React Native |
| 配置 | 复杂 | 零配置 |
| 打包策略 | 支持多种格式 | 只输出 CommonJS |
| 热更新 | HMR | Fast Refresh |


### Metro 做的四件事
**① 构建依赖图（Dependency Graph）**

```plain
App.js
  ├── import Home from './Home'
  ├── import Detail from './Detail'
  └── import { request } from './utils/request'

Home.js
  ├── import List from './List'
  └── import Header from './Header'

List.js
  └── import Item from './Item'
  // ...

→ 生成一棵依赖树
```

**② 代码转换（Transform）**

```plain
TSX → JS
JSX → JS
ES6+ → ES5
```

**③ 分配模块 ID**

```latex
'App.js' → Module 0
'Home.js' → Module 1
'Detail.js' → Module 2
'utils/request.js' → Module 3
// ...
```

**④ 打包成 Bundle**

把所有模块拼接成一个文件，每个模块用 `__r()` 包裹。

### 一句话总结
> **Metro 是把你的项目代码和所有依赖，打包成一个"模块字典"的工具。**
>

## 第三节：为什么 import 一个库，首页就变慢了？（★★★★★）
### 很多人以为
> "import 只是引用，不会影响性能。"
>

### 实际发生的事
```javascript
// 你写的代码
import moment from 'moment';
import lodash from 'lodash';
import axios from 'axios';
```

**Metro 打包时：**

```latex
moment.js（600KB）→ 打进 Bundle
lodash.js（500KB）→ 打进 Bundle
axios.js（200KB）→ 打进 Bundle
```

**App 启动时：**

```latex
require(moment) → 解析 600KB → 执行初始化
require(lodash) → 解析 500KB → 执行初始化
require(axios) → 解析 200KB → 执行初始化
// 首页还没渲染，已经执行了 1.3MB 的代码
```

### 关键认知
> **影响启动速度的，不是 Bundle 的大小，而是启动时必须执行的模块数量。**
>

```latex
Bundle 10MB 但只执行 10% → 快
Bundle 5MB 但执行 80% → 慢
```

### 所以真正的问题是
> **首页加载了不需要的模块，而且这些模块在启动时同步执行了。**
>

## 第四节：require 为什么启动慢？
### 默认行为：同步加载
```javascript
// Bundle 里，所有 require 是同步的
__r(0);  // 执行 react-native
__r(1);  // 执行 react
__r(2);  // 执行 moment
__r(3);  // 执行 App.js
__r(4);  // 执行 Home.js
// ... 串行执行
```

```latex
时间轴：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
__r(0)   __r(1)   __r(2)   __r(3)   ...   __r(100)
  50ms     30ms    100ms     80ms          → 首页才能显示
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 问题
```plain
首页只需要 Module 0, 1, 3, 4, 5
但是启动时加载了 Module 2（moment）、Module 6（lodash）...
这些首页根本用不到！
```

### 一句话总结
> **默认 require 是同步的，启动时必须等待所有被 import 的模块执行完毕，首页才能渲染。**
>

## 第五节：inlineRequires 为什么快？（★★★★★）
### 核心原理
**不是不打包，而是延迟执行。**

### 传统方式
```javascript
// 传统方式：启动时执行
import moment from 'moment';  // ← 立即执行 600KB

function formatDate(date) {
    return moment(date).format('YYYY-MM-DD');
}
```

```latex
启动时：
    import moment → 解析 600KB → 执行 50ms
    // 即使用户还没用到格式化功能
```

### inlineRequires 方式
```javascript
// inlineRequires：按需执行
function formatDate(date) {
    const moment = require('moment');  // ← 第一次调用时才执行
    return moment(date).format('YYYY-MM-DD');
}
```

```latex
启动时：
    跳过 moment（不执行）

第一次调用 formatDate：
    require('moment') → 解析 600KB → 执行 50ms
```

### 效果对比
|  | 传统 require | inlineRequires |
| --- | --- | --- |
| 启动时加载 | 所有 import 的模块 | 只加载首页需要的模块 |
| 非首页模块 | 启动时同步执行 | 用到时才执行 |
| 启动速度 | 慢 | 快 |


### ⚠️ 关键澄清
> **inlineRequires 不是不打包，而是把模块加载时机从"启动时"推迟到"首次使用时"。**
>

```latex
Bundle 大小：不变（moment 还在 Bundle 里）
启动速度：变快（moment 没有被立即执行）
首次调用 moment：变慢（需要现场执行）
```

### 一句话总结
> **inlineRequires 优化的是"首次执行时机"，不是"是否打包"。**
>

## 第六节：RAM Bundle 为什么失败了？
### 什么是 RAM Bundle
```plain
传统 Bundle：
    index.android.bundle（一个文件，10MB）

RAM Bundle：
    ├── module0.js
    ├── module1.js
    ├── module2.js
    ├── ...
    └── module999.js
```

每个模块独立文件，按需加载。

### 理论上更快
```plain
启动时：
    只加载首页需要的模块（50 个文件）
    不是全部（1000 个文件）
```

### 实际上失败了
**Android 的随机 I/O 很慢。**

```latex
1000 个模块 = 1000 次文件读取
    ↓
每次读取都要磁盘寻址
    ↓
Flash 随机读取 ≈ 慢
```

```latex
一个 Bundle 文件：
    1 次 I/O 读取 → 10MB 连续读取 → 快

RAM Bundle：
    1000 次 I/O 读取 → 每次很小 → 慢
```

### Facebook 的结论
> "RAM Bundle 的理论收益被 Android 存储系统的随机 I/O 开销抵消了。"
>

## 第七节：Split Bundle 为什么越来越流行？
### 核心思想
把 Bundle 按页面拆分，首页只加载首页需要的代码。

```plain
Split Bundle 方案：
    ├── home.bundle.js（首页：200KB）
    ├── detail.bundle.js（详情页：300KB）
    ├── profile.bundle.js（个人页：150KB）
    └── common.bundle.js（公共：500KB）
```

### 加载策略
```latex
用户打开 App：
    加载 home.bundle.js + common.bundle.js = 700KB

用户点击详情：
    加载 detail.bundle.js（动态下载）= 300KB
```

### 对比 Android
```plain
Android Dynamic Feature：
    用户下载主 APK
    用到某个功能时才下载对应的 Feature Module

RN Split Bundle：
    用户下载主 Bundle
    进入某个页面时才下载对应的 Bundle
```

### 为什么越来越流行
| 原因 | 说明 |
| --- | --- |
| OTA 支持 | 可以单独更新某个 Bundle |
| 首屏快 | 首页只加载必要代码 |
| 增量更新 | 只下载变化的部分 |


## 第八节：CodePush 为什么不用发版？（★★★★★）
### 面试高频题
> "CodePush 为什么能修复 Bug 不用重新上架？"
>

### 答案
**因为 APK 没变，变的是 Bundle。**

```plain
传统发版：
    修改代码 → 打包 → 上架 → 用户下载 APK → 安装

CodePush：
    修改代码 → 打包 → 生成新的 Bundle → 上传服务器
    ↓
    App 启动时检查 → 有新 Bundle → 下载 → 替换本地 Bundle
    ↓
    重启时加载新 Bundle → Bug 修复
```

### CodePush 更新了什么？
```plain
CodePush 更新内容：
    ✅ JS 代码
    ✅ 样式（StyleSheet）
    ✅ 图片资源（Bundle 内引用的）
    ❌ Native 代码（Java/Kotlin/ObjC）
    ❌ AndroidManifest.xml
    ❌ 权限
    ❌ 新 Native 模块
```

### 所以 CodePush 的局限
```latex
如果 Bug 在 Native 层（如 CameraModule 崩溃）
    ↓
CodePush 更新不了
    ↓
必须发新 APK
```

### 面试加分句
> "CodePush 的本质是**运行时替换 JS Bundle**，不涉及 Native 层。所以 JS 层的 Bug 可以热修复，Native 层的 Bug 还是要发版。"
>

## 第九节：真实大厂案例
### 问题
首页启动突然慢了 500ms，排查发现：

```javascript
// 有人在首页新增了这行
import lodash from 'lodash';  // 500KB
```

### 分析
```latex
lodash 被 import
    │
    ▼
Metro 打包进 Bundle
    │
    ▼
首页启动时 require('lodash')
    │
    ▼
执行 500KB 的初始化代码
    │
    ▼
首页慢了 500ms
```

### 但问题是
**首页根本没用 lodash！**

只是某个工具函数里用了，但首页不需要这个工具函数。

### 解决方案
```javascript
// ❌ 错误（启动时加载）
import lodash from 'lodash';

// ✅ 正确（用时加载）
function deepMerge(obj1, obj2) {
    const lodash = require('lodash');  // 只有调用时才加载
    return lodash.merge(obj1, obj2);
}
```

### 结果
```latex
首页启动：恢复
首次调用 deepMerge：慢 50ms（只这一次）
```



## 第十节：Android 客户端视角
### Bundle 和 DEX 的类比
```plain
Android DEX：
    .java → .class → .dex（字节码）
    ↓
    启动时 ClassLoader 按需加载
    不是加载所有 Class

RN Bundle：
    .js → .bundle（Module Table）
    ↓
    启动时 __r() 按需执行
    inlineRequires 延迟加载
```

### 共同点
```plain
Android：
    DEX 里包含所有 Class
    但启动时只加载必要的
    用到时才 ClassLoader.loadClass()

RN：
    Bundle 里包含所有 Module
    但启动时只执行必要的
    用到时才 require()
```

### 面试加分句
> "inlineRequires 的设计逻辑和 Android 的 ClassLoader 按需加载非常类似。两者都是把"全部加载"改成"用到再加载"，从而优化冷启动时间。这也是为什么作为 Android 背景的 RN 开发者，我更容易理解这些优化策略的价值。"
>

## 第十一节：面试标准答案
### 问题：为什么 import 一个库，首页启动就变慢了？
> import 在 React Native 中会触发同步的 require 执行。虽然 Metro 构建时已经把库打进了 Bundle，但启动时仍然需要执行这个模块的初始化代码。如果首页 import 了 moment、lodash 这些大型库，即使首页暂时用不到，它们仍然会在启动时执行，从而延长首屏渲染时间。
>
> inlineRequires 可以解决这个问题。它不会减少 Bundle 大小，但会把模块的初始化从"启动时"推迟到"首次使用时"。这样首页启动只需要执行必要的代码，非首页模块的初始化成本被延后了。
>
> CodePush 和 Split Bundle 是另一种思路：CodePush 允许不重新发版就更新 Bundle 内容；Split Bundle 则把不同页面的代码拆分到不同的 Bundle 中，首页只加载首页需要的部分，进一步减少首屏必须执行的代码量。
>

## 第十二章：Crash、ANR、OOM（完整版）
## 第一节：一个真实线上事故
### 场景
凌晨 2 点，报警：

```latex
Crash Rate：0.3% → 3%（飙升 10 倍）
```

### ❌ 错误做法
> "打开 Crash 日志看看。"
>

### ✅ 正确做法
**第一步：先分类，再定位。**

```latex
           Crash 飙升 3%
                │
    ┌───────────┼───────────┐
    ▼           ▼           ▼
 JS Crash    Native      OOM/ANR
 (1.5%)      Crash       (0.8%)
             (0.7%)
```

**为什么先分类？**

```plain
JS Crash → 看 SourceMap → 修复 JS 代码
Native Crash → 看 Tombstone → 修复 C++/JNI
OOM → 看 Heap → 修复内存泄漏
ANR → 看主线程堆栈 → 修复同步阻塞
```

**处理方式完全不同，所以必须先分类。**



## 第二节：JS Crash 怎么定位？
### 线上 JS Crash 长什么样？
```plain
Fatal Exception: com.facebook.react.common.JavascriptException:
    undefined is not a function (evaluating 'p(1234)')
    
    at p(1234:55)
    at k(2233:14)
    at o(9988:11)
```

### 问题
**看不懂！**

```plain
p 是什么？
k 是什么？
o 是什么？
1234:55 对应哪一行？
```

因为 Metro 打包时做了**代码压缩（Minification）**：

```javascript
// 开发环境
function loginUser(username) {
    // ...
}

// Release 环境
function a(b) {  // 名字被压缩
    // ...
}
```

### 解决方案：SourceMap
```latex
Bundle（压缩后的代码）
        +
SourceMap（映射文件）
        ↓
    Symbolicate（还原）
        ↓
    "loginUser"
    "HomeScreen.js"
    "line 45"
```

### SourceMap 流程图
```latex
┌─────────────────────────────────────────────────────────────┐
│                    打包流程                                 │
│                                                             │
│  index.js → Metro → index.android.bundle                   │
│                    + index.android.bundle.map（SourceMap）  │
│                                                             │
│  开发机：保存 SourceMap                                     │
│  线上：只上传 Bundle                                        │
│  Crash 时：用 SourceMap 还原                               │
└─────────────────────────────────────────────────────────────┘
```

### 面试标准回答
> "JS Crash 需要依赖 SourceMap 进行 Symbolication。Metro 打包时会生成 SourceMap 文件，记录了压缩后的代码和原始代码的映射关系。线上发生 JS Crash 时，后台会记录压缩后的调用栈，我们需要用 SourceMap 还原成真实的源码路径和行号。如果 SourceMap 丢失，JS Crash 几乎无法定位。"
>

### ⚠️ 关键
```latex
SourceMap 千万不能丢！
    │
    ├── 不能上传到 CDN（会被下载）
    ├── 不能提交到 Git（会暴露源码）
    └── 必须在 CI 构建时自动上传到 Crash 平台
```



## 第三节：Native Crash 怎么定位？
### 典型 Native Crash
```latex
signal 11 (SIGSEGV), code 1 (SEGV_MAPERR)
pc 0000000000123456 /data/app/.../libreactnativejni.so
```

### SIGSEGV 是什么？
```plain
SIGSEGV = Segmentation Fault = 野指针
```

通俗说：**访问了不该访问的内存地址。**

### RN 中最容易出现 Native Crash 的地方
```latex
JSI
    │
    ├── HostObject 生命周期问题
    │   └── JS 已释放，C++ 还在用 → Crash
    │
    ├── JNI 引用管理问题
    │   ├── 缓存了 JNIEnv 跨线程使用
    │   ├── DeleteLocalRef 后继续使用
    │   └── GlobalRef 未释放
    │
    ├── Fabric
    │   └── ShadowNode 生命周期管理
    │
    └── Hermes
        └── JS 引擎内部错误
```

### 怎么定位 Native Crash？
```latex
① 查看 Tombstone（Android 原生 Crash 日志）
    ↓
② 找到崩溃线程和 PC 地址
    ↓
③ 用 addr2line 找到对应的 C++ 代码行
    ↓
④ 分析崩溃时的调用栈
```

### 面试加分句
> "Native Crash 是 RN 线上最难定位的问题之一。因为它发生在 C++ 层，JS 的 try-catch 完全无法捕获。我们会在 CI 构建时保留 so 文件的符号表，配合 Android NDK 的 addr2line 工具还原崩溃地址对应的源码位置。"
>

## 第四节：JNI Crash 为什么这么难？
### 常见 JNI Crash
```latex
JNI DETECTED ERROR IN APPLICATION:
    use of deleted local reference
```

### 为什么 JNI Crash 难定位？
**① 堆栈不清晰**

```plain
JNI 调用链非常长：
    Java → JNI → C++ → JNI → Java
    ↓
    崩溃在哪一层？不清楚
```

**② 引用管理复杂**

```cpp
// ❌ 错误 1：GlobalRef 泄漏
jobject globalRef = env->NewGlobalRef(localRef);
// 忘记 DeleteGlobalRef → 内存泄漏

// ❌ 错误 2：使用已删除的引用
env->DeleteLocalRef(localRef);
// 继续使用 localRef → Crash

// ❌ 错误 3：跨线程使用 JNIEnv
// 线程 A 获取的 JNIEnv 在线程 B 使用 → Crash
```

**③ JS 和 Java 生命周期不同步**

```latex
JS GC 回收了 HostObject
    ↓
但 C++ 还持有 Java GlobalRef
    ↓
Java 对象无法被 GC → 内存泄漏
```

### 面试标准回答
> "JNI Crash 通常和引用管理有关。常见问题包括：误缓存了 JNIEnv（线程私有）、忘记释放 GlobalRef、使用已删除的 LocalRef、或者 HostObject 生命周期管理不当。定位时需要在关键 JNI 调用前后加日志，或者使用 AddressSanitizer 检测内存问题。"
>

## 第五节：OOM 为什么最难？
### 三个 Heap，三种 OOM
```latex
┌─────────────────────────────────────────────────────────────┐
│                    RN 内存模型                              │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                 JS Heap（Hermes）                   │    │
│  │  存放：JS 对象、数组、闭包、函数                    │    │
│  │  泄漏原因：缓存 Map 不清理、闭包引用                │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                Java Heap（ART）                    │    │
│  │  存放：Activity、View、Java 对象                   │    │
│  │  泄漏原因：静态引用、匿名内部类、监听未注销        │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │               Native Heap（C++）                   │    │
│  │  存放：Bitmap（像素数据）、JNI GlobalRef、C++对象  │    │
│  │  泄漏原因：Bitmap 未 recycle、GlobalRef 未释放     │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 第一步：确认是哪个 Heap OOM
```latex
Android Studio → Profiler → Memory
    │
    ├── Java Heap 高 → Java 泄漏
    ├── Native Heap 高 → Native 泄漏（Bitmap、JNI）
    └── JS Heap 高 → JS 泄漏（Hermes）
```

### 真实案例
```plain
OOM 飙升
    │
    ▼
打开 Profiler
    │
    ├── Java Heap：正常
    ├── JS Heap：正常
    └── Native Heap：+400MB ← 找到！
    │
    ▼
原因：首页 Banner 20 张 4K 图片
    Bitmap 没有 recycle
    │
    ▼
修复：图片尺寸控制 + 缓存清理
```

### 面试标准回答
> "RN 的 OOM 排查比纯 Android 更复杂，因为涉及三个独立的 Heap。我会先用 Android Profiler 确认是哪个 Heap 在增长：JS Heap 增长说明 Hermes 缓存了过多 JS 对象；Java Heap 增长说明 NativeModule 或 View 泄漏；Native Heap 增长最常见的原因是 Bitmap 或 JNI GlobalRef 没有释放。定位到具体 Heap 后再深入分析对应的泄漏点。"
>

## 第六节：ANR 为什么发生？
### ANR 的本质
```latex
UI Thread 被阻塞超过 5 秒
```

### RN 中 ANR 的常见原因
**① NativeModule 同步调用耗时**

```java
@ReactMethod(isBlockingSynchronousMethod = true)
public String getDeviceInfo() {
    Thread.sleep(5000);  // UI Thread 阻塞 5 秒
    return "info";
}
```

**② Bridge 通信阻塞**

```latex
JS Thread 繁忙
    ↓
UI Thread 等待 JS 响应
    ↓
超时 5 秒
    ↓
ANR
```

**③ 主线程 IO 操作**

```java
// 在主线程读文件
String data = readLargeFile();  // 可能超过 5 秒
```

### 怎么定位 ANR？
```latex
① 抓取 ANR Trace 文件（/data/anr/traces.txt）
    ↓
② 找到主线程调用栈
    ↓
③ 看主线程在哪个方法上阻塞
    ↓
④ 修复（移到子线程/异步）
```

### 面试加分句
> "ANR 是 Android 特有的问题，纯 RN 开发往往不会关注。但 RN 应用中如果错误使用了同步 NativeModule 或在主线程执行了耗时操作，同样会触发 ANR。定位时需要在系统采集的 /data/anr/traces.txt 中查看主线程堆栈。"
>

## 第七节：Perfetto 为什么是定位利器？（★★★★★）
### 什么是 Perfetto？
```plain
Android 的新一代系统级性能分析工具
    │
    ├── 可以看到所有线程状态
    ├── 可以看到 CPU 调度
    ├── 可以看到 Binder 通信
    └── 可以看到 GPU 渲染
```

### 用 Perfetto 定位 RN 卡顿
```latex
打开 Perfetto 录制
    │
    ├── 用户滑动页面
    │
    ▼
查看各线程状态
    │
    ├── Main Thread：频繁 Layout → UI 瓶颈
    ├── JS Thread：一直 Busy → JS 瓶颈
    ├── RenderThread：Idle → GPU 空闲
    └── Binder：频繁通信 → IPC 开销大
```

### 真实案例
```plain
用户反馈：滑动掉帧
    │
    ▼
Perfetto 录制
    │
    ├── Main Thread：正常（绿色）
    ├── RenderThread：正常（绿色）
    └── JS Thread：全红（一直 Busy）
    │
    ▼
结论：JS 线程是瓶颈
    │
    ▼
优化 renderItem 计算
```

### 面试加分句
> "Perfetto 比传统 Profiler 强在它能看整个系统的线程调度，而不是只看单个进程。在定位 RN 卡顿时，Perfetto 可以同时看到 Main Thread、JS Thread、RenderThread 的状态，帮助判断瓶颈到底在 UI、JS 还是 GPU。"
>

## 第八节：Flipper 怎么用？
### ❌ 错误回答
> "Flipper 用来抓网络请求。"
>

### ✅ 正确回答
Flipper 在 RN 调试中至少可以看：

| 功能 | 用途 |
| --- | --- |
| React DevTools | 查看组件树、Props、State |
| Hermes Debugger | JS 断点调试 |
| Network Inspector | 查看网络请求 |
| Layout Inspector | 查看 View 层级 |
| Logs | 查看日志 |
| Performance Monitor | JS FPS / UI FPS |


### 定位流程
```latex
卡顿/崩溃
    │
    ▼
打开 Flipper
    │
    ├── Performance Monitor：看 JS FPS 和 UI FPS
    │
    ├── 如果 JS FPS 低 → Hermes Debugger Profiler
    │
    ├── 如果 UI FPS 低 → Layout Inspector 看 View 层级
    │
    └── 如果都不行 → Android Profiler
```



## 第九节：完整定位流程
### 线上事故处理 S.O.P.
```plain
┌─────────────────────────────────────────────────────────────┐
│                    第一步：分类                             │
│                                                             │
│  Crash 类型 → JS / Native / OOM / ANR                     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    第二步：定位                             │
│                                                             │
│  JS Crash    → SourceMap Symbolicate                       │
│  Native Crash → Tombstone + addr2line                      │
│  OOM         → Android Profiler（确认哪个 Heap）           │
│  ANR         → /data/anr/traces.txt                        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    第三步：修复                             │
│                                                             │
│  JS    → 修复 JS 代码                                      │
│  C++   → 修复 JNI / JSI 生命周期                          │
│  OOM   → 释放 Bitmap / 清理缓存 / 减少内存占用            │
│  ANR   → 异步化 / 移出主线程                               │
└─────────────────────────────────────────────────────────────┘
```



## 第十节：面试标准答案
### 问题：线上 Crash 飙升 10 倍，你怎么定位？
> 我不会直接打开某一条 Crash 日志，而是**先分类**，区分是 JS Crash、Native Crash、OOM 还是 ANR，因为它们的定位工具和修复方式完全不同。
>
> + 如果是 **JS Crash**，我会通过 SourceMap 做 Symbolication，还原真实的 JS 调用栈。
> + 如果是 **Native Crash**，我会查看 Tombstone 和 Signal 类型，结合 addr2line 定位到具体的 C++ 代码行，重点关注 JSI、JNI、Fabric 相关调用。
> + 如果是 **OOM**，我会先用 Android Profiler 确认是 JS Heap、Java Heap 还是 Native Heap 在增长，再针对性地排查泄漏点。
> + 如果是 **ANR**，我会抓取 traces.txt 查看主线程堆栈，定位是哪个同步操作阻塞了 UI Thread。
>
> 定位完成后再制定修复方案，而不是一开始就假设是某一种问题。
>

## 架构
### 🧠 第一章：UI Runtime 的本质问题（面试第一句话定调）
**面试官：** “你觉得 UI 框架的本质是什么？”  
**你的回答（加分项）：**

> “UI 框架的核心不是‘画 UI’，而是解决一个根本问题：**当数据变化时，如何以最小的成本更新 UI**。所有的优化，本质都是在优化三个环节：**找变化、算变化、应用变化**。”
>

---

### 🔥 第二章：四大范式演化（你回答时的“坐标系”）
面试官一旦追问“你怎么看 React Native 和其他方案”，你立刻亮出这四层：

#### 🟦 1. 原始命令式（Android View / UIKit）
+ **模型：** `View Tree` + `invalidate`。
+ **痛点：** 手动维护 UI，`requestLayout` 极贵（触发整个树的 measure/layout/draw）。
+ **面试杀点：** `invalidate` 只重绘，`requestLayout` 会重新测量布局，性能损耗完全不是一个量级。

#### 🟨 2. VDOM / Fiber（React / RN）
+ **模型：** `State` → `Fiber Diff` → `Commit`。
+ **核心贡献：** 引入了可中断的调度（时间切片），把“找变化”从不可控变成了可调度。
+ **RN 对应的坑：** 以前 JS 和 Native 之间用 Bridge 序列化传指令，导致“算变化”的成本被放大了。

#### 🟩 3. 细粒度响应式（Signals / Solid / Vue3）
+ **模型：** `State` → `依赖图（Dependency Graph）` → `精准更新特定节点`。
+ **为什么快：** 不用像 React 那样 diff 整个组件树，它是 O(1) 级别更新。
+ **面试杀点：** React 是“不知道哪变了，所以整个子树重新算一遍”；Signals 是“精确知道哪变了，只改那一块”。

#### 🟪 4. 编译时 + 原生运行时（Compose / Flutter / Lynx / Kuikly）
+ **模型：** `DSL` → `AST` → `直接映射 Native/Skia`。
+ **趋势：** 尽可能把运行时的工作（如 memo、依赖收集）提前到**编译期**去做。
+ **面试杀点：** VDOM 是运行时的 Diff，而 Compose 是利用编译器在编译期就标记好了哪些会变（Stable/Unstable），从而减少运行时的开销。

---

### 🧠 第三章：统一模型（面试终极“三板斧”）
不管面试官问什么框架，你回答时都紧扣这三步：

1. **找变化（检测）**：是 setState 全量 diff，还是 Signals 依赖追踪，还是 Compose 编译期标记？
2. **算变化（计算）**：是走 Fiber 链表可中断，还是同步计算，还是直接跳过 Diff？
3. **应用变化（渲染）**：是 Patch DOM，还是 Native View 复用，还是 Skia 重绘？

这能证明你**看透了本质**，而不是只会背 API。

---

### 🧠 第四章：大厂追问链的“标准答案话术”
帮你把这几个最难回答的“送命题”配上人话答案：

#### Q1：React 性能比 Vue3/Solid 差，为什么不用 Signals？
+ **话术：**

> “Signals 是细粒度更新，性能确实更好。但 React 的设计哲学是 **UI as a function of state**，它追求的是数据的**可预测性**和**纯函数**。一旦引入 Signals，会破坏这种从根到叶的纯净渲染流程。React 选择用 React Compiler 在编译期做优化，而不是在运行时引入响应式机制来打乱它的核心模型。”
>

#### Q2：Compose 为什么不需要 VDOM？
+ **话术：**

> “Compose 的 `SlotTable` 本质上是一个**可变的 UI 结构树**。它不需要像 React 那样生成 VDOM 去 diff，因为它通过编译器分析，明确知道哪些 `@Composable` 函数会随着状态变化。它直接修改 SlotTable 的节点，然后调用 `Recompose` 去更新具体的 `RenderNode`，跳过了 VDOM 这一步。”
>

#### Q3：Flutter 为什么不用原生 View？
+ **话术：**

> “为了**极致的跨端一致性**。如果像 RN 那样映射到原生 View，不同系统（Android/iOS）的渲染表现会有细微差别。Flutter 直接内置了 Skia 引擎，自己控制从布局到绘制的每一帧，保证了像素级的一致。这是一种‘以性能换一致性’的设计，而对于游戏类或设计稿要求极高的应用，这种方案更优。”
>

---

### 💡 这份总结在你面试 RN 时的“插入时机”
千万不要一上来就背这个，要**等面试官让你比较技术方案时，再“不经意”地亮出来**。

**场景模拟：**  
面试官：“你觉得 React Native 和 Flutter 最大的区别是什么？”  
你（祭出大招）：

> “从 UI Runtime 的本质看，RN 属于 **VDOM/Fiber 范式**，把 Diff 放在 JS 里算；而 Flutter 属于 **Native Runtime 范式**，直接在 Skia 上构建 UI 树。RN 的优势在于它更贴近 Web 生态，而 Flutter 绕过了原生 View，虽然内存占用可能更高，但在复杂动画一致性上表现更优。另外，现在新出的 Kuikly 和 Lynx，它们试图走 **DSL + 编译时** 路线……”
>

这段话说完，面试官基本知道你是**有架构视野的 Android 客户端**，而不是只会写 RN 页面的前端。



## 第六章：Compose Runtime 本质（面试完全版）
### **这一章的核心目标：让你用面试能讲清的方式，说清楚 Compose 为什么比 React 快。**
## 🧠 第一部分：Compose 和 React 本质区别（一句话定生死）
### 面试官问："你怎么看 Compose 和 React 的区别？"
### ❌ 错误回答
> "Compose 是 Android 的，React 是 Web 的。"
>

### ✅ 正确回答（一句话定调）
> **React 是"每次重新理解结构"，Compose 是"结构被记住，只重新执行函数"。**
>

|  | React | Compose |
| --- | --- | --- |
| 更新单位 | 整个组件树 | 单个 Composable 函数 |
| 核心机制 | VDOM Diff | SlotTable 复用 |
| 找变化 | 树遍历 + Diff | 索引对比 + Skip |
| 成本 | 每次 render 都要"重新理解" | 结构稳定，只算变化部分 |


### 人话版
```plain
React：
    "我不知道 UI 长什么样，我每次都要重新算一遍。"
    → 所以每次都要 Diff 整棵树

Compose：
    "我知道 UI 长什么样，我记住了。"
    → 所以只要看哪块变了，只改那块
```



## 🧠 第二部分：SlotTable（Compose 的核心黑科技）
### 1️⃣ SlotTable 是什么？（一句话）
> **用数组模拟 UI 树的"稳定存储结构"。**
>

React 每次 render 都生成一棵新树（VDOM），然后和上次的树对比。

Compose 不干这事。

Compose 的 UI 结构被存储在一个**数组**里：

```latex
SlotTable:
[0] Column
[1] Text("A")
[2] Text("B")
[3] Button
[4] Text("Click")
```

### 2️⃣ 为什么是数组，不是树？
因为数组有**稳定索引**。

```kotlin
Column {
    Text("A")   // → Slot 1
    Text("B")   // → Slot 2
    Button {    // → Slot 3
        Text("Click")  // → Slot 4
    }
}
```

**下次 recomposition 时，Compose 直接去 Slot 1、2、3、4 找对应的节点，不需要遍历整棵树找"这个节点在哪"。**

### 3️⃣ 为什么 SlotTable 快？
```latex
React：
    新 VDOM → 对比旧 VDOM → 找出差异 → 更新
    成本：O(树的大小)

Compose：
    新值 → 去 SlotTable 对应位置 → 比较 → 更新
    成本：O(变化的节点数)
```

**不需要 Diff 整棵树，只需要"去固定位置看看变了没"。**

### 面试话术
> "SlotTable 本质上是一个用数组实现的 UI 结构缓存。Compose 第一次执行时把 UI 结构"记住"在 SlotTable 里，后续更新时只需要去对应的 Slot 位置读/写数据，不需要重新理解整个 UI 树的结构。这是 Compose 比 React 快的根本原因之一。"
>

## 🧠 第三部分：Recomposition（不是 re-render）
### 1️⃣ 核心区别
| React | Compose |
| --- | --- |
| 重新执行整个组件函数 | 重新执行被影响的 Composable |
| 生成新 VDOM | 复用 SlotTable |
| 叫 "re-render" | 叫 "recomposition" |


### 2️⃣ Recomposition 的本质
```kotlin
@Composable
fun A() {
    Text(state.value)  // state 变化 → A() 重新执行
}
```

注意：**不是 UI 重建，是函数重执行。**

```plain
Recomposition：
    ① 重新执行 A() 函数
    ② 读取 state 的新值
    ③ 去 SlotTable 找到 Text 的 Slot
    ④ 更新 Text 的内容
    ⑤ 跳过没有变化的节点
```

### 3️⃣ Skip Mechanism（面试重点）
Compose 会做一件事：

```latex
检查 Composable 的参数：
    如果没变 → 跳过这个 Composable
    如果变了 → 执行它
```

```kotlin
@Composable
fun Greeting(name: String) {  // name 不变 → 跳过
    Text("Hello $name")
}
```

**Skip 的本质：**

不是 `memo`，而是：

> **SlotTable + 参数稳定性（Stability）+ 编译器分析**
>

| 机制 | 说明 |
| --- | --- |
| Stable Parameter | Compose 编译器标记哪些类型是"稳定的" |
| Structural Equality | 用 equals 比较参数是否变化 |
| Compiler Inference | 编译器自动判断是否需要跳过 |


### 面试话术
> "Compose 的 skip 机制和 React 的 memo 不同。React 的 memo 是运行时缓存，需要开发者手动加。Compose 的 skip 是编译器自动分析的——如果 Composable 的参数是 Stable 的且没有变化，编译器会自动跳过这次执行。这是 Compose 能保持高性能的核心设计，因为大部分 UI 在大多数情况下是不需要更新的。"
>

## 🧠 第四部分：remember（不是缓存，是"状态绑定"）
### 1️⃣ remember 的本质
```kotlin
val x = remember { ExpensiveObject() }
```

很多人说这是"缓存"。

**不对。**

> **remember 是把值和 SlotTable 的 Slot 绑定。**
>

```latex
remember 做的事：
    ① 在 SlotTable 里给这个值占一个位置
    ② 第一次执行 → 执行 lambda，存到 Slot
    ③ 后续 recomposition → 直接从 Slot 取
    ④ 离开 composition → 销毁
```

### 2️⃣ 生命周期
```latex
Composition 开始
    ↓
remember 创建，值存入 Slot
    ↓
Recomposition → 从 Slot 复用
    ↓
Recomposition → 从 Slot 复用
    ↓
离开 Composition → 销毁
```

### 3️⃣ 面试追问："remember 和 ViewModel 有什么区别？"
|  | remember | ViewModel |
| --- | --- | --- |
| 生命周期 | Composition 生命周期 | Activity/ViewModelStore 生命周期 |
| 作用域 | 单个 Composable | 整个 Activity/Fragment |
| 存哪里 | SlotTable | ViewModelStore |
| 跨屏幕旋转 | ❌ 会丢失 | ✅ 保留 |


### 面试话术
> "remember 不是全局缓存，它的生命周期绑定在 Composable 的 Composition 上。Composable 从屏幕上移除，remember 的值就会被销毁。如果要跨 Activity 或跨配置更改保留数据，那应该用 ViewModel。"
>

## 🧠 第五部分：Snapshot（Compose 的隐藏核心 ⭐⭐⭐⭐⭐）
### 1️⃣ Snapshot 是什么？（一句话）
> **Compose 的 State 是"版本化"的。**
>

类似数据库的 MVCC（多版本并发控制）：

```latex
State v1 → State v2 → State v3
```

### 2️⃣ 为什么需要 Snapshot？
```latex
问题场景：
    UI 正在渲染，State 突然变了
    ↓
    一部分 UI 用旧值，一部分用新值
    ↓
    UI 不一致
```

```plain
Snapshot 解决：
    每个 State 变更都产生一个新版本（Snapshot）
    Recomposition 在某个 Snapshot 上执行
    保证整个 UI 的一致性
```

### 3️⃣ 核心机制
```latex
读 Snapshot：
    → 追踪依赖（Tracing dependency）
    记录"这个 Composable 读了哪个 State"

写 State：
    → 使当前 Snapshot 失效（Invalidate）
    → 创建新 Snapshot
    → 提交（Commit）
    → 触发依赖的 Composable 重新执行
```

### 4️⃣ 面试杀点："Compose 的 State 为什么线程安全？"
> 因为 Snapshot 是线程局部的。每个线程有自己的 Snapshot，写入 State 时会创建一个新的 Snapshot，其他线程的 Snapshot 不受影响。这保证了在并发场景下，UI 不会读到"半完成"的状态。
>

### 面试话术
> "Snapshot 是 Compose 的并发安全基础。它让 State 的读写操作在不同版本上进行，互不干扰。这有点像数据库的 MVCC——读操作读的是当前 Snapshot，写操作产生新 Snapshot，commit 后通知所有依赖方更新。"
>

## 🧠 第六部分：Compose vs React Fiber（终极对比）
```plain
┌─────────────────────────────────────────────────────────────────┐
│                    React Fiber                                 │
│                                                                 │
│  State 变化                                                     │
│      ↓                                                         │
│  Render 阶段（可中断）                                         │
│      ↓                                                         │
│  生成新 VDOM                                                   │
│      ↓                                                         │
│  Diff 旧 VDOM + 新 VDOM ← 成本：O(树的大小)                   │
│      ↓                                                         │
│  Commit 阶段                                                   │
│      ↓                                                         │
│  更新 DOM                                                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Compose                                     │
│                                                                 │
│  State 变化                                                     │
│      ↓                                                         │
│  标记受影响的 Composable（Invalidation）                       │
│      ↓                                                         │
│  Recomposition（重新执行受影响的函数）                         │
│      ↓                                                         │
│  去 SlotTable 对应位置读/写 ← 成本：O(变化的节点数)           │
│      ↓                                                         │
│  Commit 阶段（更新 UI）                                        │
└─────────────────────────────────────────────────────────────────┘
```

| 维度 | React Fiber | Compose |
| --- | --- | --- |
| 找变化 | Diff 整棵树 | 追踪依赖 + SlotTable |
| 算变化 | Tree Traversal | 函数重执行 |
| 成本 | O(树的大小) | O(变化的节点数) |
| 中断 | 支持（Fiber） | 支持（工作线程） |
| 核心优化 | 时间切片 | 结构记忆 + Skip |


## 🧠 第七部分：为什么 Compose 可以比 React 快？
一句话：

> **React 在"算变化"，Compose 在"避免计算"。**
>

```plain
React 的哲学：
    "我不知道哪里变了，所以我全算一遍"

Compose 的哲学：
    "我知道结构没变，所以我只算变化的部分"
```

### 具体原因
| 原因 | 说明 |
| --- | --- |
| ① 无 VDOM Diff | SlotTable 直接定位，不需要遍历整棵树 |
| ② Skip 机制 | 编译器自动跳过未变化的 Composable |
| ③ 结构记忆 | SlotTable 记住了 UI 结构，不需要重新理解 |
| ④ 精准更新 | 只重新执行受影响的 Composable 函数 |
| ⑤ 编译期优化 | 稳定性分析在编译期完成，运行时零成本 |


## 🧠 第八部分：Compose 的真实瓶颈（面试加分点 🔥）
面试官如果问："Compose 有什么缺点？"

### ✅ 正确回答（展示深度）
**① Recomposition 粒度问题**

```latex
如果整个页面都在一个 Composable 里
    ↓
State 变化 → 整个页面 Recompose
    ↓
等于没优化
```

**解决：** 拆分 Composable，让每个 State 只影响最少的 UI 范围。

**② State 扩散问题**

```latex
一个 State 被 100 个地方引用
    ↓
变化时 → 100 个 Composable 全部需要 Recompose
    ↓
依赖图过于复杂
```

**③ 编译器不完全可靠**

```latex
某些动态场景（如反射、动态 class loading）
    ↓
编译器无法做静态分析
    ↓
Skip 机制失效
```

**④ 学习成本**

```latex
开发者需要理解：
    - 状态提升
    - 稳定性标记（@Stable）
    - 重组作用域
    - 副作用处理（LaunchedEffect）
```

### 面试话术
> "Compose 虽然比 React 快，但它也有自己的坑。最典型的是 recomposition 粒度问题——如果开发者把所有 UI 写在一个大 Composable 里，State 变化会导致整个函数重执行，优化效果就没了。另外，State 扩散会形成复杂的依赖图，导致 Recompose 范围扩大。所以用好 Compose，需要理解它的重组模型，而不是简单地把 XML 改成 Composable。"
>

## 🧠 第九部分：Compose 在 UI 演进中的位置
```plain
┌─────────────────────────────────────────────────────────────────┐
│                    UI 框架演进路径                              │
│                                                                 │
│  XML / View System                                             │
│  特点：命令式、手动更新、性能依赖开发者                         │
│  代表：Android View、UIKit                                    │
│                      ↓                                         │
│  Virtual DOM / Fiber                                           │
│  特点：声明式、运行时 Diff、可中断                             │
│  代表：React、React Native                                     │
│                      ↓                                         │
│  ╔══════════════════════════════════════════════════════════╗  │
│  ║  SlotTable + Recomposition（结构记忆）                   ║  │
│  ║  代表：Compose、SwiftUI                                  ║  │
│  ╚══════════════════════════════════════════════════════════╝  │
│                      ↓                                         │
│  Signals（细粒度响应式）                                       │
│  特点：依赖追踪、O(1)更新、无 Diff                            │
│  代表：Vue3、Solid、Svelte                                    │
│                      ↓                                         │
│  Compiler-driven（编译时优化）                                 │
│  特点：运行时工作移到编译期、自动优化                          │
│  代表：React Compiler、Svelte 5、Angular Signals              │
└─────────────────────────────────────────────────────────────────┘
```



## 🚀 面试终极总结（你必须会说）
### 面试官问："你怎么理解 Compose？"
> Compose 的本质不是 Android UI 框架，而是一种 **基于 SlotTable 的结构记忆 + 函数级重执行模型**。
>
> 它和 React 的本质区别不是语法，而是：
>
> + **React 依赖 Diff 来理解 UI**——每次更新都要对比两棵树
> + **Compose 依赖结构记忆来避免 Diff**——结构被记住，只重新执行受影响的函数
>
> 通过 SlotTable、Snapshot、编译器 Skip 机制，Compose 实现了比 React 更精准的更新模型。它的核心哲学是"我知道结构没变，所以我只算变化的部分"，而不是"我不知道哪里变了，所以我全算一遍"。
>



## 第八章：Kuikly / Lynx / DSL Runtime —— 谁在“绕开 RN”？（完整版）
### 📍 这一章在整个课程中的位置
```plain
┌─────────────────────────────────────────────────────────────────┐
│                    跨端 UI Runtime 演进路径                     │
│                                                                 │
│  第一代：原生 View 系统（Android View / UIKit）                 │
│       ↓                                                        │
│  第二代：Runtime-driven UI（React Native / React）             │
│       ↓                                                        │
│  第三代：Compile-time UI（Kuikly / SwiftUI）                   │
│       ↓                                                        │
│  第四代：Binding-driven UI（Lynx）                             │
│       ↓                                                        │
│  第五代：Custom Engine（Flutter / Skia）                       │
└─────────────────────────────────────────────────────────────────┘
```

**这一章的目标：不是讲这些框架是什么，而是讲它们为什么会出现，以及它们和 RN 的本质区别。**



## 🧠 第一部分：先给一句总纲（面试第一句话可以直接用）
如果面试官问：

> “你怎么看现在这些新的跨端框架？Kuikly、Lynx 这些？”
>

你的第一句话应该是：

> **新一代跨端框架的核心目标不是优化 React Native，而是绕开 React Native 的运行时模型（JS + Fiber + Bridge / Shadow Tree）。**
>

这句话定了调，面试官就知道你理解的是“结构问题”，而不是“性能问题”。



## 🧭 第二部分：RN 的“结构性瓶颈”是什么？
要理解 Kuikly / Lynx 为什么出现，必须先理解 RN 的问题不是性能，而是：

> **Runtime 结构决定了上限。**
>

### 🔴 React Native 的经典链路
```latex
JS Thread（React Fiber）
        ↓
Bridge / JSI
        ↓
Native Shadow Tree
        ↓
UI Thread Render
```



### ❗ RN 的三个结构性问题
**问题 1：Runtime Split（JS / Native 双世界）**

+ UI 逻辑在 JS 线程
+ 渲染在 Native 线程
+ 状态需要跨线程同步

👉 **本质问题：这是一个分布式 UI 系统。**

**问题 2：跨层传输成本**

即使 JSI 改进了 Bridge：

+ 仍然存在跨层调用
+ 仍然存在结构传输成本
+ JS 和 Native 之间没有“共享内存 UI 树”

**问题 3：Fiber 是“运行时解释器”**

+ runtime diff
+ runtime scheduling
+ runtime reconciliation

👉 **UI 结构在运行时才能确定，上限受 runtime 性能决定。**



## 🧠 第三部分：新一代框架的核心思路
新一代跨端框架做了一个根本性的转向：

> **不再优化 runtime，而是“提前确定 UI 结构”。**
>

## 🟦 路线一：DSL Runtime（Kuikly / Flutter / SwiftUI 思路）
### 核心思想
> **UI 不再是 runtime 计算结果，而是“编译后的结构”。**
>

### 共同链路
```latex
DSL / Declarative Code
        ↓
AST / UI Tree（编译期生成）
        ↓
Native Render Tree
        ↓
Skia / Native UI
```

### 和 RN 的最大区别
|  | RN | DSL Runtime |
| --- | --- | --- |
| UI 结构确定时机 | 运行时（Runtime） | 编译时（Compile-time） |
| 核心工作 | Fiber Diff | AST 编译 |
| 跨端方式 | Bridge 传输 | Native 直接执行 Tree |
| Runtime 复杂度 | 高（Fiber + Scheduler + Lane） | 低（极简 runtime） |


### Kuikly 的本质（腾讯）
一句话理解：

> **“小程序 DSL + Native Render”**
>

特点：

+ DSL 描述 UI
+ 编译成 Native UI Tree
+ Runtime 极简
+ 不需要 React

### 面试回答
> Kuikly 这类 DSL 框架，本质上是把 UI 结构的确定时机从运行时提前到编译时。React Native 在运行时才知道 UI 长什么样，所以需要 Fiber 去 Diff；Kuikly 在编译时就知道 UI 长什么样，运行时只需要去“填充数据”。这就是为什么 DSL 框架可以比 RN 更轻量、启动更快。
>

## 🟩 路线二：Lynx（字节的“去 React 化”路线）
### 核心思想
> **不再依赖 React / Fiber / VDOM。**
>

### Lynx 架构
```latex
JS / DSL
        ↓
Native Binding Layer
        ↓
Layout Engine
        ↓
Skia / Native Render
```

### 和 RN / React 的最大区别
|  | RN | Lynx |
| --- | --- | --- |
| UI 驱动 | React Runtime | Native Binding |
| Diff | 有（Fiber Diff） | 无 |
| 控制方 | JS 控制 UI | Native 控制 UI |
| React 依赖 | 核心依赖 | 不依赖 |


### Lynx 本质一句话
> **UI 更新不再“计算 diff”，而是“直接绑定结构”。**
>

### 面试回答
> Lynx 的核心不是替代 React，而是改变 UI 驱动方式。RN 是 JS 驱动的 render 模型——状态变化后 JS 算好 UI，告诉 Native 去改；Lynx 是 Native 驱动的 binding 模型——数据直接绑定到 Native 层，Native 自己决定怎么更新 UI。所以 Lynx 不需要 React，也不需要 Fiber Diff。
>

## 🟨 路线三：Flutter / Skia 系（统一渲染层）
### 核心思想
> **不依赖 Native UI，而是自己画 UI。**
>

### 链路
```latex
Dart
 ↓
Widget Tree
 ↓
Render Object Tree
 ↓
Skia Canvas
```

### 和 RN 的本质区别
|  | RN | Flutter |
| --- | --- | --- |
| UI 渲染 | Native View | Skia 自绘 |
| 跨端方式 | Bridge / JSI | Engine |
| Platform 依赖 | 依赖原生 UI 能力 | 完全不依赖 |
| UI 一致性 | 受平台影响 | 完全一致 |


### Flutter 的优势来源
+ 不受 Android / iOS UI 差异影响
+ 完全控制 Render Pipeline
+ 没有跨线程 UI 树同步



## 🧠 第四部分：三大路线本质对比（面试核心表）
| 维度 | RN | DSL（Kuikly） | Lynx | Flutter |
| --- | --- | --- | --- | --- |
| UI 模型 | React Runtime | AST Compile | Native Binding | Custom Render |
| Diff | 有（Fiber） | 无 | 无 | 无 |
| Runtime | 重（Fiber + Scheduler） | 轻 | 极简 | Engine |
| JS 角色 | 核心 | 可选 | 部分 | 无 |
| 跨端方式 | Bridge / JSI | Compile Tree | Binding Layer | Skia Engine |
| UI 结构确定 | 运行时 | 编译时 | 绑定时 | 构建时 |


## 🧠 第五部分：为什么这些方案“正在绕开 RN”？
注意：

> **不是“技术更快”，而是“结构更简单”。**
>

### RN 的问题本质
> **UI = Runtime Computation System**
>

UI 需要在运行时通过 Fiber 计算出来。

### 新体系的思路
> **UI = Compiled Structure / Direct Binding System**
>

UI 结构在编译时或绑定时就已经确定。

### 三个关键趋势
**趋势 1：Runtime 越来越少**

+ React → Compiler 优化
+ DSL → AST 编译
+ Lynx → Native Binding

**趋势 2：Diff 被逐步消灭**

+ VDOM → Signals → Compile-time → None

**趋势 3：JS 变“弱中心”**

+ RN：JS = UI 核心
+ Lynx / Kuikly：JS = Logic / Optional
+ Flutter：JS = None



## 🧠 第六部分：这三者真正的“竞争关系”
很多人误解它们是竞争关系，其实不是。

### 实际结构
```latex
        UI Evolution Tree

React Native（Runtime UI）
        ↓
DSL Runtime（Kuikly / SwiftUI）
        ↓
Binding Runtime（Lynx）
        ↓
Custom Render Engine（Flutter）
```

它们不是横向竞争，而是：

> **逐步“去 Runtime 化”的不同路径。**
>

## 🧠 第七部分：RN 在这一体系中的位置（面试级结论）
### RN 的真实定位
> **RN = JS Runtime UI 的最后一代主流方案。**
>

### RN 的问题不是性能，而是：
+ Runtime 太复杂（Fiber + Scheduler + Lane + Bridge）
+ Bridge 结构不可完全消除
+ Fiber Diff 是核心负担，而非优化

### 所以 Industry 在做的是：
> **不是优化 RN，而是绕过 RN。**
>

## 🧠 第八部分：面试终极总结（可以直接背）
如果面试官最后问：

> “你怎么总结这一波跨端演进？”
>

### 标准满分回答：
> 当前跨端框架的演进方向并不是 RN 的性能优化，而是三条路径：
>
> 1. **DSL Runtime（Kuikly / SwiftUI）** → Compile-time UI，UI 结构在编译时确定
> 2. **Binding Runtime（Lynx）** → Native-driven UI，去 React 化，直接绑定
> 3. **Custom Engine（Flutter）** → Self-rendered UI，Skia 自绘，绕开 Native UI
>
> 它们的共同目标不是比 RN 快，而是：
>
> **消除 Runtime Diff 和 JS 主导 UI 的结构性依赖。**
>
> UI 框架演进的本质不是跨端能力增强，而是 **UI Runtime 的逐步消解**——从 Runtime-driven 到 Compile-time，到 Binding-driven，到 Engine-driven，每一步都在减少运行时的计算，提升结构的确定性。
>

## 
### 🧠 终极跨端/多端 UI Runtime 对比表（面试版）
| 框架 | UI模型本质 | 是否依赖 Native UI | Runtime结构 | 核心机制 | JS/语言角色 | 是否有 VDOM/Fiber | 核心特点 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **React Native (RN)** | Runtime-driven UI | ✅ 是 | JS + Bridge + Native Tree | Fiber diff + reconciliation | JS驱动 | ✅ 有 Fiber/VDOM | 运行时计算 UI |
| **Flutter** | Engine-driven UI | ❌ 否 | Dart + Skia Engine | Widget → RenderObject → Skia | Dart | ❌ 无 VDOM | 自绘渲染系统 |
| **KMP (Kotlin Multiplatform)** | Shared Logic + Native UI | ❌（UI不统一） | Kotlin shared layer + Native UI | 共享业务逻辑 | Kotlin | ❌ 无 UI runtime | **不做UI统一，只做逻辑共享** |
| **Compose (Android)** | Declarative Runtime UI | ❌（Android native） | SlotTable + Recomposition | state-driven recomposition | Kotlin | ❌ 无 VDOM | SlotTable skip |
| **SwiftUI (iOS)** | Declarative Runtime UI | ❌（iOS native） | View Graph + diff engine | diff + recomposition | Swift | ❌ 无 VDOM | 系统级 UI DSL |
| **Kuikly (腾讯)** | Compile-time DSL UI | ❌ | DSL → AST → Native Tree | UI编译生成 | DSL | ❌ 无 VDOM | 编译期生成 UI |
| **Lynx (字节)** | Binding-driven UI | ❌ | JS/DSL → native binding layer | 直接绑定更新 | JS/DSL | ❌ 无 VDOM | 去 React 化 |
| **Kotlin Compose Multiplatform（延伸）** | Shared Compose Runtime | ❌/半 | Compose runtime + targets | SlotTable + compiler | Kotlin | ❌ | UI跨平台复用 |
| **SolidJS / Signals体系** | Reactive graph UI | Web DOM | Signal graph | dependency tracking | JS | ❌ | 无 render / diff |


---

# 🧠 一眼看懂的“分类地图”
把它压缩成 4 大派系（面试更好用）：

---

## 🟦 ① Runtime Diff 系（React 系）
👉 RN / React

```plain
state → render → diff → commit
```

特点：

+ Fiber
+ VDOM
+ runtime成本高

---

## 🟩 ② Native Declarative 系（系统级）
👉 Compose / SwiftUI

```plain
state → recomposition → UI tree update
```

特点：

+ SlotTable / ViewGraph
+ 无 VDOM
+ 紧贴系统

---

## 🟨 ③ Compile-time UI 系（DSL）
👉 Kuikly

```plain
DSL → AST → Native Tree
```

特点：

+ UI提前确定
+ runtime最轻
+ 可预测性强

---

## 🟥 ④ Binding / Reactive 系
👉 Lynx / Solid / Vue3

```plain
state → dependency graph → node update
```

特点：

+ 无 render
+ 无 diff
+ 精细更新

---

## 🟪 ⑤ Hybrid Shared Logic 系（KMP）
👉 Kotlin Multiplatform

```plain
shared business logic
+ platform UI
```

特点：

+ ❗不做 UI runtime
+ 只解决逻辑复用
+ UI仍然原生

---

# 🧠 关键认知（面试杀点）
这一点非常重要：

**KMP 和 RN / Flutter / Lynx 根本不是同一赛道**

---

## ❗ KMP 的本质：
👉 “逻辑复用方案”，不是 UI 框架

---

## ❗ RN / Flutter / Lynx 的本质：
👉 “UI runtime 方案”

---

# 🧠 面试终极一句话总结（可以直接背）
如果面试官让你总结：

---

当前跨端技术可以分为三类：

1. Runtime UI（RN）：通过 Fiber/VDOM 在运行时构建 UI
2. Engine/UI DSL（Flutter / Kuikly / Lynx / Compose）：通过编译或绑定减少 runtime 计算
3. Logic Sharing（KMP）：不统一 UI，只统一业务逻辑

它们并不是竞争关系，而是解决不同层级的问题。

---





## 🧠 第一层：WebView 本质与性能
### ❓Q1：WebView 为什么比 Native 慢？
> WebView 本质运行的是 Chromium 浏览器内核。一个页面需要经历 HTML → DOM Tree → CSSOM → Render Tree → Layout → Paint → GPU Composite 完整流水线，而 Native View 直接 Measure/Layout/Draw，少了好几层转换。此外，JS 引擎初始化、网络资源下载、CSS/JS 解析也是首次加载的重要耗时。
>

### ❓Q2：为什么第二次打开会快？
> Chromium 进程已经启动，Renderer 已存在，V8 已初始化，加上 DNS 缓存、HTTP 缓存、图片缓存、资源缓存，白屏明显减少。
>

### ❓Q3：WebView 为什么会白屏？
> 白屏原因很多，一般按阶段排查：
>
> + **页面资源问题**：HTML 没回来、JS/CSS 加载失败、接口 404
> + **渲染问题**：Renderer Crash、GPU Crash、RenderProcessGone
> + **JS 问题**：JS 死循环、Layout 时间过长、大量同步 JS
> + **初始化问题**：WebView 初始化慢、Chromium 首次启动
>
> 优化手段：预创建 WebView、离线包、资源预加载、DNS Prefetch、WebViewPool、Skeleton、RenderProcessGone 重建。
>

### ❓Q4：WebView 为什么耗内存？
> WebView 本质上是一个完整的浏览器实例：Chromium + Blink + V8 + GPU + Network + Cache + Cookie + Image Decode。单页面几十 MB，多个 WebView 同时存在时 OOM 风险显著增加。
>

## 🧠 第二层：JSBridge 与通信
### ❓Q5：JS 怎么调用 Native？
> 常见三种方式：
>
> + **addJavascriptInterface**：官方方案，JS 通过 `window.Android.test()` 直接调用 Native 方法
> + **URL Scheme**：JS 修改 `location.href` 触发 `shouldOverrideUrlLoading()` 拦截
> + **evaluateJavascript**：Native 主动执行 JS 代码，用于回调
>
> `addJavascriptInterface` 在 Android 4.2 之前存在反射漏洞，所以很多公司采用 URL Scheme + MessageChannel 或 postMessage 方式。
>

## 🧠 第三层：生命周期与内存
### ❓Q6：WebView 生命周期有哪些坑？
> 最经典的是 Activity 泄漏：WebView 持有了 Activity 的 Context，如果没有在 `onDestroy()` 中调用 `webView.destroy()`、`removeView()`、`loadUrl("about:blank")`，Activity 无法释放，导致内存泄漏。另外 `onPause()`/`onResume()` 需要正确调用来暂停/恢复 JS 定时器和视频播放。
>

## 🧠 第四层：缓存机制
### ❓Q7：WebView 缓存有哪些？
> 四层缓存：Memory Cache、Disk Cache、HTTP Cache、Service Worker Cache，再加上 Cookie、LocalStorage、SessionStorage、IndexedDB。HTTP Cache 依赖服务器的 Cache-Control、ETag、Last-Modified 等 Header 决定是否重新请求。
>

## 🧠 第五层：性能优化
### ❓Q8：WebView 如何优化启动？
> 五个方向：
>
> + 预初始化：Application 阶段提前创建 WebView，预热 Chromium
> + WebView Pool：维护一个 `Stack<WebView>`，页面打开直接复用
> + 离线包：HTML/CSS/JS 提前下载到本地，减少网络等待
> + 资源预加载：DNS Prefetch、HTTPS 预连接、图片预加载
> + Skeleton：先展示骨架屏，用户感知上白屏消失
>

## 🧠 第六层：Chromium 与多进程
### ❓Q9：Chromium 为什么多进程？
> 浏览器天然多进程：Browser Process（主控）、Renderer Process（渲染）、GPU Process（GPU 加速）、Utility Process（网络/解析）。Renderer 崩溃时 Browser 不一定崩，隔离性更好，稳定性更强。
>

## 🧠 第七层：Hybrid 容器架构
### ❓Q10：如果让你设计一个 WebView 容器？
> 容器层应该封装成 `WebContainer`，统一管理：
>
> + 生命周期（onCreate/onResume/onPause/onDestroy）
> + JSBridge（Native 能力注入）
> + 权限管理（摄像头、定位、文件）
> + Cookie / 登录态同步
> + 网络请求（拦截 + 注入 Header）
> + 离线包加载策略
> + WebViewPool 复用
> + 性能监控（白屏检测、加载耗时）
> + Crash 恢复（`onRenderProcessGone` 重建）
> + 路由管理
>
> 业务页面只需调用 `open(url)`，容器统一处理登录、分享、支付、定位、拍照、上传等 Bridge 能力。
>

### ❓Q11：为什么很多公司要自己封装 WebView？
> 不是“方便复用”，而是架构层面要统一：
>
> + **统一能力接入**：登录态同步、Cookie 管理、分享、支付、定位、拍照、文件上传等都由容器统一提供，业务 H5 无需重复实现
> + **统一安全策略**：域名白名单、JSBridge 权限校验、HTTPS 强制、证书校验、文件访问限制
> + **统一性能优化**：WebView 预热、对象池复用、离线包、资源预加载、首屏监控、白屏检测
> + **统一稳定性**：`onRenderProcessGone` 崩溃恢复、异常日志采集、Crash 监控
> + **统一可运营能力**：灰度发布、AB 实验、动态配置、远程开关、埋点统计
>
> 大厂的 WebView 往往不是一个控件，而是一个完整的 Hybrid 容器平台。
>

## 🧠 第八层：跨端对比
### ❓Q12：WebView 和 RN 区别？
> WebView 是 HTML/CSS/JS 运行在 Chromium 内核中，最终渲染为 DOM；RN 是 JS 通过 Shadow Tree + Yoga 布局，最终生成 Native View（Android View / iOS UIView）。所以 RN 更接近 Native 渲染，但 WebView 在动态发布能力上更强。
>

### ❓Q13：WebView 和 Flutter 区别？
> Flutter 通过 Widget → Element → RenderObject → Skia 自绘，完全绕过 Native View 和 DOM；WebView 是浏览器内核渲染 HTML。Flutter 在渲染一致性上更强，WebView 在 Web 生态兼容和热更新上更强。
>

## 第一部分：WebView 底层机制
### 【】❓Q13：WebView 第一次打开为什么特别慢？
第一次创建 WebView 相当于启动一个完整的浏览器进程，主要经历：

```latex
new WebView()
    ↓
WebViewFactory 加载
    ↓
加载 WebView APK（系统 WebView 更新后首次加载）
    ↓
dlopen libwebviewchromium.so
    ↓
初始化 JNI 绑定
    ↓
初始化 Browser Process
    ↓
初始化 Blink 渲染引擎
    ↓
初始化 V8 / JavaScript Engine
    ↓
初始化 GPU Context / Skia
    ↓
建立 Renderer 进程通信（IPC）
```

所以第一次打开通常需要 **300~800ms**，第二次就降到几十 ms。

### ❓Q14：为什么 Application 提前 new WebView 有用？
因为首次创建 WebView 时最耗时的步骤（加载 so、初始化 V8、GPU、建立 IPC）全部在 Application 阶段提前完成。真正打开页面时 Chromium 已经就绪，Activity 可以直接复用预热好的实例。

### ❓Q15：为什么不用 new WebView()，而是用 WebViewPool？
创建 WebView 的成本不仅是第一次初始化，还包括 Renderer、Surface、GPU、缓存、Cookie、Bridge、JS Context 等一系列资源。每次重新创建开销很大。用 `Stack<WebView>` 维护一个对象池，Activity 销毁后将 WebView 重置（`loadUrl("about:blank")`、清除历史、清除表单数据）后放回池中，下次直接取用，避免重复创建。

### ❓Q16：为什么不能无限复用 WebView？
WebView 持有大量状态：History、Cookie、JS Context、DOM 状态、滚动位置、输入状态、Video、WebSocket 连接等。如果没有彻底重置就直接复用，下一页会继承上一页的状态，造成数据污染或行为异常。所以复用前必须重置。

WebViewPool 的核心思想不是保留页面，而是保留浏览器。回收时通过 `loadUrl("about:blank")` 等方式清理当前页面的 DOM、JS、History 等页面状态，避免业务污染；但不会调用 `destroy()`，因此 WebView 实例以及底层已经初始化好的 Chromium 运行环境仍然保留。下一次打开页面，相当于在一个已经启动好的浏览器里加载新网页，而不是重新启动整个浏览器，所以页面启动速度会明显快于重新 `new WebView()`。

## 第二部分：Chromium 多进程
### ❓Q17：Chromium 为什么要多进程？
浏览器本身是一个不可信环境，网页 HTML、JS、广告、第三方脚本都可能在渲染过程中崩溃。Chromium 采用多进程架构隔离风险：

+ **Browser Process（主进程）**：UI、Cookie、Network、权限管理
+ **Renderer Process（渲染进程）**：Blink、DOM、Layout、V8 执行
+ **GPU Process**：OpenGL、Skia、合成
+ **Utility Process**：网络服务、音视频解码

Renderer 崩溃不会影响 Browser，页面可以恢复，不影响其他页面或整个 App。

### ❓Q18：RenderProcessGone 是什么？
Android O 开始，WebView 的 Renderer 进程被独立出来，崩溃时不会导致整个 App 闪退，而是回调 `onRenderProcessGone()`。常见原因：Renderer OOM、SIGSEGV、系统杀死后台进程。开发者可以在回调中销毁并重新创建 WebView，尝试恢复页面。

## 第三部分：JSBridge 与通信
### ❓Q19：JSBridge 为什么不用 HTTP？
HTTP 通信路径是：JS → 网络 → 服务器 → App，延迟高且依赖网络。JSBridge 是 JS Runtime → JNI → Java 的直接调用，毫秒级完成。



### ❓Q20：evaluateJavascript 底层是什么？
`evaluateJavascript()` 本质是 Java 通过 JNI 通知 Chromium 的 Renderer 进程，在 V8 引擎中编译并执行一段 JS 代码，执行结果再通过 IPC 回传给 Java 层 Callback。

### ❓Q21：WebView Cookie 为什么和 OkHttp 不同步？
WebView 的 Cookie 由 `CookieManager` 管理，是 Chromium 内置的浏览器 Cookie 存储；OkHttp 的 Cookie 由 `CookieJar` 管理，是 OkHttp 独立的 HTTP 客户端 Cookie 存储。两套系统互不感知。所以登录成功后需要手动调用 `CookieManager.setCookie()` 同步 Cookie，否则 WebView 会认为用户未登录。

## 第四部分：安全
### ❓Q22：addJavascriptInterface 为什么危险？
Android 4.2 之前，JS 可以通过反射调用 Java 对象的任意方法，包括 `getClass()` → `ClassLoader` → `Runtime.exec()`，从而执行任意系统命令。Google 在 Android 4.2 之后增加了 `@JavascriptInterface` 注解，只有标注了该注解的方法才能被 JS 调用。



### ❓Q23：WebView 还有哪些安全措施？
常见的安全策略包括：Bridge 方法白名单、域名白名单、强制 HTTPS、禁止 Mixed Content、禁用 FileAccess、Release 包关闭 Debug 模式。



## 第五部分：Hybrid 容器设计
### ❓Q24：如果让你设计一个 Hybrid 容器，你会怎么做？
建议分成四层：

```latex
业务层
    ↓
页面层
    ↓
Hybrid SDK
    ↓
Chromium
```

Hybrid SDK 统一封装：

+ WebContainer：生命周期、事件分发、状态管理
+ Bridge：消息路由、权限校验、回调管理
+ Cookie / Login：登录态同步、Session 管理
+ Monitor：首屏耗时、白屏检测、Crash 上报
+ Offline：离线包加载、增量更新
+ Permission：摄像头、定位、文件访问
+ Pool：WebView 对象池管理
+ Crash：Renderer 崩溃恢复
+ Router：URL 路由、拦截、跳转

Bridge 部分采用 **Message → Dispatcher → Plugin** 的插件化架构。分享、登录、摄像头、定位、支付等都是独立 Plugin，业务新增“扫一扫”功能只需新增 `ScanPlugin`，无需改动 Bridge 核心。



## 第六部分：首屏优化
### ❓Q25：如何优化 WebView 首屏？
按时间轴回答：

1. **启动前预热**：Application 阶段提前创建 WebView，预热 Chromium
2. **请求前预加载**：DNS Prefetch、TLS 预连接、HTML/CSS/JS 预加载
3. **对象复用**：WebViewPool 维护 WebView 对象池
4. **资源优化**：图片压缩、HTTP Cache、离线包、CDN、按需加载
5. **渲染优化**：Skeleton 骨架屏、首屏 SSR、减少阻塞 JS、异步加载非关键资源
6. **监控治理**：启动耗时、HTML 下载、DOM Ready、First Paint、FCP、可交互时间、白屏率、Renderer Crash、Bridge 调用耗时等全链路指标，形成性能看板持续优化



## 第七部分：技术视野
### ❓Q26：WebView 已经这么成熟了，为什么还有 RN / Flutter / Compose？
本质上，这些技术是在 **开发效率、运行性能、动态化能力、跨平台成本** 四个维度之间做不同的权衡：

| 技术 | 优势 | 劣势 | 适用场景 |
| --- | --- | --- | --- |
| WebView | 动态更新快、跨平台成本低、运营灵活 | 渲染性能和交互弱于原生 | 活动页、营销页、资讯页 |
| React Native | 原生控件渲染、JS 开发效率高 | Bridge 通信有开销 | 中后台、业务页面 |
| Flutter | 自绘渲染、一致性和性能好 | 包体积大、与原生生态融合成本高 | 新业务、跨平台应用 |
| Compose | 原生声明式 UI、类型安全、性能优秀 | 仅限 Android、需要 Kotlin | Android 原生业务 |


## WebView 通信方式 · 面试完整版
### 📌 先按方向分类
```latex
JS → Native（JS 调用 Native）
Native → JS（Native 调用 JS）
```



## 一、JS → Native
### 方案一：addJavascriptInterface（官方方案）
```java
webView.addJavascriptInterface(new AndroidBridge(), "Android");
```

JS 调用：

```javascript
window.Android.login("123")
```

Java 接收：

```java
class AndroidBridge {
    @JavascriptInterface
    public void login(String id) { }
}
```

流程：

```latex
JS(V8) → Chromium → JNI → Java Object → Method Invoke
```

+ **优点**：官方支持，调用简单，可同步（部分场景）
+ **缺点**：Android 4.2 之前存在反射漏洞，需要 `@JavascriptInterface` 注解



### 方案二：URL Scheme
JS 触发：

```javascript
location.href = "myapp://login?id=123"
```

Native 拦截：

```java
shouldOverrideUrlLoading()  // 解析 scheme + host + query
```

流程：

```latex
JS → URL → Chromium → WebViewClient → Java
```

+ **优点**：兼容所有 Android 版本
+ **缺点**：通过 URL 跳转触发，调用链路较重，且有页面跳转的视觉影响



### 方案三：postMessage（现代方案）
HTML 端：

```javascript
window.postMessage(data, targetOrigin)
```

Android 端：

```java
WebMessagePort / postWebMessage()
```

流程：

```latex
JS → MessageChannel → Native
```

+ **优点**：比 URL Scheme 更干净，符合 Web 标准
+ **缺点**：需要 Android 5.0+ 或 AndroidX 兼容库



### 方案四：Prompt Hack（历史方案）
JS 调用：

```javascript
prompt(JSON.stringify({ method: "login", params: {} }))
```

Native 拦截：

```java
onJsPrompt()
```

+ 支付宝、微信早期大量使用
+ 现在已经基本淘汰



## 二、Native → JS
### 方案一：evaluateJavascript（推荐，4.4+）
```java
webView.evaluateJavascript("alert('hello')", callback)
```

底层流程：

```latex
Java → JNI → Renderer → V8 → Compile → Run → Result → Callback
```

+ **优点**：异步回调拿到返回值，官方推荐
+ **缺点**：仅 Android 4.4+，不过现在基本没有更早的版本了



### 方案二：loadUrl（旧方案，4.4 前）
```java
webView.loadUrl("javascript:test()")
```

本质：浏览器导航到 `javascript:` 协议

+ **缺点**：不能拿返回值，必须主线程调用



## 三、双向通信封装（Hybrid SDK 标准做法）
大厂通常会封装统一的 Bridge，而不是直接暴露 API：

JS 调用：

```javascript
Bridge.call("login", { uid: 1 })
```

Native 收到：

```json
{
  "method": "login",
  "params": { "uid": 1 },
  "callbackId": 1001
}
```

流程：

```latex
Message → Dispatcher → Plugin（LoginPlugin） → 执行 → 结果回传
```

Native 回传：

```javascript
Bridge.callback(1001, result)
```



## 四、追问：为什么不用 HTTP 通信？
HTTP 是 **JS 和 Server** 或 **Native 和 Server** 之间的通信协议，用于跨网络。JSBridge 是 **JS Runtime 和 Native** 之间的进程内通信，不需要经过网络协议栈，延迟更低，并能直接调用摄像头、定位、支付等本地能力，HTTP 无法完成这些操作。两者不属于同一维度的问题。



## 五、JSBridge 底层到底是什么？
JSBridge 并不是一种具体技术，而是一种通信模式。它负责建立 JS Runtime 与 Native 之间的双向通信。实现方式包括 `addJavascriptInterface`、URL Scheme、`postMessage`、`evaluateJavascript` 等。现代 Hybrid 容器通常会在这些基础能力之上封装统一协议，将调用抽象成 Message，由 Dispatcher 分发到各个 Native Plugin，再通过 callbackId 将结果异步返回给 JS。
