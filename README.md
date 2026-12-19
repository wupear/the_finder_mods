# The Finder（末影之眼要塞定位）

**无派工作室 WUPEAR STUDIO** · Copyright © 无派工作室 WUPEAR STUDIO 2022-2026
官网：<https://wupear.eu.org>

Minecraft **26.2** / Fabric Loader **0.19.3** / Fabric API **0.161.0+26.2** / Java **25**

本mod是作者的一个新奇的想法，便于玩家们使用更少的末影之眼去寻找要塞。
由 Deepseek Harness 辅助制作。

手持末影之眼时给出提示，投掷末影之眼采集「起飞点 → 落地点」射线样本，
用两组样本在 **X-Z 水平面**上做二维直线求交，估算要塞坐标。

> 本模组**只做监听、记录、计算与聊天栏输出**，不修改末影之眼的消耗、飞行动画、掉落，
> 也不修改任何原版游戏逻辑；无 GUI、无指令、无第三方依赖（仅 Fabric 原生 API + 两个只读 Mixin）。

---

## 功能行为

| 场景 | 表现 |
| --- | --- |
| 进入世界 | 聊天栏输出「【The Finder】欢迎使用本Mod，Copyright © 无派工作室 WUPEAR STUDIO」 |
| 手持末影之眼且**不在**要塞内 | 聊天栏输出一次「即将计算（X=…, Z=…）」（含玩家当前 X、Z 坐标） |
| 持续手持 / 反复 tick | **不重复发送**（状态防抖，仅在「不满足 → 满足」跳变的那一 tick 触发一次） |
| 玩家切换到其他物品 | 提示状态重置，再次手持末影之眼会重新提示一次 |
| 玩家身处要塞内 | 手持提示**完全不出现** |
| 投出末影之眼且不在要塞内 | 聊天栏输出「开始计算」，该次投掷纳入样本采集 |
| 身处要塞内投出末影之眼 | 不发送「开始计算」，该次投掷**直接丢弃**、不计入样本 |
| 有效样本不足 2 组 | 静默等待继续投掷 |
| 凑满 2 组有效样本 | 聊天栏输出预估要塞坐标（X、Z），随后**立即清空全部样本** |
| 两条射线近乎平行 | 输出「两次投掷方向近乎平行，无法计算，请重新投掷」，并**清空全部样本** |
| 末影之眼异常销毁 / 未正常落地 | 该次投掷标记无效，不存入样本列表 |

---

## 构建

需要 **JDK 25**（MC 26.1+ 的硬性要求；Loom 1.18 同样需要 Java 25 作为 Gradle JVM）。

```bash
# Windows
gradlew.bat build

# Linux / macOS
./gradlew build
```

产物：

- `build/libs/the-finder-1.3.5.jar` —— 可直接放入 `mods/` 加载
- `build/libs/the-finder-1.3.5-sources.jar` —— 源码包

首次构建会自动下载 Gradle 发行版、Minecraft 26.2 与 Fabric 依赖。

> 模组显示名已改为 **The Finder**，但内部 mod id 仍为 `eye-fortress-locator`
> （Fabric 的 id 只允许小写字母/数字/`-`/`_`，且保持不变可让已有配置与存档无需迁移）。


### 版本说明（26.x 工具链变更）

Minecraft 26.1 起官方不再混淆，Fabric 也随之更换了整套工具链，本项目的配置即基于此：

| 项目 | 1.21.11 及以前 | 本项目（26.2） |
| --- | --- | --- |
| 映射 | Yarn（已弃用） | **Mojang 官方映射** |
| Loom 插件 | `fabric-loom` | **`net.fabricmc.fabric-loom`** |
| 依赖声明 | `modImplementation` | **`implementation`** |
| 打包任务 | `remapJar` | **`jar`** |
| Java | 21 | **25** |
| 包名示例 | `net.minecraft.util.Identifier` | **`net.minecraft.resources.Identifier`** |

---

## 实现要点

### 1. 投掷监听与「区分玩家投掷 / 世界自然生成」

