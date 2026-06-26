# Search

搜索功能支持在多个音乐平台上搜索歌曲并获取歌词。

## 启用搜索

搜索功能通过 `search` feature 控制，默认已启用。如需禁用：

```toml
lyrics-helper = { version = "0.1.1", default-features = false }
```

搜索功能依赖 `reqwest` 和 `tokio`。

## 支持的平台

| 平台 | 说明 |
|------|------|
| QQ 音乐 | 腾讯音乐旗下 |
| 网易云音乐 | NetEase Cloud Music |
| 酷狗音乐 | Kugou Music |
| 汽水音乐 | Soda Music |
| Apple Music | Apple 音乐服务 |
| Musixmatch | 全球歌词平台 |
| LRCLIB | 开放歌词 API |
| Spotify | Spotify 音乐服务 |

## 使用示例

### 搜索歌曲

```rust
use lyrics_helper::search::{SearchProvider, SearchResult};
use lyrics_helper::search::qq::QQMusicSearch;

#[tokio::main]
async fn main() {
    let provider = QQMusicSearch::new();
    let results = provider.search("周杰伦 晴天").await.unwrap();

    for result in results {
        println!("{} - {}", result.title, result.artist);
    }
}
```

### 搜索并获取歌词

```rust
use lyrics_helper::search::qq::QQMusicSearch;

#[tokio::main]
async fn main() {
    let provider = QQMusicSearch::new();

    // 搜索
    let results = provider.search("周杰伦 晴天").await.unwrap();
    let first = results.first().unwrap();

    // 获取歌词
    let lyrics = provider.get_lyrics(&first.id).await.unwrap();
    println!("{}", lyrics);
}
```

## 运行搜索示例

```bash
# 搜索演示
cargo run --example search_test

# 搜索并获取歌词
cargo run --example search_lyrics_test
```

注意：搜索示例需要网络连接。

## 相关页面

- [[API Reference]] - 完整 API
- [[Getting Started]] - 快速上手
