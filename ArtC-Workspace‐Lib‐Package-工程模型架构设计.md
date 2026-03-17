# ArtC Workspace-Lib-Package 工程模型架构设计

> 状态：正式  
> 日期：2026-03

---

## 目录

- [1. 概述与动机](#1-概述与动机)
- [2. 三级层次模型](#2-三级层次模型)
- [3. 配置文件格式](#3-配置文件格式)
- [4. 文件系统布局](#4-文件系统布局)
- [5. 代码模型（C# 类设计）](#5-代码模型c-类设计)
- [6. 加载流程](#6-加载流程)
- [7. 依赖管理](#7-依赖管理)
- [8. 构建流程](#8-构建流程)
- [9. CLI 命令与脚手架集成](#9-cli-命令与脚手架集成)

---

## 1. 概述与动机

### 1.1 设计目标

建立 ArtC 语言的标准工程组织模型，参考 C# 的 Solution/Project 管理方式，定义三级层次结构：

| 层级 | ArtC 概念 | C# 类比 | 说明 |
|------|-----------|---------|------|
| L1 | **Workspace** | Solution (`.sln`) | 多库容器，统一管理多个 Lib |
| L2 | **Lib** | Project (`.csproj`) | 独立的编译与发布单元 |
| L3 | **Package** | Namespace | 源码级逻辑分组 |

### 1.2 设计理由

1. **职责清晰**：每种配置文件只承担一个职责，`.acws` 管 Workspace、`.aclib` 管 Lib，层次分明
2. **术语精确**：`AcLib` 表示库级编译单元，`AcPackage` 表示源码级逻辑分组，语义无歧义
3. **天然多库**：三级模型自然表达"一个 Workspace 下多个独立 Lib"的工程结构
4. **符合直觉**：与 C#（Solution/Project/Namespace）、Rust（Workspace/Crate/Module）等主流语言的工程模型对齐，迁移成本低

### 1.3 设计原则

- **每种配置文件只有一个职责**：`.acws` 管 workspace，`.aclib` 管 lib
- **独立可编译**：单个 Lib 可以脱离 Workspace 独立编译
- **Workspace 可选**：小项目只需一个 `.aclib`，无需 `.acws`
- **文件名即标识**：`engine.aclib` 的文件名就是库名，减少冗余声明

---

## 2. 三级层次模型

```
Workspace (L1)                ← {name}.acws
├── Lib A (L2)                ← {name}.aclib
│   ├── package alpha         ← package alpha;  (in .artc file)
│   ├── package alpha.utils   ← package alpha.utils;
│   └── ...
├── Lib B (L2)                ← {name}.aclib
│   ├── package beta          ← package beta;
│   └── ...
└── ...
```

### 2.1 Workspace（工作区）

- **定义**：一组相关 Lib 的逻辑容器
- **配置文件**：`{workspace_name}.acws`（每个目录最多一个）
- **职责**：
  - 声明成员 Lib 的路径
  - 统一的 workspace 级构建设置（可选）
- **可选性**：Workspace 不是必须的。单 Lib 项目可以不使用 `.acws`

### 2.2 Lib（库）

- **定义**：独立的编译与发布单元，是依赖管理的最小粒度
- **配置文件**：`{lib_name}.aclib`（每个目录最多一个）
- **职责**：
  - 声明库的元数据（名称、版本）
  - 声明对其他 Lib 的依赖
  - 指定库类型（`exe` 可执行 / `lib` 库）
  - 构建配置
- **独立性**：每个 Lib 可以独立编译，无需 Workspace 上下文

### 2.3 Package（包）

- **定义**：源码级的逻辑分组，通过 `package xxx;` 声明
- **无配置文件**：Package 仅存在于 `.artc` 源码中，不需要额外配置
- **职责**：
  - 控制符号的可见性边界（`public` / `private`）
  - 组织源码结构
- **命名**：无强制约束，但在整个可见范围（当前 Lib + 导入的外部 Lib）内不可冲突
- **Partial 支持**：同一个 Package 可跨多个 `.artc` 文件（`package partial xxx;`）

---

## 3. 配置文件格式

所有配置文件使用 **XML** 格式，文件编码为 **UTF-8 无 BOM**。

设计理由：
- `System.Xml.Linq`（`XDocument`）为 .NET 内置，**零第三方依赖**
- 与 C# 的 `.csproj` 风格一致，开发者心智模型统一
- 可通过 XSD 实现 Schema 验证（未来扩展）

### 3.1 `.acws` — Workspace 配置

```xml
<!-- my_game.acws -->
<Workspace>
  <!-- 成员 Lib 路径（相对于 .acws 所在目录） -->
  <Members>
    <Member Path="libs/engine" />
    <Member Path="libs/physics" />
    <Member Path="apps/client" />
  </Members>
</Workspace>
```

**元素/属性说明**：

| 元素/属性 | 类型 | 必须 | 说明 |
|-----------|------|------|------|
| `<Workspace>` | 根元素 | 是 | 工作区名称从文件名推断 |
| `<Members>` | 容器 | 是 | 成员 Lib 列表 |
| `<Member Path="...">` | 子元素 | 1..N | 成员 Lib 目录的相对路径 |

**规则**：

- 每个 `Member` 的 `Path` 指向的目录必须包含一个 `.aclib` 文件
- 目录最多一个 `.acws` 文件
- `.acws` 文件名建议与目录名一致
- Workspace 名称从文件名推断（`my_game.acws` → 名称为 `my_game`）

### 3.2 `.aclib` — Lib 配置

```xml
<!-- engine.aclib -->
<Lib Version="0.1.0" Type="lib">
  <!-- 语言版本（可选） -->
  <Edition>2025</Edition>
  <!-- 最低编译器版本要求（可选） -->
  <MinCompilerVersion>0.3.0</MinCompilerVersion>

  <Dependencies>
    <!-- 路径依赖（同 workspace 内的其他 Lib） -->
    <LibReference Include="physics" Path="../physics" />
    <!-- 版本依赖（来自注册表） -->
    <LibReference Include="math" Version="^1.0.0" />
    <!-- 带可选特性的依赖 -->
    <LibReference Include="logging" Version="~2.1.0">
      <Features>
        <Feature>async</Feature>
      </Features>
    </LibReference>
  </Dependencies>
</Lib>
```

**`<Lib>` 属性说明**：

| 属性 | 类型 | 必须 | 默认值 | 说明 |
|------|------|------|--------|------|
| `Version` | string | 是 | — | 语义版本号 |
| `Type` | string | 否 | `"lib"` | `"exe"` 或 `"lib"` |

> 库名称从文件名推断（`engine.aclib` → 名称为 `engine`）。

**`<Lib>` 子元素说明**：

| 元素 | 必须 | 说明 |
|------|------|------|
| `<Edition>` | 否 | 语言版本 |
| `<MinCompilerVersion>` | 否 | 最低编译器版本要求 |
| `<Dependencies>` | 否 | 依赖声明容器 |

**`<LibReference>` 属性说明**：

| 属性 | 说明 | 示例 |
|------|------|------|
| `Include` | 依赖的 Lib 名称 | `Include="math"` |
| `Version` | 版本范围（来自注册表） | `Version="^1.0.0"` |
| `Path` | 相对路径（同 workspace 内引用） | `Path="../physics"` |

> `Version` 和 `Path` 二选一。`Path` 优先（存在时忽略 `Version`）。

---

## 4. 文件系统布局

### 4.1 完整 Workspace 布局

```
my_game/
├── my_game.acws                ← Workspace 配置
├── libs/
│   ├── engine/
│   │   ├── engine.aclib        ← Lib 配置
│   │   └── src/
│   │       ├── renderer.artc    ← package renderer;
│   │       ├── scene.artc       ← package scene;
│   │       └── utils/
│   │           └── math.artc    ← package engine.utils.math;
│   └── physics/
│       ├── physics.aclib       ← Lib 配置
│       └── src/
│           ├── collision.artc   ← package collision;
│           └── rigid_body.artc  ← package rigid_body;
├── apps/
│   └── client/
│       ├── client.aclib        ← Lib 配置（type = "exe"）
│       └── src/
│           └── main.artc        ← package client;
├── target/                      ← 构建产物（gitignore）
└── .gitignore
```

### 4.2 独立 Lib 布局（无 Workspace）

```
my_tool/
├── my_tool.aclib               ← Lib 配置（type = "exe"）
├── src/
│   └── main.artc                ← package my_tool;
├── target/
└── .gitignore
```

### 4.3 布局规则

| 规则 | 说明 |
|------|------|
| 源码目录 | `src/`（固定） |
| 构建产物 | `target/`（固定） |
| 配置文件位置 | 与 `src/` 同级（Lib 根目录） |
| `.acws` 位置 | Workspace 根目录 |
| 每个目录最多一个 `.aclib` | 一个目录只能是一个 Lib |
| 每个目录最多一个 `.acws` | 一个目录只能是一个 Workspace |

---

## 5. 代码模型（C# 类设计）

### 5.1 模型概览

```
AcWorkspace (L1 — 工作区)
├── Name: string
├── RootPath: string
├── Manifest: AcWsManifest?            ← 从 .acws 加载
├── Libs: IReadOnlyList<AcLib>         ← 成员库列表
├── DependencyGraph: DependencyGraph   ← 库间依赖图
└── IncrementalService: IncrementalCompilationService

AcLib (L2 — 库)
├── Name: string                       ← 库名（从 .aclib 推断）
├── Version: string
├── LibType: AcLibType                 ← Exe | Lib
├── RootPath: string                   ← .aclib 所在目录
├── Manifest: AcLibManifest            ← 从 .aclib 加载
├── Dependencies: IReadOnlyDictionary<string, string>
├── SourcePackages: IReadOnlyList<AcPackage>  ← 源码级包分组
└── SourceFiles: HashSet<string>

AcPackage (L3 — 源码级包)
├── DeclaredName: string               ← 来自 package xxx;
├── IsPartial: bool
├── Units: List<CompilationUnit>       ← 属于此 package 的编译单元
└── Imports: HashSet<string>           ← import 声明

CompilationUnit（编译单元 — 单个 .artc 文件）
├── FilePath: string
├── SourceText: string
├── Version: int
├── IsDirty: bool
├── SyntaxTree: IAstNode?
├── PackageName: string?               ← 源码中的 package 声明
└── Imports: IReadOnlyList<string>
```

### 5.2 配置文件模型

使用 `System.Xml.Linq`（`XDocument`）解析，无第三方依赖。

```
AcWsManifest（.acws 模型）
├── Name: string?                      ← 从文件名推断
└── Members: List<string>              ← <Members>/<Member Path="...">

AcLibManifest（.aclib 模型）
├── Name: string                       ← 从文件名推断
├── Version: string                    ← <Lib Version="...">
├── LibType: AcLibType                 ← <Lib Type="...">
├── Edition: string?                   ← <Edition>
├── MinCompilerVersion: string?        ← <MinCompilerVersion>
└── Dependencies: List<AcLibDependency>  ← <Dependencies>/<LibReference>

AcLibDependency（单条依赖声明）
├── Name: string                       ← <LibReference Include="...">
├── Version: string?                   ← <LibReference Version="...">
├── Path: string?                      ← <LibReference Path="...">
└── Features: List<string>             ← <Features>/<Feature>
```

### 5.3 枚举类型

```csharp
/// <summary>
/// 库类型
/// </summary>
public enum AcLibType
{
    /// <summary>库（生成 lib.artc）</summary>
    Lib,

    /// <summary>可执行（生成 main.artc）</summary>
    Exe
}
```

---

## 6. 加载流程

### 6.1 Workspace 加载

```
输入：目录路径
  │
  ├─ 扫描 *.acws 文件
  │   ├─ 找到 → 解析 AcWsManifest，读取 members 列表
  │   │         对每个 member 路径 → 调用 Lib 加载流程
  │   │
  │   └─ 未找到 → 扫描 *.aclib 文件
  │       ├─ 找到 → 单 Lib 模式（无 Workspace 包装）
  │       └─ 未找到 → 空工作区
  │
  ├─ 构建库间依赖图（DependencyGraph）
  │
  └─ 返回 AcWorkspace
```

### 6.2 Lib 加载

```
输入：Lib 目录路径
  │
  ├─ 扫描 *.aclib 文件
  │   └─ 解析 AcLibManifest
  │
  ├─ 递归扫描 src/ 下所有 *.artc 文件
  │
  ├─ 对每个 .artc 文件：
  │   ├─ 快速提取 package 声明（正则，不完整解析）
  │   ├─ 创建 CompilationUnit
  │   └─ 按 package 名分组
  │
  ├─ 构建 AcPackage 列表
  │   └─ 无 package 声明的文件 → 归入默认包（lib 名）
  │
  └─ 返回 AcLib
```

### 6.3 Package 分组

```
.artc 文件                    AcPackage 分组
─────────────────────        ──────────────────
src/renderer.artc             renderer
  → package renderer;           ├── renderer.artc

src/scene.artc                scene
  → package scene;              ├── scene.artc

src/utils/a.artc              utils
src/utils/b.artc                ├── a.artc (package partial utils;)
  → package partial utils;      └── b.artc (package partial utils;)
```

---

## 7. 依赖管理

### 7.1 依赖层次

| 层级 | 声明位置 | 粒度 | 说明 |
|------|----------|------|------|
| Lib 级 | `.aclib` 的 `<Dependencies>` | Lib → Lib | 类似 C# 项目引用 |
| Package 级 | `.artc` 中的 `import` 语句 | Package → Package | 类似 C# 的 `using` |

**规则**：`import` 只能引用当前 Lib 或已在 `<Dependencies>` 中声明的外部 Lib 内的 package。未声明依赖的 Lib 中的 package 不可 import。

### 7.2 依赖解析流程

```
1. 读取 .aclib <Dependencies>
2. 对每个依赖：
   ├─ path 依赖 → 直接定位目录，加载 .aclib
   └─ 版本依赖 → 查询注册表，选择兼容版本，下载到本地缓存
3. 递归解析传递依赖
4. 检测循环依赖（AC3290）
5. 检测版本冲突（AC8100）
6. 生成锁文件 aclib.lock
```

### 7.3 依赖图

`DependencyGraph` 的节点为 **Lib**（不是 Package）。边表示"A 依赖 B"。

拓扑排序用于确定编译顺序：被依赖的 Lib 先编译。

---

## 8. 构建流程

### 8.1 单 Lib 构建

```
artwork build
  │
  ├─ 定位 .aclib（当前目录或指定路径）
  ├─ 加载 Lib（含依赖解析）
  ├─ 按 AcPackage 拓扑排序
  ├─ 对每个 AcPackage：
  │   ├─ 词法分析 → 语法分析 → 语义分析 → 代码生成
  │   └─ 增量编译：只处理 dirty 的 CompilationUnit
  └─ 输出到 target/
```

### 8.2 Workspace 构建

```
artwork build（在 Workspace 目录执行）
  │
  ├─ 定位 .acws
  ├─ 加载所有成员 Lib
  ├─ 构建 Lib 间依赖图
  ├─ 拓扑排序 → 确定 Lib 编译顺序
  ├─ 并行编译无依赖的 Lib（ParallelBuildScheduler）
  └─ 输出到 Workspace 根 target/
```

### 8.3 工具职责边界（artcc vs artwork）

ArtC 工具链由两个独立的可执行文件组成，职责严格分离：

| 工具 | 定位 | 职责 | 类比 |
|------|------|------|------|
| **artcc** | 编译器 | 将 `.artc` 源码编译为 C17 代码 | `csc.exe`、`rustc`、`gcc` |
| **artwork** | 构建编排器 | 解析工程配置、依赖管理、构建编排、脚手架 | MSBuild/`dotnet`、Cargo、`make` |

**核心原则**：`.acws` 和 `.aclib` 的解析是 **artwork 的职责**，artcc **不感知**工程结构。

**职责详细划分**：

| 能力 | artcc（编译器） | artwork（构建工具） |
|------|----------------|---------------------|
| 解析 `.acws` | ✗ | ✓ |
| 解析 `.aclib` | ✗ | ✓ |
| 解析 `aclib.lock` | ✗ | ✓ |
| 依赖解析与下载 | ✗ | ✓ |
| 构建编排（拓扑排序、并行调度） | ✗ | ✓ |
| 脚手架（init / new / ws） | ✗ | ✓ |
| 词法分析 / 语法分析 | ✓ | ✗ |
| 语义分析 | ✓ | ✗ |
| 代码生成（→ C17） | ✓ | ✗ |
| 诊断输出 | ✓ | ✓（转发 artcc 诊断） |

**调用关系**：

```
artwork build
  │
  ├─ 解析 .acws / .aclib（工程配置）
  ├─ 解析依赖 → 确定编译顺序
  ├─ 收集 .artc 源文件列表
  │
  └─ 调用 artcc（传递具体的 .artc 文件 + 编译选项）
       │
       ├─ artcc 接收：源文件路径列表 + 编译参数
       ├─ artcc 不知道：.acws / .aclib / Lib 依赖关系
       └─ artcc 输出：C17 代码 + 诊断信息
```

> **设计理由**：与业界主流工具链一致（MSBuild 调用 csc、Cargo 调用 rustc、make 调用 gcc），保持编译器的纯粹性和可独立测试性。artcc 可以脱离 artwork 单独使用（直接传入 `.artc` 文件），适用于 IDE 集成、调试等场景。

---

## 9. CLI 命令与脚手架集成

### 9.1 artwork CLI 命令一览

| 命令 | 功能 |
|------|------|
| `artwork new <name>` | 创建新 Lib |
| `artwork init` | 初始化 Lib |
| `artwork check` | 检查 Lib 语法与语义 |
| `artwork build` | 构建 Lib / Workspace |
| `artwork test` | 运行测试 |
| `artwork run` | 构建并运行 Lib（仅 `exe` 类型） |
| `artwork fmt` | 格式化源文件 |
| `artwork deps` | 解析并显示依赖 |
| `artwork clean` | 清理构建产物 |
| `artwork ws init` | 初始化 Workspace |
| `artwork ws add <path>` | 将 Lib 加入 Workspace |
| `artwork version` | 显示版本 |
| `artwork help` | 显示帮助 |

### 9.2 artcc CLI 命令一览

artcc 是纯编译器，命令集精简：

| 命令 | 功能 | 说明 |
|------|------|------|
| `artcc compile <文件...>` | 编译 `.artc` 源文件 | 不感知 `.acws` / `.aclib` |
| `artcc --version` | 显示版本信息 | — |
| `artcc --help` | 显示帮助 | — |

> artcc 只接收具体的 `.artc` 文件路径和编译选项，由 artwork 负责从工程配置中提取文件列表后调用。

### 9.3 脚手架命令映射

| 命令 | 功能 | 生成文件 |
|------|------|----------|
| `artwork init` | 在当前目录初始化 Lib | `{dir_name}.aclib` + `src/main.artc` + `.gitignore` |
| `artwork init --lib` | 在当前目录初始化 Lib（库模板） | `{dir_name}.aclib` + `src/lib.artc` + `.gitignore` |
| `artwork new <name>` | 创建新 Lib（子目录） | `<name>/<name>.aclib` + `src/main.artc` + `.gitignore` |
| `artwork new <name> --lib` | 创建新 Lib（库模板） | `<name>/<name>.aclib` + `src/lib.artc` + `.gitignore` |
| `artwork ws init` | 在当前目录初始化 Workspace | `{dir_name}.acws` |
| `artwork ws add <path>` | 将 Lib 加入 Workspace | 更新 `.acws` 的 members |

### 9.4 生成的 `.aclib` 模板

```xml
<Lib Version="0.1.0" Type="exe">
  <Dependencies />
</Lib>
```

> 库名称从文件名推断，无需在 XML 中重复声明。

### 9.5 生成的 `.acws` 模板

```xml
<Workspace>
  <Members />
</Workspace>
```

> Workspace 名称从文件名推断。

### 9.6 生成的源码模板

**`main.artc`（exe 模板）**：

```c
package {lib_name};

// 程序入口
public int32 main() {
    return 0;
}
```

**`lib.artc`（lib 模板）**：

```c
package {lib_name};

// 库公共接口
public int32 add(int32 a, int32 b) {
    return a + b;
}
```

---

## 附录 A：术语表

| 术语 | 定义 |
|------|------|
| **Workspace** | 多 Lib 容器，配置文件为 `.acws`。可选。 |
| **Lib** | 独立的编译与发布单元，配置文件为 `.aclib`。是依赖管理的最小粒度。 |
| **Package** | 源码级逻辑分组，通过 `package xxx;` 声明。是可见性控制的边界。 |
| **CompilationUnit** | 单个 `.artc` 源文件。 |
| **AcPackage** | Package 在代码模型中的表示，包含属于同一 `package` 声明的所有 CompilationUnit。 |
| **artcc** | ArtC 编译器。只接收 `.artc` 源文件，不感知工程配置（`.acws` / `.aclib`）。 |
| **artwork** | ArtC 构建编排器。负责解析工程配置、依赖管理、构建编排、脚手架，调用 artcc 执行编译。 |

## 附录 B：配置文件扩展名一览

| 扩展名 | 用途 | 格式 | 文件名规则 |
|--------|------|------|-----------|
| `.acws` | Workspace 配置 | XML | `{workspace_name}.acws` |
| `.aclib` | Lib 配置 | XML | `{lib_name}.aclib` |
| `.artc` | ArtC 源码 | ArtC | 自由命名 |
| `aclib.lock` | 依赖锁文件 | XML | 固定名称 |