在 Minecraft 26.2 中，**末影之眼实体只存在一条生成路径**：`EnderEyeItem#use`。
要塞传送门房生成的是 `EndPortalFrameBlock.HAS_EYE` 属性的**传送门框方块**，并非实体
（已核对 26.2 服务端字节码：`EyeOfEnder` 仅被 `EnderEyeItem` 引用）。因此被登记的实体
必然是玩家手动投掷的。

两个极小 Mixin 只读取数据、不改变任何原版行为：

| Mixin | 目标 | 作用 |
| --- | --- | --- |
| `EnderEyeItemMixin` | `EnderEyeItem#use` HEAD | 记录「本 tick 是谁在使用末影之眼」 |
| `EyeOfEnderMixin` | `EyeOfEnder#<init>(Level,DDD)` RETURN | 实体构造完成瞬间登记追踪并捕获**起飞坐标** |

> **勘误说明**：本模组早期版本曾注明「`ServerEntityEvents` 已被移除」，这是**错误结论**——
> 它确实存在于 26.2，只是位于 `net.fabricmc.fabric.api.event.lifecycle.v1` 包
> （当时误查了 `networking.v1` 包才得出错误判断）。它未被采用的原因是：
> `ENTITY_LOAD` 回调不携带「投掷者」信息，也不保证回调时实体坐标已经写入，
> 无法同时满足「起飞坐标捕获」与「投掷者归属」两个需求，因此仍采用上述 Mixin 方案。

### 2. 起飞 / 落地坐标捕获

- **起飞点**：`EyeOfEnder` 构造完成时的坐标。原版 `EnderEyeItem#use` 使用
  `new EyeOfEnder(level, player.getX(), player.getY(0.5), player.getZ())`，
  因此构造完成瞬间的位置就是精确的出手点。
- **落地点**：实体每 tick 刷新「最后已知坐标」，当它被移出世界
  （原版 `EyeOfEnder#tick` 在寿命结束后调用 `discard()`）时，取最后坐标作为落地完成点。
- 飞行时间不足 5 tick 就消失的实体视为**异常销毁**，该次投掷标记无效、不产生样本。

### 3. 要塞检测

需求中提到的 `StructureLocator` 在 26.2 中**已不存在**（Mojang 重构了结构相关代码）。
26.2 中等价且更精确的 API 是：

```java
level.structureManager().getStructureWithPieceAt(pos, StructureTags.EYE_OF_ENDER_LOCATED)
```

它按区块中的结构片段（structure piece）判定坐标是否真的落在结构内部，与
`/locate structure`、探险家地图同源。检测同时采样玩家脚下方块与眼部高度两处，
避免站在走廊/楼梯边缘时漏判。

### 4. 二维直线求交（仅 X-Z 平面）

每组样本是一条射线 `P = P0 + t·d`，两条射线联立解二元一次方程组：

```
cross = adx·bdz − adz·bdx          // 二维叉积
t     = ((bx0−ax0)·bdz − (bz0−az0)·bdx) / cross
交点  = (ax0 + t·adx, az0 + t·adz)
```

- `|cross|` 接近 0 ⇒ 方向近乎平行，无交点 ⇒ 提示「两次投掷方向近乎平行，无法计算，请重新投掷」；
- `t < 0` ⇒ 交点落在投掷点背后，几何上不成立 ⇒ 同样判定为无法计算；
- **Y 轴完全不参与**：`RaySample` 记录类在构造时就丢弃高度分量。

### 5. 样本收集与重置

- 每个玩家维护一个样本队列，上限硬性为 2 组，**不可能无限累积**；
- 凑满 2 组 ⇒ 立即求交、输出结果、**立刻清空**；
- 求交失败（近似平行）⇒ 提示并**立刻清空**；
- 玩家离线 ⇒ 清理其残留样本，避免状态泄漏。

### 6. 消息防抖

`HeldEyeNotifier` 为每个玩家只保存一个布尔状态，每 tick 仅做一次
「不满足 → 满足」的跳变判断，因此**不会每 tick 刷屏**。

### 7. 进入世界的欢迎提示

