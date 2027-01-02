# vivo 系统手势防误触（容器横屏全屏开关）

vivo / iQOO 的 **手势防误触**（OriginOS 5/6 里也叫“横屏界面两次滑动确认”，设置说明为“某些场景下（如全屏游戏、视频），手势滑动二次才生效”）由系统 **`com.vivo.upslide`** 实现，不是由应用自己判断，也不是看应用是否声明为游戏。

## 开关

位置：Droidmony 的 **设置** 页 → 画中画开关下方 → **横屏运行容器（手势防误触）**。
开关下方有一行 **完整使用方法**，默认折叠；点击该行展开四步教程，再点一次收起。

- 设置键：`screen.landscape`，应用级设置（`Store.app`，保存在 `filesDir/devices/app`）。
- 默认值：`0`（关闭）；打开后容器锁定为横屏全屏。
- 开启：容器画面 Activity `.Main` 在 `onCreate` 和 `onResume` 时请求
  `SCREEN_ORIENTATION_LANDSCAPE`（锁定横屏），窗口始终是横屏全屏（设备横放或竖放、系统是否锁定竖屏都一样），
  不会随着手机的左右晃动在横屏与反向横屏之间翻转。
  vivo 系统会把容器当作横屏全屏场景，自动启用系统级手势防误触。
  守卫只作用于手机自身的默认显示器（`displayId == Display.DEFAULT_DISPLAY`）；在外部显示器上不启用，
  该窗口保持原有的方向逻辑。
- 关闭：恢复 `Main` 原有的方向逻辑——手机容器跟随系统方向；平板、PC 容器按各自原有的规则调整方向。
  真正的 PC 容器（`pc && !pad`）始终保留原有的 `SENSOR_LANDSCAPE`；平板（`pad`）在守卫开启时与手机一样锁定 `LANDSCAPE`。
- 开关在回到容器时生效：`Main` 每次 `onResume` 都重新读取该应用设置，所以在 Droidmony 设置页切换开关、
  再返回容器即可看到方向变化，无需重启容器。

## 完整使用方法

设置页里折叠显示的教程内容：

由于 vivo 系统的防误触不支持竖屏，因此制作了此功能；其他机型的效果请自行测试。

1. 开启系统手势防误触（默认已开启）
   设置 → 系统导航 → 手势防误触
2. 将 Droidmony 添加到游戏魔盒
   设置 → 游戏魔盒 → 支持游戏 → 其他 → 勾选“Droidmony”
3. 开启游戏魔盒中的防误触
   设置 → 游戏魔盒 → 屏幕防误触 → 勾选“缩短导航手势触发”和“缩短状态栏触发区域”
4. 关闭游戏魔盒的侧滑侧边栏
   设置 → 游戏魔盒 → 侧滑呼出 → 关闭

说明：

- 第 1 步是系统手势防误触：横屏时，需要连续两次从底部上滑，才会返回桌面。
- 第 2～4 步是 vivo、iQOO 机型的游戏魔盒进阶防误触。
- 两种防误触相互独立，可同时开启（效果叠加），也可单独开启。

> 第 1 步是系统级“手势防误触”；第 2～4 步是 vivo、iQOO 机型游戏魔盒中的进阶防误触。两种防误触
> 彼此独立，可以同时开启（效果叠加），也可以只开启其中一种。此前的隔离测试表明，系统“再次滑动响应”
> 本身只依赖横屏全屏与系统手势防误触开关，不依赖游戏魔盒；游戏魔盒的第 2～4 步是实际使用中的附加设置，
> 按上述四步操作即可。

## 实测结论（vivo PA2455，Android 16 / Funtouch 16.0）

- 系统组件：`com.vivo.upslide` 的 `FullScreenConfigManager`（`D()`）与 `FullScreenDoubleSlideActivity`。
- 生效条件：Android 窗口处于**横屏旋转**、**状态栏/系统栏隐藏的全屏界面**且 `Settings.System.vivo_fullscreen_flag=1`；同时
  「设置 → 系统管理与升级 → 系统导航 → 手势防误触」总开关及其应用列表中的 Droidmony 开关已打开
  （本机两项默认都是开启的）。
