# Flutter Sembast 数据库包详解

## 核心概念概述

`tekartik_app_flutter_sembast` 是一个专为 Flutter 应用设计的数据库包，它提供了一种简化的 Sembast 数据库初始化方案，支持多个平台（移动端、桌面端和 Web）。这个包的核心价值在于通过数据库工厂的抽象层，实现了跨平台的统一接口，让开发者无需关心底层实现的差异。

### Sembast 是什么？

Sembast 是一个 NoSQL 数据库解决方案，专为 Dart 和 Flutter 设计。它提供了类似键值存储的 API，但支持更复杂的查询和数据结构。不同于传统的 SQL 数据库，Sembast 使用文档存储模式，更接近于现代应用的 JSON 数据处理方式。

## 跨平台架构设计

这个包最核心的设计理念是在**数据库工厂层面进行抽象**，而不是在数据库操作层面。这样做的好处是：

- **统一的 API 接口**：无论在哪个平台，开发者都使用相同的代码
- **平台最优实现**：每个平台都使用该平台最适合的技术栈
- **透明的切换**：应用代码无需感知平台差异

### 平台实现映射

以下是不同平台使用的具体实现方案：

```mermaid
flowchart TD
    A["Flutter 应用"] --> B{"检测当前平台"}
    B -->|iOS/Android/MacOS| C["sembast_sqflite<br>+ sqflite<br>（SQLite 数据库）"]
    B -->|Desktop<br>Windows/Linux/MacOS| D["sembast_sqflite<br>+ sqflite_common_ffi<br>（SQLite FFI）"]
    B -->|Web| E["sembast_web<br>+ IndexedDB<br>（浏览器数据库）"]
    B -->|单元测试| F["databaseFactoryMemory<br>（内存数据库）"]
```

### 各平台实现详解

#### 移动端实现（iOS/Android/MacOS）

```dart
// 底层使用 sqflite（SQLite 数据库）
// 通过 sembast_sqflite 桥接
var factory = getDatabaseFactory(); // 返回 sembast_sqflite 工厂
```

**优势**：

- 原生 SQLite 性能优秀
- 支持复杂查询和事务
- 数据持久化到本地文件系统
- 移动端生态完善

#### 桌面端实现（Windows/Linux/MacOS）

```dart
// 使用 sqflite_common_ffi（SQLite FFI 版本）
// 通过 sembast_sqflite 桥接
var factory = getDatabaseFactory(); // 返回 sembast_sqflite 工厂
```

**特点**：

- 通过 FFI（Foreign Function Interface）调用原生 SQLite
- 避免了桌面端的兼容性问题
- 性能接近原生 SQLite

#### Web 端实现

```dart
// 使用 sembast_web + IndexedDB
// IndexedDB 是浏览器原生数据库 API
var factory = getDatabaseFactory(); // 返回 sembast_web 工厂
```

**优势**：

- 完全基于浏览器原生 API
- 无需额外依赖
- 支持异步操作
- 数据存储在浏览器本地

#### 单元测试实现

```dart
// 使用内存数据库实现
var factory = databaseFactoryMemory;
```

**优势**：

- 测试数据不会污染本地环境
- 测试速度快
- 完全隔离的测试环境

## 快速开始指南

### 1. 项目配置

在 `pubspec.yaml` 中添加依赖：

```yaml
dependencies:
  tekartik_app_flutter_sembast:
    git:
      url: https://github.com/tekartik/app_flutter_utils.dart
      path: app_sembast
    version: '>=0.1.0'
```

### 2. 基本使用模式

这个包推荐的**最佳实践**是数据库只打开一次，并在整个应用生命周期中保持打开状态：

```dart
import 'package:tekartik_app_flutter_sembast/sembast.dart';

Future<void> main() async {
  // 🏭 获取平台适配的数据库工厂
  // 这个方法会自动检测当前平台，返回最适合的工厂实例
  var factory = getDatabaseFactory();
  
  // 📁 创建数据存储引用
  // StoreRef 定义了键值对的类型，这里是 String -> String
  var store = StoreRef<String, String>.main();
  
  // 🔓 打开数据库
  // 'test.db' 是数据库文件名
  var db = await factory.openDatabase('test.db');
  
  // 💾 存储数据
  // 向数据库中存储一个键值对
  await store.record('key').put(db, 'value');
  
  // 注意：在 Flutter 应用中通常不需要关闭数据库
  // await db.close();
}
```

## 核心 API 详解

### getDatabaseFactory()

这是包的核心方法，它返回一个适合当前平台的 `DatabaseFactory` 实例。

**方法签名**：

```dart
DatabaseFactory getDatabaseFactory()
```

**返回值类型**：根据平台不同返回不同实现：

- 移动端：`SqfliteDatabaseFactory`
- Web 端：`SembastWebDatabaseFactory`
- 桌面端：`SqfliteDatabaseFactory`（FFI 版本）

### 数据库操作流程