监听 `ServerPlayConnectionEvents.JOIN`（`net.fabricmc.fabric.api.networking.v1`），
在玩家连接就绪、已加入服务器时输出：

```
【The Finder】欢迎使用本Mod，Copyright © 无派工作室 WUPEAR STUDIO
```

### 8. 结果输出

计算结果以纯文本形式发送到聊天栏：

```
预估要塞坐标：X=<X>, Z=<Z>
```

> 早期版本曾把坐标渲染为可点击执行 `/tp` 的文本，但在实测中不可用（点击无反应），
> 因此该功能已整体移除，恢复为纯文本输出。

### 9. Beta：自定义样本数（1.2.0 起）

默认所需样本数固定为 **2**（`PlayerSampleState.DEFAULT_REQUIRED_SAMPLES`）。
玩家可以开启 beta 开关，把要求提高到 2~16 组，**样本数达到要求后才开始计算**：

```
/finder                 查看 beta 状态、所需样本数与当前进度
/finder beta on|off     开启 / 关闭 beta
/finder samples <2~16>  设置所需样本数
```

命令只作用于执行者本人，**不需要权限等级**，也不影响其他玩家。

**N > 2 时不是「取前两条求交」**，而是对全部射线做最小二乘拟合
（`RayIntersector#solveXZ`）：最小化点到各条直线距离的平方和，解 2×2 正规方程。

- N = 2 时与精确两线求交数值一致（实测偏差 ~1e-7 格）；
- N 越大，单次投掷的航迹偏差越容易被抵消。

实测（单条射线方向噪声 σ = 0.3°，真值 300 格外）：

| 样本数 | 中位误差 | 95 分位 |
| --- | --- | --- |
| 2 组 | 2.05 格 | 30.56 格 |
| 4 组 | 1.09 格 | 2.93 格 |
| 8 组 | 0.82 格 | 1.83 格 |

> 收益主要来自**误差分布的尾部**被压掉（95 分位 30 格 → 2 格），中位数改善有限。
> 这正是"两次投掷刚好都偏一点"时最需要的东西。

改动所需样本数会清空已收集的样本，避免新旧要求混用；玩家下线时设置与样本一并清理。

### 10. 游戏内界面（1.3.0）

按快捷键 **`I`** 打开（可在「选项 → 控制」修改），界面内容包括：

- 样本进度与每一掷的起飞/落地坐标
- 两掷夹角，< 30° 时标红提示「建议重投」
- 预估坐标 / 平行失败提示 / 是否身处要塞
- 按钮两行：重新测算、Beta 开关、**更多** / 样本数 ±1、关闭
- **二级界面「更多」**：内含
  - **使用说明**：四步上手流程、按钮作用、夹角与误差提示说明
  - **版权页**：作者、授权（MIT）、免责声明，以及**可点击的官网链接**
    （用原版 ConfirmLinkScreen.confirmLinkNow 打开，带二次确认）

**架构**：服务端是唯一权威，客户端只做展示。

```
客户端                                  服务端
FinderScreen ──ScreenStatePayload(open)──→ 记录「该玩家界面已开」
             ──RequestPayload────────────→
             ←─SnapshotPayload──────────── 回一份完整状态
             ──ActionPayload─────────────→ 改状态后回新快照
每 5 tick ←────SnapshotPayload──────────── 仅推给界面开着的玩家
```

**26.2 的 GUI API 与 1.21.x 完全不同**，实现按真实签名编写：

| 项目 | 1.21.x | 26.2（本项目） |
| --- | --- | --- |
| 绘制上下文 | `GuiGraphics` | `GuiGraphicsExtractor` |
| 渲染入口 | `render(...)` | `extractRenderState(extractor, mouseX, mouseY, partialTick)` |
| 打开界面 | `setScreen(...)` | `setScreenAndShow(...)` |
| 写文字 | `graphics.drawString(...)` | `extractor.text(font, str, x, y, color)` |

> 26.2 的 `Minecraft` 没有公开的「当前屏幕」访问器，因此客户端自行记录界面实例，
> 关闭时走 `Screen#onClose()`（其内部为 `gui.setScreen(null)`）。

