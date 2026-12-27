# Excel 2007 游標狂閃修補（十字 ↔ 箭頭）

Excel 2007 在新版 Windows 上，滑鼠停在儲存格時，游標可能在十字和箭頭之間不停閃爍。這裡記錄原因，以及只改 `EXCEL.EXE` 4 個位元組的修法。

**English summary:** Excel 2007 (12.0.6787.5000) forces the arrow cursor whenever no mouse-move message arrives right after its `SetCapture`/`ReleaseCapture` pair, so the cursor flickers between cross and arrow. Redirecting one `jmp` (4 bytes at file offset `0x24A237`) skips that step. This repo contains only the byte diff and the explanation, not Excel itself.

這個 repo 只有差異和說明，不含 `EXCEL.EXE`，也沒有修補程式。

## 適用版本

| 項目 | 值 |
|---|---|
| 檔案版本 | `12.0.6787.5000`（32 位元） |
| 檔案大小 | 18,379,976 bytes |
| 原版 SHA-256 | `32F8BF94BDD77FA972809F01C755E2F51453CC2E5E48A689D5828B9E97592D82` |
| 修補後 SHA-256 | `B4E5FAD2C828D33D296A2C1A74162C00C4B3CA604AF76F807478FAC3B3225B4B` |

SHA-256 不同就不適用，位移會對不上。

## 原理

Excel 有一段更新游標的程式，流程如下：

1. 呼叫 `SetCapture`，接著馬上 `ReleaseCapture`。
2. 用 `PeekMessageW` 取 `WM_MOUSEMOVE`（`0x200`）。
3. 沒有的話，再取 `WM_NCMOUSEMOVE`（`0xA0`）。
4. 有取到訊息，就照正常流程處理，游標會是正確的十字。
5. 兩種都沒有，**就把游標設成箭頭**。

看起來這段程式預期步驟 1 之後會立刻有滑鼠移動訊息可取。取不到時就走到步驟 5 變成箭頭，下一次滑鼠訊息又把它設回十字，反覆發生就成了閃爍。至於新版 Windows 為什麼取不到，這裡沒有追到系統內部。

```asm
3024AE20  call esi                    ; PeekMessageW(&msg, 0, WM_NCMOUSEMOVE, WM_NCMOUSEMOVE, PM_REMOVE)
3024AE22  test eax, eax
3024AE24  jne  0x30029E37             ; 有訊息：正常處理
3024AE2A  cmp  dword ptr [0x30EE0944], ebx
3024AE30  jne  0x30029E4F             ; 函式結尾
3024AE36  jmp  0x303BFBCF             ; 設成箭頭，再跳到 0x30029E4F
```

修法是讓最後一行直接跳到 `0x30029E4F`（函式結尾），略過設成箭頭的動作，游標維持原樣：

```diff
-3024AE36  E9 94 4D 17 00     jmp 0x303bfbcf
+3024AE36  E9 14 F0 DD FF     jmp 0x30029e4f
```

| 檔案位移 | 原值 | 新值 |
|---|---|---|
| `0x24A237` | `94` | `14` |
| `0x24A238` | `4D` | `F0` |
| `0x24A239` | `17` | `DD` |
| `0x24A23A` | `00` | `FF` |

完整對照見 [EXCEL.EXE-cursor.diff](EXCEL.EXE-cursor.diff)。

## 測試結果

在測試用的 Excel 送合成滑鼠訊息，游標切換次數從約 145～187 次降到 0 次。只在一台 Windows 11 上測過，日常使用的效果還在觀察。

## 注意

- 自行修改前請先備份原檔，並核對 SHA-256。
- 改過之後，`EXCEL.EXE` 的 Microsoft 數位簽章會失效，防毒軟體或應用程式控管可能會警告或阻擋。
- Office 修復或更新可能會把檔案換回原版。
- 非官方修改，與 Microsoft 無關，風險自負。
