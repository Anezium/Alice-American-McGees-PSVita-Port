# Checking your game files

The port was tested with these files from the 2011 PC edition (English). The game checks only that the six
names exist at startup. A different size is logged but not refused, because other editions may work. They have
not been tested.

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `pak0.pk3` | 289,276,327 | `6a63b59cd627902660bd4261461f904bf984e05891eb749d47bcc7fc8cedda62` |
| `pak1_large.pk3` | 157,856,770 | `eac773ca4012842c63738f348d03b2604f6d0798ad26536f7256c659ff7cdfc7` |
| `pak2.pk3` | 102,269,403 | `936d16c2311613c46b3167772b1c22aac693f96814cd70e3224a110884613864` |
| `pak3.pk3` | 93,026,431 | `a779bf348edcfb1d8711d1aad08537b30cf5794e6f8149168f4ca7a415aab8e4` |
| `pak4_english.pk3` | 49,731 | `ca30b395f770c0b5676d42b0ab81582f17976b526ed44c137512014a88672121` |
| `pak5_mod.pk3` | 18,133,775 | `cc36d55ed798fe9ff793c2cfb19551de0611acfa1f70cbf56b41caa068d22340` |

Total: 660,612,437 bytes.

On a computer: `sha256sum *.pk3` (Linux), `shasum -a 256 *.pk3` (macOS) or
`Get-FileHash *.pk3` (Windows PowerShell).
