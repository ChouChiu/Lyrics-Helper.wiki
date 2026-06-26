# Lyrics Helper
Rust 歌词工具库，支持解析、生成、解密、搜索多种歌词格式。从 [WXRIW/Lyricify-Lyrics-Helper](https://github.com/WXRIW/Lyricify-Lyrics-Helper)（C#）重写而来。
## 功能概览
| 功能 | 格式 |
|------|------|
| **解析** | Lyricify Syllable, Lyricify Lines, LRC, QRC, KRC, YRC, TTML, Spotify JSON, Musixmatch JSON, Apple Music |
| **生成** | Lyricify Syllable, Lyricify Lines, LRC, QRC, KRC, YRC |
| **解密** | QRC, KRC |
| **搜索** | QQ 音乐, 网易云音乐, 酷狗音乐, 汽水音乐, Apple Music, Musixmatch, LRCLIB, Spotify |
## 快速开始
```toml
[dependencies]
lyrics-helper = "0.1.1"
```
```rust
use lyrics_helper::parse_auto;
fn main() {
    let content = "[00:12.00]Hello World\n[00:15.50]Second line";
    let data = parse_auto(content).unwrap();
    if let Some(lines) = &data.lines {
        println!("共 {} 行歌词", lines.len());
    }
}
```
## Wiki 页面
- [[Getting Started]] - 安装与基本用法
- [[Supported Formats]] - 支持的歌词格式详解
- [[API Reference]] - 核心 API 说明
- [[Architecture]] - 项目架构与 crate 结构
- [[Examples]] - 完整使用示例
- [[Search]] - 搜索功能使用指南
- [[Decryption]] - 歌词解密功能
## 项目信息
- **License**: Apache-2.0
- **Rust Edition**: 2024 (需要 Rust 1.85+)
- **Repository**: [GitHub](https://github.com/ChouChiu/Lyrics-Helper)
- **Crates.io**: [lyrics-helper](https://crates.io/crates/lyrics-helper)