# 8.6 移动端

> 方向：从 Web 全栈延展到 iOS / Android / 跨平台 App。

---

## 一、技术路线对比

| 方案 | 语言 | 性能 | 生态 | 学习成本 |
|------|------|------|------|----------|
| **原生 Android** | Kotlin | 最高 | 官方 | 中 |
| **原生 iOS** | Swift | 最高 | 官方 | 中 |
| **Flutter** | Dart | 高 | 成熟 | 中 |
| **React Native** | TS | 中高（新架构提升）| 大 | 低（前端复用） |
| **Kotlin Multiplatform** | Kotlin | 高 | 发展中 | 中 |

### 选型建议
- **前端背景转移动**：RN / Flutter
- **性能要求极高 / 系统级**：原生
- **既有 Android 团队扩展 iOS**：KMP
- **快速跨平台**：Flutter（UI 一致性最强）

## 二、原生 Android（Kotlin）

### 现代栈
- **语言**：Kotlin + Coroutines + Flow
- **UI**：Jetpack Compose（声明式）
- **架构**：MVVM / MVI + Hilt（DI）
- **数据**：Room（SQLite）、DataStore、Retrofit、OkHttp
- **异步**：Coroutines + Flow
- **导航**：Navigation Compose
- **图片**：Coil / Glide

```kotlin
@Composable
fun UserScreen(vm: UserViewModel = hiltViewModel()) {
  val state by vm.state.collectAsState()
  when (state) {
    is Loading -> CircularProgressIndicator()
    is Success -> UserList(state.users)
    is Error   -> ErrorView(state.msg)
  }
}
```

### 重点
- 生命周期 + Scope（viewModelScope、lifecycleScope）
- 配置变更（屏幕旋转、深色模式）
- 后台任务（WorkManager）
- 权限（运行时申请）
- Material 3 设计

## 三、原生 iOS（Swift）

### 现代栈
- **语言**：Swift + Structured Concurrency（async/await）
- **UI**：SwiftUI（声明式）
- **架构**：MVVM / TCA
- **数据**：SwiftData / Core Data、URLSession
- **导航**：NavigationStack
- **图片**：Kingfisher / Nuke

```swift
struct UserView: View {
  @StateObject var vm = UserViewModel()
  var body: some View {
    List(vm.users) { user in Text(user.name) }
      .task { await vm.load() }
  }
}
```

### 重点
- Swift Concurrency（actor、Task、async let）
- Combine（响应式，逐渐被 async 替代）
- 生命周期 + SceneDelegate
- 推送（APNs）、后台任务
- App Store 审核规则（坑）

## 四、Flutter

### 核心
- **语言**：Dart（类似 TS + JVM）
- **UI**：Widget 树（Everything is a widget）
- **状态**：Provider / Riverpod / Bloc / GetX
- **网络**：Dio / http
- **本地存储**：shared_preferences / Hive / Drift
- **导航**：go_router

```dart
class UserPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final users = ref.watch(usersProvider);
    return users.when(
      data: (list) => UserList(list),
      loading: () => CircularProgressIndicator(),
      error: (e, _) => Text('$e'),
    );
  }
}
```

### 重点
- 热重载开发体验极佳
- 渲染引擎自绘，跨平台一致
- 性能：避免不必要 rebuild，用 `const`
- 平台差异：Cupertino（iOS）/ Material（Android）
- 原生能力：method channel

## 五、React Native

### 现代栈
- **语言**：TypeScript
- **框架**：Expo（强烈推荐新项目）
- **状态**：Redux Toolkit / Zustand / Jotai
- **导航**：React Navigation
- **UI**：Tamagui / NativeWind / gluestack
- **数据**：TanStack Query

### 优势
- 前端技术栈直接复用
- Expo 免原生开发环境
- 新架构（Fabric + TurboModules + JSI）性能大幅提升

### 注意
- 原生模块生态不及 Flutter
- 平台差异调试麻烦
- 包体积比 Flutter 大

## 六、跨平台共通架构

```
┌──────────────────────┐
│  UI（声明式）         │
├──────────────────────┤
│  ViewModel / Bloc     │  状态 + 派发
├──────────────────────┤
│  UseCase              │  业务用例
├──────────────────────┤
│  Repository           │  数据源抽象
├──────────────────────┤
│  Remote / Local       │  API / DB
└──────────────────────┘
```

原则：
- UI 只展示，不含业务
- Repository 是替换点（可 mock 测试）
- 状态单一来源（SSOT）

## 七、通用关键话题

### 网络
- 统一封装 + 拦截器
- 请求取消（页面销毁）
- 离线缓存（Cache-First / Stale-While-Revalidate）

### 存储安全
- iOS Keychain / Android Keystore
- Flutter：`flutter_secure_storage`
- **禁止**明文存 token

### 性能
- 列表：虚拟化（LazyColumn / ListView.builder / FlatList）
- 图片：缓存 + 缩略 + WebP
- 避免主线程 IO
- 启动优化（冷启动 <2s）

### 适配
- 屏幕尺寸 / 密度 / 刘海 / 折叠屏
- 深色模式
- 横竖屏
- 动态字体

### 推送
- iOS：APNs + Firebase
- Android：FCM + 厂商推送（小米 / 华为 / OPPO / VIVO）
- 必须后端校验

### 灰度 + 热更
- A/B 平台（Firebase Remote Config）
- 动态配置 / 功能开关
- RN / Flutter 有限热更（JS / Dart 资源）

## 八、发布

### Android
- keystore 签名（妥善保管）
- AAB / APK
- Play Store / 国内应用市场
- 混淆（R8 / ProGuard）

### iOS
- 证书 + Provisioning Profile
- TestFlight 灰度
- App Store 审核（注意隐私清单）

### CI
- GitHub Actions + Fastlane
- 自动打包 + 上传 TestFlight / Play

## 九、学习路径建议

1. **先深一个**：选 Flutter / 原生 Kotlin / 原生 Swift 之一做完整项目
2. **再广**：看对端语言差异
3. **最后跨平台**：了解 RN / KMP 取舍

## 十、动手

1. 用 Flutter / RN 实现一个带登录 + 列表 + 详情的 App
2. 接入本地存储 + 网络缓存
3. 发到 TestFlight / 内测
4. 写一个原生模块（相机 / 位置）

---

← 返回 [阶段 8 README](./README.md)
