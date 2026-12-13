# 2026-12-13 録画の各フレームのメモリーの記録

| 項目 | 値 |
|---|---|
| 上流基準 | `5702187402276e7f0aea2ad4e6784ffb187c8c10` |
| 独自コミット | [`9ffba81b2f410b3d088fd9f51f9d6d8f47e93ed8`](https://github.com/akiyan/blastem/commit/9ffba81b2f410b3d088fd9f51f9d6d8f47e93ed8) |
| 固定タグ | [`akiyan-2026-12-13-9ffba81`](https://github.com/akiyan/blastem/tree/akiyan-2026-12-13-9ffba81) |
| 直前の版 | `a13fcdd562defe6dade52122544f3f1810e65ebf`（タグ `akiyan-2026-12-11-a13fcdd`） |
| Issue | [#30](https://github.com/akiyan/blastem/issues/30) |
| 検証環境 | Linux x86_64、SDL、GCC |

単体 CLI の録画に `--record-memory SPACE:ADDR:LEN[,...]` を足しました。指定した範囲のバイトを、録画の各フレームの後に `PREFIX.memory.bin` へ書き、JSON の `memory` に範囲を記録します。空間はフレームごとの値の記録と同じです（`ctrl_v2.c` の読み出しを共有）。 [ヘッドレス録画](../docs/features/offline-recording.md#メモリーの記録--record-memory)

## きっかけ

メガドライブのソフトの通し録画に、XGM Player 風のレベルメーターを添えるためです。YM2612・PSG は `--record-sound-log` の書き込みから描けますが、XGM2 ドライバーの PCM は Z80 が3チャンネルを混ぜて DAC に書くので、書き込みからはチャンネルごとの波を描けません。ドライバーが Z80 RAM に持つ各チャンネルの位置・残り・フラグと、ゲームが work RAM に持つマッパーの窓のページを毎フレーム録れば、ROM からその位置のサンプルを読んで描けます。

## 検証

- fixture の試験 `test_memory_record` を足しました（120フレーム、14バイト×120。カウンターが1フレームに1ずつ増え、A を押した31〜60フレームだけ入力の bit 6 が立ち、Z80 のループの値が動く。不正な指定と `--record` なしは失敗）。
- 本体の Python 試験は 27 件中 26 件が通りました。`test_paths.py` は、この環境に `zstd.h` がないため、前の版と同じくコンパイルで止まります。Go の MCP 試験は、この環境に Go がないため GitHub Actions に任せました（fixture は marsdev の m68k-elf binutils で作成）。
- メガドライブのソフト（XGM2 ドライバー）で、電源投入から本編の頭までの入力列を前の版（`3fcc4be` の実行ファイル）で録った録画と、この版で `--record-memory` を付けて録り直した録画の WAV が、頭の約17秒でバイト単位で一致しました（記録は出力を足すだけで、実行は変えない）。記録した PCM の状態から、効果音と半分の速さでループする環境音のチャンネルが読めました。