- 生效时的系统行为：第一次导航上滑只弹出系统提示“**再次滑动响应**”（`vivo_upslide_dslide_to_response`），
  Home/导航动作不执行；3 秒内第二次上滑才由 SystemUI 执行回桌面。3 秒内没有第二次滑动则恢复原状。
- 与游戏魔盒（`com.vivo.gamecube`，`is_game_mode` / `current_game_package`）**无关**：在游戏魔盒的
  「支持游戏」里把 Droidmony 关掉（`is_game_mode=0`）后，横屏全屏下系统仍会弹出“再次滑动响应”。
  同样，清单里声明 `appCategory=game` / `isGame` / Game Mode 并不会让 vivo 打开这个功能。
- 真正缺少的条件是**横屏全屏**：竖屏全屏时 vivo 不会认为这是“横屏全屏游戏/视频”场景，`vivo_fullscreen_flag` 也不会变为 1。

## 实现

- `shared/src/commonMain/kotlin/Settings.kt`：新增应用级设置 `LANDSCAPE_GUARD = "screen.landscape"`，默认值 `"0"`。
- `app/src/main/kotlin/moe/n4tsu/ash/ui/SettingsPage.kt`：设置页新增开关和可折叠的“完整使用方法”行；开关写入
  `Store.app(c, Settings.LANDSCAPE_GUARD, "1"/"0")`；教程内容来自 `landscape_guard_howto`（6 种语言资源）。
- `app/src/main/java/moe/n4tsu/ash/Main.java`：
  - 新增 `wideGuard` 字段；`wantsWideGuard()` 同时检查应用开关和当前显示器是否为默认内屏
    （`getDisplay().getDisplayId() == Display.DEFAULT_DISPLAY`），在外部显示器上返回 `false`；
  - `computer()` 为 `pc && !pad`，只匹配真正的 PC 容器（`pc` 本身包含平板）；PC 容器保留原有的
    `SENSOR_LANDSCAPE`，手机和平板在守卫开启时一律请求 `SCREEN_ORIENTATION_LANDSCAPE`（锁定横屏）；
  - `guarded()`（`wideGuard && !computer()`）表示守卫在当前窗口生效；`onCreate` 和 `onResume` 的
    `applyWideGuard()` 都据此选择方向，开关或显示器变化时立即切换；
  - `turns(boolean, boolean)` 只在平板路径调用，守卫开启时请求锁定横屏，不再包含 `pc` 分支；
    `turns()` 与 `folding()` 的 lying 路径同样在 `guarded()` 为真时请求锁定横屏，否则恢复原逻辑。
- `app/src/main/AndroidManifest.xml`：本 PR 不再修改。上游 #413 已在 `.Main` 内声明 Android 16 的豁免
  `<property android:name="android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY" android:value="true"/>`，
  原先本分支添加的同一 `<property>` 已删除，避免重复。

> `PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` 是 Android 16（API 36）的必需豁免：targetSdk 36 的
> 应用在平板（最小宽度 ≥ 600dp）上默认会被系统忽略 `screenOrientation` 和 `setRequestedOrientation()`；
> `.Main` 依赖上游已声明的该 `<property>`，`setRequestedOrientation(LANDSCAPE)` 才能生效。
> 参考 Android 开发者文档 “App orientation, aspect ratio, and resizability” 的 opt-out 说明。

## 前提与取舍

- 系统侧的「设置 → 系统管理与升级 → 系统导航 → 手势防误触」及其中 Droidmony 的应用开关需要开启；
  这是系统设置，应用无法自动修改（Droidmony 无 `WRITE_SECURE_SETTINGS`/系统权限）。本机默认已开。
- 该 vivo 功能本身只在横屏生效。开关开启时容器固定为横屏：横持设备使用容器时画面正常；若竖持平板，
  容器窗口仍是横屏，HarmonyOS 画面会侧向显示。需要竖屏使用容器时，可在设置页关闭本开关。
