# 2026-12-20 録画のメモリーの記録で、CRAM・VSRAM の偶数の長さの範囲を受け付ける

| 項目 | 値 |
|---|---|
| 上流基準 | `5702187402276e7f0aea2ad4e6784ffb187c8c10` |
| 独自コミット | [`b907afaca83fc653ea604f33db803e3c83ad0409`](https://github.com/akiyan/blastem/commit/b907afaca83fc653ea604f33db803e3c83ad0409) |
| 固定タグ | [`akiyan-2026-12-20-b907afa`](https://github.com/akiyan/blastem/tree/akiyan-2026-12-20-b907afa) |
| 直前の版 | `9ffba81b2f410b3d088fd9f51f9d6d8f47e93ed8`（タグ `akiyan-2026-12-13-9ffba81`） |
| Issue | [#31](https://github.com/akiyan/blastem/issues/31) |
| 検証環境 | Linux x86_64、SDL、GCC（`-O2 -flto`） |

`--record-memory` の範囲の検査を直しました。これまでは範囲の最初と最後のバイトを、それぞれ1バイトの `trace` の値として検査していました。`trace` は CRAM・VSRAM を奇数の位置から読む値を拒むので、最後のバイトが奇数の位置になる偶数の長さの範囲（`cram:0:32` など）はすべて起動時に失敗し、1バイト多い `cram:0:33` は通っていました。範囲の始めと終わりを空間の大きさと直接比べるようにし（`ctrl_v2.c` の `valid_memory_range`）、CRAM・VSRAM は偶数の位置から始まり、空間の中に収まる範囲を受け付けます。長さは奇数でもよく（これまで通っていた `cram:0:33` も同じに記録する）、ほかの空間で受け付ける範囲は変えていません。 [ヘッドレス録画](../docs/features/offline-recording.md#メモリーの記録--record-memory)

あわせて、範囲の終わりの位置を32ビットで計算して折り返していた点も直りました。前の版は `vram:0:0x100000000` を受け付けて、1フレームに0バイトを書いていました。この版では起動時に失敗します。

## きっかけ

メガドライブのソフトをゲームギアへ移植する作業で、SEGA ロゴのパレットが原典とフレームごとに合っているかを確かめるため、原典の CRAM を `--record-memory` で毎フレーム録ろうとしました。`cram:0:32` が失敗したので、`cram:0:33` で代用していました。

## 検証

- 前の版（9ffba81 の実行ファイル）とこの版で、fixture の60フレームの録画に24通りの指定を与えて比べました。
  - 前の版で失敗し、この版で通るようになった：`cram:0:32`、`cram:0:128`、`cram:2:2`、`cram:0x7E:2`、`vsram:0:80`、`vsram:0:128`。`cram:0:32` は 32 × 60 = 1,920 バイトを書き、`cram:0:128` は7フレーム目から fixture の ROM の色データと一致しました。
  - 前の版で通り、この版で失敗するようになった：`vram:0:0x100000000`（前の版は1フレームに0バイト）
  - どちらの版でも失敗する：`cram:1:2`、`cram:0:129`、`cram:0x7E:3`、`vsram:1:1`、`vsram:0:129`、`ram:0xFEFFFF:1`、`ram:0xFFFFFF:2`、`vram:0xFFFF:2`、`vdp_reg:0:25`、`z80_ram:0x1FFF:2`、`vram:0:0`
  - どちらの版でも通る指定（`cram:0:33`、`ram:0xFF0000:12,z80_ram:0x1000:1,vdp_reg:7:1`、`ram:0xFFFFFF:1`、`vram:0:0x10000`、`vdp_reg:0:24`、`z80_ram:0:0x2000`）は、`PREFIX.memory.bin` と JSON の `memory` が一致しました。
- メガドライブのソフトで、前の版の `cram:0:33` とこの版の `cram:0:32` を電源投入から600フレーム録り、各フレームの先頭32バイトがすべて一致しました（CRAM が変わったフレームは65）。WAV もバイト単位で一致しました。
- fixture の試験 `test_memory_record` に、`cram:0:128,vsram:0:80,cram:0x20:3` を60フレーム録り、ファイルが 60 × 211 バイトで最後のフレームの CRAM が ROM の色データと一致することと、不正な指定（`cram:1:2`、`cram:0:129`、`vsram:0x7F:1`、`vsram:0:129`、`vram:0:0x100000000`）が失敗することを足しました。
- 本体の Python 試験 `test_control_v2.py`・`test_offline_recording.py`・`test_wave_writer.py`・`test_vdp_dma_trace.py`（27件）が Xvfb 上で通り、`test_control_v2.py`（19件）が画面サーバーなしでも通りました（fixture は marsdev の m68k-elf binutils で作成）。`test_paths.py` は、この環境に `zstd.h` がないため、前の版と同じくコンパイルで止まります。Go の MCP 試験は、この環境に Go がないため GitHub Actions に任せました。

## 既知の制限

- `vsram` の上限は、これまでどおり `trace` と同じ128バイトです。メガドライブの VSRAM（40語、80バイト）より後ろの位置も受け付けます。
