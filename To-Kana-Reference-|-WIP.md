**This is not yet the full list of supported inputs**

| English | Hiragana | Katakana |
| :---: | :---: | :---: |
| , | 、 | 、 |
| . | 。 | 。 |
| ! | ！ | ！ |
| ? | ？ | ？ |
| - | ー | ー |
| a | あ | ア |
| i | い | イ |
| u | う | ウ |
| e | え | エ |
| o | お | オ |
| xa | ぁ | ァ |
| xi | ぃ | ィ |
| xu | ぅ | ゥ |
| xe | ぇ | ェ |
| xo | ぉ | ォ |
| ka | か | カ |
| ki | き | キ |
| ku | く | ク |
| ke | け | ケ |
| ko | こ | コ |
| kya | きゃ | キャ |
| kyu | きゅ | キュ |
| kyo | きょ | キョ |
| ga | が | ガ |
| gi | ぎ | ギ |
| gu | ぐ | グ |
| ge | げ | ゲ |
| go | ご | ゴ |
| gya | ぎゃ | ギャ |
| gyu | ぎゅ | ギュ |
| gyo | ぎょ | ギョ |
| sa | さ | サ |
| si, shi | し | シ |
| su | す | ス |
| se | せ | セ |
| so | そ | ソ |
| sha | しゃ | シャ |
| shu | しゅ | シュ |
| she | しぇ | シェ |
| sho | しょ | ショ |
| za | ざ | ザ |
| zi, ji | じ | ジ |
| zu | ず | ズ |
| ze | ぜ | ゼ |
| zo | ぞ | ゾ |
| ja | じゃ | ジャ |
| ju | じゅ | ジュ |
| je | じぇ | ジェ |
| jo | じょ | ジョ |
| ta | た | タ |
| ti, chi | ち | チ |
| tu, tsu | つ | ツ |
| xtu, xtsu | っ | ッ |
| te | て | テ |
| to | と | ト |
| cha | ちゃ | チャ |
| chu | ちゅ | チュ |
| che | ちぇ | チェ |
| cho | ちょ | チョ |
| thi | てぃ  | ティ  |
| thu | てゅ  | テュ  |
| da | だ | ダ |
| di | ぢ | ヂ |
| du | づ | ヅ |
| de | で | デ |
| do | ど | ド |
| dhi | でぃ | ディ |
| dhu | でゅ | デュ |

# Sokuon (Small Tsu)
"っ" and "ッ" are added whenever you repeat a consonant.

## Example
```rust
assert_eq!("まって", "matte".hira().unwrap());
assert_eq!("マッテ", "matte".kata().unwrap());
```
