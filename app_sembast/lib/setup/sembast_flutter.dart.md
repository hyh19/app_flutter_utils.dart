# sembast_flutter.dart 代码详解

## 文件概述

这是一个 Flutter 项目中用于初始化 Sembast 数据库工厂的设置文件。该文件提供了一个已弃用的便捷方法来配置跨平台数据库访问，为不同平台（iOS、Android、桌面、Web）提供统一的数据库工厂接口。

## 导入和导出

```dart 1:1:app_sembast/lib/setup/sembast_flutter.dart
import 'package:tekartik_app_flutter_sembast/sembast.dart';
```

文件首先导入 `tekartik_app_flutter_sembast` 包，这个包是 Sembast 在 Flutter 环境下的专用实现。

```dart 3:3:app_sembast/lib/setup/sembast_flutter.dart
export 'package:sembast/sembast.dart';
```

然后导出核心的 Sembast 包，使得使用这个文件的代码可以直接访问 Sembast 的所有 API。

## 主要函数：initDatabaseFactory

```dart 14:17:app_sembast/lib/setup/sembast_flutter.dart
@Deprecated('User getDatabaseFactory instead')
Future<DatabaseFactory> initDatabaseFactory({String? packageName}) async {
  return getDatabaseFactory(packageName: packageName);
}
```

### 函数签名

- **返回类型**：`Future<DatabaseFactory>`
- **参数**：`{String? packageName}` - 可选的包名参数，仅在桌面平台需要
- **异步函数**：返回 Future，因为数据库工厂初始化可能涉及异步操作

### 弃用说明

函数使用了 `@Deprecated` 注解，建议用户改用 `getDatabaseFactory` 方法。这表明这是一个过渡性的 API，可能在未来版本中被移除。

### 功能说明

这个函数是一个"有主见的工厂"（opinionated factory），它为 Flutter 应用提供自动配置的数据库工厂：

#### 平台支持

- **iOS/Android**：使用 `getApplicationDocumentsDirectory()` 支持的平台，在应用目录下的 `/db` 子目录
- **桌面平台**：在应用数据目录下的 `/<package_name>/db` 子目录
- **Web**：使用 IndexedDB 数据库

#### packageName 参数

- 在桌面平台需要指定包名来创建正确的目录结构
- 在移动和 Web 平台可以为 null

### 使用建议

虽然这个函数已被弃用，但它展示了 Sembast 在 Flutter 中的典型使用模式。建议的替代方案是直接使用 `getDatabaseFactory()`：

```dart
import 'package:tekartik_app_flutter_sembast/sembast.dart';

// 推荐的新用法
final factory = await getDatabaseFactory(packageName: 'com.example.app');
```

## 设计理念

这个设置文件体现了 Flutter 插件的常见模式：

1. **封装平台差异**：隐藏不同平台的具体实现细节
2. **提供默认配置**：自动选择合适的存储位置和数据库类型
3. **保持简单性**：只需一个函数调用即可完成配置

## 相关概念

- **Sembast**：NoSQL 数据库，支持键值存储和文档存储
- **DatabaseFactory**：数据库工厂接口，用于创建和管理数据库实例
- **IndexedDB**：浏览器原生数据库 API，用于 Web 平台的数据库存储
- **应用文档目录**：各平台标准的应用数据存储位置

## 注意事项

1. **弃用状态**：该函数已被标记为弃用，应迁移到 `getDatabaseFactory`
2. **平台兼容性**：确保在所有目标平台上正确配置权限
3. **包名参数**：桌面应用需要正确的包名来避免数据冲突

这个文件虽然简单，但体现了跨平台 Flutter 应用在处理本地数据存储时的核心需求和设计思路。
