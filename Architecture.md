# Architecture

## Workspace 结构

项目采用 Cargo workspace，由 6 个 crate 组成：

```
Lyricify-Lyrics-Helper/
├── Cargo.toml                   # workspace 定义
├── lyrics-core/                 # 核心模型与 traits
│   └── src/
│       ├── models/              # 数据模型 (LyricsData, LineInfo, ...)
│       ├── traits/              # trait 定义 (LyricsParser, LyricsGenerator, ...)
│       └── helpers/             # 辅助工具 (chinese, string, math, offset, ...)
├── lyrics-parsers/              # 各格式解析器实现
├── lyrics-generators/           # 各格式生成器实现
├── lyrics-crypto/               # QRC/KRC 解密 (AES/DES)
├── lyrics-search/               # 各平台搜索 (search feature)
└── lyrics-helper/               # 门面 crate，re-export 全部
```

## Crate 依赖关系

```
lyrics-core
  ├── lyrics-parsers
  ├── lyrics-generators
  ├── lyrics-crypto
  │     └── lyrics-search
  └─────────── lyrics-helper (facade)
```

`lyrics-search` 同时依赖 `lyrics-core` 和 `lyrics-crypto`。

## 设计模式

### 门面模式 (Facade)

`lyrics-helper` 是唯一的用户入口，re-export 所有子 crate 的公共 API。用户只需：

```toml
lyrics-helper = "0.1.1"
```

```rust
use lyrics_helper::*;
```

### Trait 抽象

核心 trait 定义在 `lyrics-core/src/traits/`：

- `LyricsParser` - 解析器 trait
- `LyricsGenerator` - 生成器 trait
- `LyricsDecrypter` - 解密器 trait

### Feature Gating

`lyrics-search` 的依赖（reqwest, tokio, async-trait 等）通过 `search` feature 控制：

```toml
# 离线模式
lyrics-helper = { version = "0.1.1", default-features = false }
```

## 相关页面

- [[API Reference]] - API 详情
- [[Getting Started]] - 快速上手
