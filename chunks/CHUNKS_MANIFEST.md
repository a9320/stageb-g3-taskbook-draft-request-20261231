# CHUNKS_MANIFEST · givegpt.rar · base64 分块（10 块）

**目标文件**：`givegpt.rar`，55959 字节，SHA-256 `25e53848ed7b04cc704ca9458de30894abd6ba885ba34c0017961bac4a1dee7f`。
**拼法**：按 part01 → part10 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 74612 个字符的 base64 串；`base64.b64decode(...)` 后应为 55959 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `08eb658f5dbbe514546047cf6370540a46518a8920043772e2937ac8b9302a98` | 6000 | `455148e5f7bd070f0f672784e8ea0d0b42f288de2ce2ef88be857279f775c299` |
| `part02.txt` | 8000 | `4622d370d4d59d322896e2a75972912318b49707675a64939c834d990454623b` | 6000 | `84ed67ecce2eec25bb08e581364a67df49de3425122bbbbbb62f2b2e4fe4af4b` |
| `part03.txt` | 8000 | `71df266c1e29ca650492b856d22c3946d4fbfdd941cb3d39bf300c5f1a3b349c` | 6000 | `64282ba125902f5928c473535f8cb3ae4dee59f2e8cc3fa51847ae7a44b5eb66` |
| `part04.txt` | 8000 | `eaf4964cf83eea3d08ba79c14bc14e3b9bd27aefbcdf67723df277d64890610e` | 6000 | `4c4486f01f14243304b371d710ae7f5e22ba30208a31fcc887a373cf3e7d578c` |
| `part05.txt` | 8000 | `6d5840368fa5a847126d9aca44c9712abf65b9dc22febdd0c827f4b45b35d9be` | 6000 | `67f5c180039ec208fe9caf4eddb3a71cca0b54529e7c29fab20a0616dfdd19f1` |
| `part06.txt` | 8000 | `14b2f48851e7f3a2a4ca616cec5e909484e332cf9665e798105e649772dab0bd` | 6000 | `7f0fedd1cd9ce72ec2e0a357b8c059c917dfa98fc7e89b15c0877258f600955f` |
| `part07.txt` | 8000 | `c8fed9b0eb5cde441da0fd30374136c190b9eadc030a4d4c2f220e3d7aceeb4f` | 6000 | `477b65490878511adc2c27c3ab6746797007890f28db30e150e49ba6740981a7` |
| `part08.txt` | 8000 | `c388dddce05ce318e17626812443c6848ab9a766b51c1b6dc72cffa22e9463be` | 6000 | `3ce55cd824eafd3ca5014dc0dcc9cf2a096817568c8339670fd49bc44526dfc0` |
| `part09.txt` | 8000 | `dbb876acbd8f9dfb637e3d2a9da2f1ea279b417da922461699b963cace27bb82` | 6000 | `0fbce44548208789a7ad21e2bf159ad7fbc4d63181ebf0aec4a8ffb345512a4a` |
| `part10.txt` | 2612 | `04ce2f6d14433527b79a1905c1c823ed54461f908223d63e4a587ca8f994a20c` | 1959 | `a56756494e13ad265d62350f094f44dd51cc98cb4c24c4552ce676d5e986cf89` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "08eb658f5dbbe514546047cf6370540a46518a8920043772e2937ac8b9302a98", "decoded_bytes": 6000, "decoded_sha256": "455148e5f7bd070f0f672784e8ea0d0b42f288de2ce2ef88be857279f775c299"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "4622d370d4d59d322896e2a75972912318b49707675a64939c834d990454623b", "decoded_bytes": 6000, "decoded_sha256": "84ed67ecce2eec25bb08e581364a67df49de3425122bbbbbb62f2b2e4fe4af4b"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "71df266c1e29ca650492b856d22c3946d4fbfdd941cb3d39bf300c5f1a3b349c", "decoded_bytes": 6000, "decoded_sha256": "64282ba125902f5928c473535f8cb3ae4dee59f2e8cc3fa51847ae7a44b5eb66"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "eaf4964cf83eea3d08ba79c14bc14e3b9bd27aefbcdf67723df277d64890610e", "decoded_bytes": 6000, "decoded_sha256": "4c4486f01f14243304b371d710ae7f5e22ba30208a31fcc887a373cf3e7d578c"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "6d5840368fa5a847126d9aca44c9712abf65b9dc22febdd0c827f4b45b35d9be", "decoded_bytes": 6000, "decoded_sha256": "67f5c180039ec208fe9caf4eddb3a71cca0b54529e7c29fab20a0616dfdd19f1"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "14b2f48851e7f3a2a4ca616cec5e909484e332cf9665e798105e649772dab0bd", "decoded_bytes": 6000, "decoded_sha256": "7f0fedd1cd9ce72ec2e0a357b8c059c917dfa98fc7e89b15c0877258f600955f"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "c8fed9b0eb5cde441da0fd30374136c190b9eadc030a4d4c2f220e3d7aceeb4f", "decoded_bytes": 6000, "decoded_sha256": "477b65490878511adc2c27c3ab6746797007890f28db30e150e49ba6740981a7"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "c388dddce05ce318e17626812443c6848ab9a766b51c1b6dc72cffa22e9463be", "decoded_bytes": 6000, "decoded_sha256": "3ce55cd824eafd3ca5014dc0dcc9cf2a096817568c8339670fd49bc44526dfc0"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "dbb876acbd8f9dfb637e3d2a9da2f1ea279b417da922461699b963cace27bb82", "decoded_bytes": 6000, "decoded_sha256": "0fbce44548208789a7ad21e2bf159ad7fbc4d63181ebf0aec4a8ffb345512a4a"}, {"part": "part10.txt", "chars": 2612, "text_sha256": "04ce2f6d14433527b79a1905c1c823ed54461f908223d63e4a587ca8f994a20c", "decoded_bytes": 1959, "decoded_sha256": "a56756494e13ad265d62350f094f44dd51cc98cb4c24c4552ce676d5e986cf89"}]
```