- 在外部显示器上守卫不启用（见上），以保证与 #438 等外接显示器模式兼容。
- 该功能由 vivo 系统实现，不同 OriginOS/Funtouch 版本、机型上的行为可能不同；本次结论基于
  PA2455 与 V2254A / Funtouch 16.0 的实测。

## 验证状态

- vivo 系统“横屏全屏时触发手势防误触（再次滑动响应）”的机制与行为，已在 PA2455 / Funtouch 16.0 上
  实测（见上述“实测结论”）。
- 在 vivo PA2455 / Android 16 / Funtouch 16.0 上，用本分支的本地构建实测：系统锁定竖屏
  （`accelerometer_rotation=0`、`user_rotation=0`）时，默认关闭的开关使容器保持竖屏（`ROTATION_0`）；
  在设置页打开开关并返回容器后，容器变为横屏全屏（`ROTATION_90`，`vivo_fullscreen_flag=1`）；
  底部单次上滑时系统提示“再次滑动响应”，前台仍停留在容器内。关闭开关后容器恢复竖屏。
- 该测试构建的 runtime/native 由当前源码编译；折叠教程的展开/收起未单独在真机上测试。
- 横屏锁定修复（versionCode 182）在 vivo V2254A / Android 16 / Funtouch 16.0 上实测（本地构建，标准版）：
  开启开关且容器在前台时，修复前 `dumpsys window` 的 `mLastOrientation=6`（`SCREEN_ORIENTATION_SENSOR_LANDSCAPE`）；
  修复后为 `mLastOrientation=0`（`SCREEN_ORIENTATION_LANDSCAPE`），系统仍锁定竖屏
  （`accelerometer_rotation=0`、`user_rotation=0`）时容器保持 `ROTATION_90`、窗口 3200×1440、
  `vivo_fullscreen_flag=1`。物理左右晃动未在远程测试中模拟，但系统已不再把该窗口当作传感器横屏。
- review 修复后的 versionCode 206（基于上游 0771bf1，本地构建标准版）在 vivo V2254A / Android 16 / Funtouch 16.0 上实测：
  开关开启时容器横屏全屏，`mLastOrientation=0`（`SCREEN_ORIENTATION_LANDSCAPE`）、`ROTATION_90`、窗口 3200×1440、
  `vivo_fullscreen_flag=1`；系统锁定竖屏（`accelerometer_rotation=0`、`user_rotation=0`）时关闭开关并返回容器，
  `mLastOrientation=-1`（恢复原方向逻辑）、`ROTATION_0`、窗口 1440×3200（竖屏）；重新打开开关恢复
  `mLastOrientation=0`、`ROTATION_90`。测试后系统旋转已还原为 `accelerometer_rotation=0`、`user_rotation=1`。
- 平板 PA2455（vivo Pad 3）/ Android 16 / Funtouch 16.0 上实测（同版 206）：
  - 创建 MatePad Edge 容器并在外接 HDMI 2560×1440 屏幕下运行：Android 识别到 `HDMI 屏幕`（`displayId=4`、
    EXTERNAL、HWC display 1）；Droidmony 在 `displayId=4` 上创建了可见的 `PRESENTATION` 窗口（2560×1440），
    外接屏截图显示完整的 HarmonyOS 桌面，内置屏同时显示 HarmonyOS 桌面。
  - 平板守卫：开关关闭（原状态）时 `mLastOrientation=6`（`SCREEN_ORIENTATION_SENSOR_LANDSCAPE`）；打开开关后为
    `mLastOrientation=0`（`SCREEN_ORIENTATION_LANDSCAPE`）、内置屏 `ROTATION_90`；外接屏的 PRESENTATION 窗口与
    画面保持正常。测试后已把开关恢复为关闭，`mLastOrientation` 回到 6；系统旋转保持
    `accelerometer_rotation=0`、`user_rotation=1`。
  - 尚未在真机上验证：PC 容器路径、`Main` 直接在外部显示器上运行的情况（#438 尚未合并）、物理左右晃动。
