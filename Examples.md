# Examples

## 解析歌词

### 自动检测格式

```rust
use lyrics_helper::parse_auto;

fn main() {
    let content = std::fs::read_to_string("lyrics.lrc").unwrap();
    let data = parse_auto(&content).unwrap();

    if let Some(lines) = &data.lines {
        for line in lines {
            if let Some(text) = line.text_from_any() {
                println!("{}", text);
            }
        }
    }
}
```

### 指定格式解析

```rust
use lyrics_helper::{parse, LyricsRawTypes};

fn main() {
    let content = "[00:12.00]Hello World\n[00:15.50]Second line";
    let data = parse(content, LyricsRawTypes::Lrc).unwrap();

    if let Some(track) = &data.track {
        if let Some(title) = &track.title {
            println!("标题: {}", title);
        }
    }
}
```

## 格式转换

### LRC 转 QRC

```rust
use lyrics_helper::{parse, generate_string, LyricsRawTypes, LyricsTypes};

fn main() {
    let lrc = "[00:12.00]Hello World\n[00:15.50]Second line";
    let data = parse(lrc, LyricsRawTypes::Lrc).unwrap();
    let qrc = generate_string(&data, LyricsTypes::Qrc).unwrap();
    println!("{}", qrc);
}
```

### 批量转换

```rust
use lyrics_helper::{parse_auto, generate_string, LyricsTypes};

fn convert_to_all_formats(input: &str) {
    let data = parse_auto(input).unwrap();

    let formats = [
        LyricsTypes::Lrc,
        LyricsTypes::Qrc,
        LyricsTypes::Krc,
        LyricsTypes::Yrc,
        LyricsTypes::LyricifySyllable,
        LyricsTypes::LyricifyLines,
    ];

    for fmt in formats {
        match generate_string(&data, fmt) {
            Ok(output) => println!("=== {:?} ===\n{}\n", fmt, output),
            Err(e) => println!("=== {:?} === Error: {}\n", fmt, e),
        }
    }
}
```

## 歌词解密

```rust
use lyrics_helper::{decrypt_qrc, decrypt_krc};

fn main() {
    // 解密 QRC
    let qrc_decrypted = decrypt_qrc("encrypted_qrc_content").unwrap();
    println!("{}", qrc_decrypted);

    // 解密 KRC
    let krc_bytes = std::fs::read("encrypted.krc").unwrap();
    let krc_decrypted = decrypt_krc(&krc_bytes).unwrap();
    println!("{}", krc_decrypted);
}
```

## CLI 示例

项目提供了 `demo` 示例：

```bash
# 查看所有解析器演示
cargo run --example demo -- parsers-demo

# 解析指定文件
cargo run --example demo -- parse lyrics-helper/tests/test_data/LrcDemo.txt lrc

# 格式转换
cargo run --example demo -- generate lyrics-helper/tests/test_data/LrcDemo.txt lrc qrc

# 自动检测
cargo run --example demo -- detect lyrics-helper/tests/test_data/LrcDemo.txt
```

## 相关页面

- [[API Reference]] - 完整 API 说明
- [[Search]] - 搜索功能示例
- [[Decryption]] - 解密功能详情
