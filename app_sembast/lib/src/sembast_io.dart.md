# sembast_io.dart 代码说明

## 概述

`sembast_io.dart` 文件提供了一个用于在 IO 平台（Linux 和 Windows）上配置 Sembast 数据库工厂的实用函数。该函数主要用于创建基于 Sqflite 的数据库工厂实例。

## 导入说明

```dart 1:3:app_sembast/lib/src/sembast_io.dart
import 'package:sembast_sqflite/sembast_sqflite.dart';
import 'package:tekartik_app_flutter_sembast/sembast.dart';
import 'package:tekartik_app_flutter_sqflite/sqflite.dart' as sqflite;
```

- `sembast_sqflite`：提供将 Sembast 数据库操作桥接到 Sqflite 的功能
- `tekartik_app_flutter_sembast`：应用级别的 Sembast 工具包
- `tekartik_app_flutter_sqflite`：应用级别的 Sqflite 工具包，使用 `sqflite` 别名避免命名冲突

## 核心函数：getDatabaseFactory

```dart 8:11:app_sembast/lib/src/sembast_io.dart
DatabaseFactory getDatabaseFactory({String? packageName, String? rootPath}) =>
    getDatabaseFactorySqflite(
      sqflite.getDatabaseFactory(packageName: packageName, rootPath: rootPath),
    );
```

### 函数签名

```dart
DatabaseFactory getDatabaseFactory({String? packageName, String? rootPath})
```

- **返回值**：`DatabaseFactory` - Sembast 数据库工厂实例
- **参数**：
  - `packageName`：可选的应用包名，用于确定数据存储位置
  - `rootPath`：可选的根路径，如果为 null 则使用应用数据目录

### 函数逻辑

该函数通过以下步骤创建数据库工厂：

1. 调用 `sqflite.getDatabaseFactory()` 获取底层的 Sqflite 数据库工厂
2. 将 Sqflite 工厂传递给 `getDatabaseFactorySqflite()` 函数
3. 返回包装后的 Sembast 数据库工厂

### 平台特性

函数注释中提到：

```dart 5:7:app_sembast/lib/src/sembast_io.dart
/// Use app data on linux and windows if rootPath is null
///
/// Throw if no path defined
```

- 在 Linux 和 Windows 平台上，如果 `rootPath` 为 null，会自动使用应用数据目录
- 如果没有定义路径，会抛出异常

## 使用场景

该函数主要用于：

1. **Flutter 桌面应用**：在 Linux 和 Windows 平台上提供持久化存储
2. **混合应用开发**：需要同时支持移动端和桌面端的数据库操作
3. **数据持久化**：为应用提供可靠的本地数据存储解决方案

## 架构优势

通过这种设计，开发者可以：

- 使用统一的 Sembast API 进行数据库操作
- 底层自动选择合适的存储引擎（Sqflite）
- 无需关心平台特定的存储路径处理
- 获得更好的跨平台兼容性

## 示例用法

```dart
// 获取数据库工厂
final factory = getDatabaseFactory(packageName: 'com.example.myapp');

// 打开数据库
final db = await factory.openDatabase('my_database.db');

// 执行数据库操作
await db.put({'name': 'example', 'value': 42}, 'items');
```
