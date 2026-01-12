# Sembast 数据库工厂封装

## 概述

这个文件是 `app_sembast` 包的主要入口文件，为 Flutter 应用提供统一的 Sembast 数据库工厂接口。Sembast 是一个 NoSQL 数据库，支持内存和文件存储，主要用于 Flutter 应用的本地数据存储。

## 依赖导入

```dart 1:3:app_sembast/lib/sembast.dart
import 'package:sembast/sembast.dart';
import 'package:sembast/sembast_memory.dart' as sembast_memory;

import 'src/sembast.dart' as src;
```

- `sembast`：核心数据库包，提供数据库操作接口
- `sembast_memory`：内存数据库实现，用于测试或临时存储
- `src/sembast.dart`：内部实现模块，封装平台相关的工厂逻辑

## 导出声明

```dart 6:6:app_sembast/lib/sembast.dart
export 'package:sembast/sembast.dart';
```

将 Sembast 的所有公共 API 导出，方便用户直接使用数据库相关类和方法。

## 内存数据库工厂

```dart 8:10:app_sembast/lib/sembast.dart
/// In memory factory.
DatabaseFactory get databaseFactoryMemory =>
    sembast_memory.databaseFactoryMemoryFs;
```

### 功能说明

- 提供内存数据库工厂 `databaseFactoryMemory`
- 返回 `databaseFactoryMemoryFs`，这是一个基于内存文件系统的工厂
- 所有数据存储在内存中，应用重启后数据丢失

### 使用场景

- 单元测试：创建临时数据库进行测试
- 缓存数据：存储临时或非持久化数据
- 开发调试：在开发阶段快速验证功能

### 示例用法

```dart
import 'package:app_sembast/sembast.dart';

final db = await databaseFactoryMemory.openDatabase('test.db');
```

## 跨平台数据库工厂

```dart 12:20:app_sembast/lib/sembast.dart
/// For all flutter app (including linux and windows).
///
/// For mobile/MacOS, sqflite is used, no parameter are needed,
///
/// On linux and windows, specify a package name or root path
///
/// On the web the parameters are ignored.
DatabaseFactory getDatabaseFactory({String? packageName, String? rootPath}) =>
    src.getDatabaseFactory(packageName: packageName, rootPath: rootPath);
```

### 功能说明

`getDatabaseFactory` 方法根据运行平台自动选择合适的数据库实现：

- **移动平台 (iOS/Android)**：使用 SQLite 作为后端存储，无需额外参数
- **桌面平台 (Linux/Windows)**：需要指定包名或根路径来确定数据存储位置
- **Web 平台**：参数被忽略，使用 IndexedDB 作为存储后端

### 参数说明

- `packageName`：应用包名，用于桌面平台确定数据目录
- `rootPath`：自定义根路径，优先级高于包名

### 平台适配逻辑

该方法内部调用 `src.getDatabaseFactory()`，根据平台自动选择实现：

- 移动端：使用 `sembast_sqflite`
- 桌面端：使用 `sembast_sqflite_ffi`
- Web端：使用 `sembast_web`

### 使用示例

```dart
import 'package:app_sembast/sembast.dart';

// 移动端使用（无需参数）
final factory = getDatabaseFactory();

// 桌面端使用（指定包名）
final factory = getDatabaseFactory(packageName: 'com.example.myapp');

// 自定义路径
final factory = getDatabaseFactory(rootPath: '/custom/path');
```

## 设计优势

### 统一接口

通过封装不同的平台实现，提供统一的 `DatabaseFactory` 接口，开发者无需关心底层实现细节。

### 自动适配

根据运行平台自动选择最优的存储后端：

- SQLite 在移动端有更好的性能和稳定性
- IndexedDB 是 Web 平台的标准选择
- 文件系统存储适合桌面应用

### 灵活配置

支持通过参数自定义存储位置，满足不同应用的需求。

## 完整使用流程

```dart
import 'package:app_sembast/sembast.dart';

// 1. 获取数据库工厂
final factory = getDatabaseFactory();

// 2. 打开数据库
final db = await factory.openDatabase('my_app.db');

// 3. 获取存储
final store = intMapStoreFactory.store('my_store');

// 4. 执行数据库操作
await store.add(db, {'name': 'example', 'value': 42});

// 5. 关闭数据库
await db.close();
```

## 注意事项

- 内存数据库数据不会持久化，适合测试场景
- 桌面平台需要适当的权限来访问文件系统
- Web 平台数据存储在浏览器本地，可能被用户清除
- 建议在应用初始化时创建工厂实例，避免重复创建
