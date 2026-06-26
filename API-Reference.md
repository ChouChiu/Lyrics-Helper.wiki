# API Reference

所有 API 通过 `lyrics-helper` 门面 crate 暴露，使用 `use lyrics_helper::*` 即可访问。

## 解析

### `parse_auto`

自动检测歌词格式并解析。

```rust
pub fn parse_auto(input: &str) -> Result<LyricsData, String>
```

- `input`: 歌词文本内容
- 返回: `LyricsData` 结构体

### `parse`

指定格式解析歌词。

```rust
pub fn parse(input: &str, raw_type: LyricsRawTypes) -> Result<LyricsData, String>
```

- `input`: 歌词文本内容
- `raw_type`: 歌词格式类型

## 生成

### `generate_string`

将 `LyricsData` 生成为指定格式的字符串。

```rust
pub fn generate_string(data: &LyricsData, lyrics_type: LyricsTypes) -> Result<String, String>
```

- `data`: 歌词数据
- `lyrics_type`: 目标格式

## 解密

### `decrypt_qrc`

解密 QRC 加密歌词。

```rust
pub fn decrypt_qrc(encrypted: &str) -> Result<String, String>
```

### `decrypt_krc`

解密 KRC 加密歌词。

```rust
pub fn decrypt_krc(encrypted: &[u8]) -> Result<String, String>
```

## 核心数据结构

### `LyricsData`

歌词数据的顶层结构：

```rust
pub struct LyricsData {
    pub lines: Option<Vec<LineInfo>>,
    pub track: Option<TrackMetadata>,
    // ...
}
```

### `LineInfo`

单行歌词信息：

```rust
pub struct LineInfo {
    pub start_time: Option<f64>,
    pub end_time: Option<f64>,
    pub content: Option<String>,
    pub syllables: Option<Vec<SyllableInfo>>,
    // ...
}
```

### `SyllableInfo`

逐字/逐音节信息：

```rust
pub struct SyllableInfo {
    pub start_time: Option<f64>,
    pub duration: Option<f64>,
    pub content: Option<String>,
    // ...
}
```

### `TrackMetadata`

曲目元数据：

```rust
pub struct TrackMetadata {
    pub title: Option<String>,
    pub artist: Option<String>,
    pub album: Option<String>,
    pub duration: Option<f64>,
    // ...
}
```

## 枚举类型

### `LyricsRawTypes`

输入格式枚举，用于 `parse()` 的第二个参数。

### `LyricsTypes`

输出格式枚举，用于 `generate_string()` 的第二个参数。

## 相关页面

- [[Getting Started]] - 基本用法
- [[Examples]] - 完整示例代码
