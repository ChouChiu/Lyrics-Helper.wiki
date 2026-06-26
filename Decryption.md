# Decryption

歌词解密功能用于处理 QRC（QQ 音乐）和 KRC（酷狗音乐）的加密歌词。

## QRC 解密

QRC 歌词使用 AES/ECB 模式加密。

```rust
use lyrics_helper::decrypt_qrc;

fn main() {
    let encrypted = "encrypted_qrc_content_here";
    match decrypt_qrc(encrypted) {
        Ok(decrypted) => println!("解密结果:\n{}", decrypted),
        Err(e) => println!("解密失败: {}", e),
    }
}
```

解密后的内容是标准的 QRC 格式文本，可以继续用 `parse()` 解析：

```rust
use lyrics_helper::{decrypt_qrc, parse, LyricsRawTypes};

fn main() {
    let encrypted = "encrypted_qrc_content";
    let decrypted = decrypt_qrc(encrypted).unwrap();
    let data = parse(&decrypted, LyricsRawTypes::Qrc).unwrap();
    println!("{:#?}", data);
}
```

## KRC 解密

KRC 歌词使用 DES/ECB 加密 + zlib 压缩。

```rust
use lyrics_helper::decrypt_krc;

fn main() {
    let krc_bytes = std::fs::read("encrypted.krc").unwrap();
    match decrypt_krc(&krc_bytes) {
        Ok(decrypted) => println!("解密结果:\n{}", decrypted),
        Err(e) => println!("解密失败: {}", e),
    }
}
```

## 技术细节

| 格式 | 加密算法 | 压缩 | 文件头 |
|------|---------|------|--------|
| QRC | AES-128-ECB | 无 | 无特殊头 |
| KRC | DES-ECB | zlib | 4 字节魔数 + 密钥 |

解密实现在 `lyrics-crypto` crate 中，依赖 `flate2`（zlib）和 `base64`。

## 相关页面

- [[API Reference]] - 解密 API 说明
- [[Supported Formats]] - 格式详情
