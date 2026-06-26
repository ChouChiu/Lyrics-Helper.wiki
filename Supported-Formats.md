# Supported Formats

## 解析格式

| 格式 | 类型枚举 (`LyricsRawTypes`) | 说明 |
|------|---------------------------|------|
| LRC | `Lrc` | 标准 LRC 歌词格式，广泛使用 |
| QRC | `Qrc` | QQ 音乐歌词格式，支持逐字 |
| KRC | `Krc` | 酷狗歌词格式，支持逐字，需解密 |
| YRC | `Yrc` | 网易云音乐逐字歌词格式 |
| TTML | `Ttml` | Apple Music / iTunes 歌词格式 |
| Spotify JSON | `Spotify` | Spotify 歌词 JSON 格式 |
| Musixmatch JSON | `Musixmatch` | Musixmatch 歌词 JSON 格式 |
| Lyricify Syllable | `LyricifySyllable` | Lyricify 逐音节格式 |
| Lyricify Lines | `LyricifyLines` | Lyricify 逐行格式 |
| Apple Music | `AppleMusic` | Apple Music 歌词格式 |

## 生成格式

| 格式 | 类型枚举 (`LyricsTypes`) | 说明 |
|------|-------------------------|------|
| LRC | `Lrc` | 标准 LRC 输出 |
| QRC | `Qrc` | QQ 音乐格式输出 |
| KRC | `Krc` | 酷狗格式输出 |
| YRC | `Yrc` | 网易云逐字格式输出 |
| Lyricify Syllable | `LyricifySyllable` | Lyricify 逐音节输出 |
| Lyricify Lines | `LyricifyLines` | Lyricify 逐行输出 |

## 解密格式

| 格式 | 说明 |
|------|------|
| QRC | QQ 音乐加密歌词，使用 AES/ECB 解密 |
| KRC | 酷狗加密歌词，使用 DES/ECB + zlib 解压 |

## 格式特征

### LRC
```
[00:12.00]Hello World
[00:15.50]Second line
```

### QRC（逐字）
```
[00:12.00]He(0,300)llo(300,600) Wo(600,900)rld(900,1200)
```

### KRC（逐字，加密）
二进制格式，需通过 `decrypt_krc()` 解密后解析。

### YRC（逐字）
JSON 格式，包含逐字时间戳信息。

### TTML
XML 格式，Apple Music 使用的 W3C 标准歌词格式。

## 相关页面

- [[API Reference]] - 解析和生成 API
- [[Decryption]] - 解密功能详情