```mermaid
sequenceDiagram
    participant App as Flutter 应用
    participant Factory as 数据库工厂
    participant DB as 数据库实例
    participant Store as 数据存储

    App->>Factory: getDatabaseFactory()
    Factory-->>App: 返回平台适配工厂
    App->>Factory: openDatabase('test.db')
    Factory-->>DB: 创建数据库实例
    App->>Store: 创建 StoreRef
    App->>Store: record('key').put(db, 'value')
    Store->>DB: 执行数据操作
    DB-->>Store: 操作结果
    Store-->>App: 返回结果
```

## 单元测试最佳实践

在单元测试中使用内存数据库是最佳选择：

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:tekartik_app_flutter_sembast/sembast.dart';

void main() {
  test('数据库基本操作测试', () async {
    // 🧠 使用内存数据库，完全隔离的测试环境
    var factory = databaseFactoryMemory;
    
    // 📖 打开测试数据库
    var db = await factory.openDatabase('test.db');
    
    // 🏪 创建数据存储
    var store = StoreRef<String, String>.main();
    
    // ✍️ 执行测试操作
    await store.record('test_key').put(db, 'test_value');
    
    // ✅ 验证结果
    var value = await store.record('test_key').get(db);
    expect(value, equals('test_value'));
    
    // 🔒 清理资源
    await db.close();
  });
}
```

**测试优势**：

- 🚀 速度快：内存操作比文件 IO 快得多
- 🛡️ 隔离性：测试数据不会影响其他测试或本地环境
- 🔄 可重现：每次测试都是干净的状态
- 📦 无依赖：不需要外部数据库服务

## 实际应用场景

### 场景 1：用户设置存储

```dart
class SettingsRepository {
  final Database _db;
  final StoreRef<String, dynamic> _store = StoreRef<String, dynamic>.main();
  
  SettingsRepository(this._db);
  
  Future<void> saveThemeMode(bool isDarkMode) async {
    await _store.record('theme_mode').put(_db, isDarkMode);
  }
  
  Future<bool> getThemeMode() async {
    return await _store.record('theme_mode').get(_db) ?? false;
  }
}
```

### 场景 2：应用状态持久化

```dart
class CounterRepository {
  final Database _db;
  final StoreRef<String, int> _store = StoreRef<String, int>.main();
  
  CounterRepository(this._db);
  
  Future<void> saveCounter(int value) async {
    await _store.record('counter').put(_db, value);
  }
  
  Future<int> getCounter() async {
    return await _store.record('counter').get(_db) ?? 0;
  }
}
```

## 常见问题解答

### Q：为什么推荐数据库保持打开状态？

**A**：在 Flutter 应用中，数据库连接是重量级操作。保持数据库打开可以：

- 避免频繁的打开/关闭开销
- 提高数据操作性能
- 简化状态管理逻辑
- 在应用生命周期结束时自动清理

### Q：如何处理数据库迁移？

**A**：虽然 Sembast 本身没有内置迁移机制，但可以通过版本号控制：

```dart
var db = await factory.openDatabase('app.db', version: 2);
if (db.version == 1) {
  // 执行迁移逻辑
  await db.transaction((txn) async {
    // 迁移数据结构
  });
}
```

### Q：Web 端和移动端的性能差异大吗？

**A**：性能差异主要取决于数据量和操作复杂度：

- **小数据量**：差异不明显，IndexedDB 表现良好
- **大数据量**：SQLite 通常更快，特别是复杂查询
- **写入密集**：SQLite 事务支持更好
- **读取密集**：两者性能相近

### Q：如何处理并发访问？

**A**：Sembast 支持事务来处理并发：

```dart
await db.transaction((txn) async {
  // 在事务中进行原子操作
  await store.record('key1').put(txn, 'value1');
  await store.record('key2').put(txn, 'value2');
});
```

## 架构优势总结

### 优势

1. **🎯 统一接口**：一套代码，多平台运行
2. **⚡ 性能优化**：各平台使用最佳实现
3. **🛠️ 易于使用**：简化初始化流程
4. **🧪 测试友好**：提供内存数据库选项
5. **📱 生态完善**：基于成熟的 Sembast 生态

### 适用场景

- ✅ 需要本地数据存储的 Flutter 应用
- ✅ 跨平台应用开发
- ✅ 离线数据缓存
- ✅ 用户偏好设置存储
- ✅ 简单的数据持久化需求

### 局限性

- ❌ 不适合超大规模数据存储
- ❌ 不支持复杂的 SQL 查询
- ❌ 学习曲线相对 SQL 数据库 steeper

## 扩展资源

### 示例应用

- [计数器应用示例](https://github.com/alextekartik/flutter_app_example/tree/master/demosembast) - 展示了基本的持久化功能
- [记事本应用](https://github.com/alextekartik/flutter_app_example/tree/master/notepad_sembast) - 更复杂的 CRUD 操作示例

### 相关文档

- [Sembast 官方文档](https://pub.dev/packages/sembast) - 核心数据库 API
- [Sqflite 文档](https://pub.dev/packages/sqflite) - 移动端 SQLite 封装
- [IndexedDB MDN 文档](https://developer.mozilla.org/zh-CN/docs/Web/API/IndexedDB_API) - Web 端数据库 API

这个包很好地体现了 Flutter 生态的设计哲学：通过抽象层屏蔽平台差异，让开发者专注于业务逻辑的实现。
