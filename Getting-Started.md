# Getting Started

## 安装

在 `Cargo.toml` 中添加依赖：

```toml
[dependencies]
lyrics-helper = "0.1.1"
```

如需离线使用（不需要搜索功能）：

```toml
lyrics-helper = { version = "0.1.1", default-features = false }
```

## 基本用法

### 自动检测格式并解析

```rust
use lyrics_helper::parse_auto;

fn main() {
    let content = "[00:12.00]Hello World\n[00:15.50]Second line";
    let data = parse_auto(content).unwrap();

    if let Some(lines) = &data.lines {
        println!("共 {} 行歌词", lines.len());
        if let Some(first) = lines.first() {
            println!("第一行: {:?}", first.text_from_any());
        }
    }
}
```

### 指定格式解析

```rust
use lyrics_helper::{parse, LyricsRawTypes};

fn main() {
    let lrc_content = "[00:12.00]Hello World\n[00:15.50]Second line";
    let data = parse(lrc_content, LyricsRawTypes::Lrc).unwrap();
    println!("{:#?}", data);
}
```

### 格式转换

```rust
use lyrics_helper::{parse, generate_string, LyricsRawTypes, LyricsTypes};

fn main() {
    let lrc_content = "[00:12.00]Hello World\n[00:15.50]Second line";
    let data = parse(lrc_content, LyricsRawTypes::Lrc).unwrap();

    // LRC -> QRC
    let qrc_output = generate_string(&data, LyricsTypes::Qrc).unwrap();
    println!("{}", qrc_output);
}
```

## 运行示例

从 workspace 根目录运行：

```bash
# 解析/生成/解密演示
cargo run --example demo -- parsers-demo

# 解析指定文件
cargo run --example demo -- parse lyrics-helper/tests/test_data/LrcDemo.txt lrc

# 格式转换
cargo run --example demo -- generate lyrics-helper/tests/test_data/LrcDemo.txt lrc qrc
```

## 下一步

- [[Supported Formats]] - 了解支持的歌词格式
- [[API Reference]] - 查看完整 API
- [[Search]] - 使用搜索功能