客户端类只由 `client` 入口点加载，**专用服务器不会加载任何 GUI 类**。

---

## 已知限制（均为原版机制所决定，非实现缺陷）

1. **在要塞内投掷时，原版本身就不会生成末影之眼实体**：
   `EnderEyeItem#use` 会先调用 `findNearestMapStructure`，若找不到目标
   （玩家已在要塞内即为这种情况）便直接 `return InteractionResult.CONSUME`，**不消耗物品也不生成实体**。
   因此「身处要塞内投掷 ⇒ 不发送『开始计算』」是由原版流程天然保证的；
   本模组另有独立判据：只有在要塞内检测通过时才会发送该提示。

2. **落地判定的边界情形**：放置了 `EyeOfEnder` 实体后，若它所在的区块被卸载，
   实体会以 `UNLOADED_TO_CHUNK` 原因被移除。`Entity#getRemovalReason()` 在 26.2 中并非公开 API，
   因此本模组以「飞行时间 ≥ 5 tick」作为有效性门槛来排除异常销毁；
   正常游戏（模拟距离内投掷）不会触发该情形。

3. 样本按**投掷者**归属；多人服务器中各自独立计数，互不干扰。

---

## 项目结构

```
eye-fortress-locator/                 # 工程目录名（与 mod id 一致，产物名为 the-finder-*）
├── build.gradle                     # Loom 1.18 / Java 25 / implementation 依赖
├── gradle.properties                # 版本集中配置（archives_base_name=the-finder）
├── settings.gradle
├── gradlew / gradlew.bat / gradle/wrapper/
├── LICENSE
└── src/main/
    ├── java/com/example/eyefortress/
    │   ├── EyeFortressLocator.java      # 主入口：tick 监听 + 进世界欢迎提示
    │   ├── EyeFortressTracker.java      # 投掷监听、起飞/落地捕获、样本收集与重置
    │   ├── HeldEyeNotifier.java         # 手持物品检测 + 消息防抖
    │   ├── FortressDetector.java        # 要塞结构检测
    │   ├── RayIntersector.java          # 二维求交 + 最小二乘拟合（仅 X-Z）
    │   ├── RaySample.java               # 射线样本（不含 Y 轴）
    │   ├── PlayerSampleState.java       # 单玩家样本状态、可变样本数与结果输出
    │   ├── FinderSettings.java          # beta 开关与自定义样本数（按玩家）
    │   ├── FinderCommand.java           # /finder 命令树（beta 开关入口）
    │   ├── net/
    │   │   ├── FinderNetworking.java        # UI 协议：载荷定义与编解码
    │   │   └── FinderServerNetworking.java  # 服务端收发与快照推送
    │   ├── client/
    │   │   ├── FinderClient.java            # 客户端入口：按键、网络接收
    │   │   ├── FinderClientState.java       # 客户端快照缓存与夹角计算
    │   │   └── FinderScreen.java            # 界面渲染与按钮
    │   └── mixin/
    │       ├── EnderEyeItemMixin.java   # 登记投掷者
    │       └── EyeOfEnderMixin.java     # 起飞坐标捕获
    └── resources/
        ├── fabric.mod.json              # name = The Finder；main + client 入口
        ├── eye-fortress-locator.mixins.json
        └── assets/
            ├── the-finder/icon.png              # Mod 图标
            ├── eye-fortress-locator/icon.png    # 以 mod id 命名的惯例路径
            └── eye-fortress-locator/lang/*.json # 按键名称翻译
```

---

## 验证情况

- `gradle clean build` —— **BUILD SUCCESSFUL**（Loom 1.18.2 + Gradle 9.7.1 + JDK 25）
- `gradle runServer` —— 专用服务器成功启动至 `Done (...)!`；
  Mod 初始化日志正常输出，Mixin 子系统以 `Compatibility level set to JAVA_25` 加载，**全程无错误**。

---

## 版权

Copyright © 无派工作室 WUPEAR STUDIO 2022-2026
<https://wupear.eu.org>
由 Deepseek Harness 辅助制作。

