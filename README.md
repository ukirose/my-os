# my-os

RISC-V 32bit (rv32i) 向けのベアメタル OS を、公開教材 [Writing an OS in 1,000 Lines](https://github.com/nuta/operating-system-in-1000-lines)（[日本語版](https://1000os.seiya.me/ja/)）をもとに、QEMU 上で実装している学習プロジェクトです。

## ビルドと実行

```bash
$ make run
```

ビルドと実行には LLVM（`clang`, `lld`）と `qemu-system-riscv32` が必要です。

## 構成

| コンポーネント | 動作モード | 役割 |
| :--- | :--- | :--- |
| `kernel/` | S-mode | カーネル本体（メモリ管理、プロセス管理、例外処理） |
| `shell/` | U-mode | ユーザープロセス（ファイルシステムがまだないため、ELF をカーネルに埋め込んで起動） |
| OpenSBI | M-mode | ファームウェア（SBI 経由でコンソール出力を提供） |

## 実行例

```text
$ make run

OpenSBI v1.5.1
...
Boot HART MEDELEG         : 0x00f0b509

Hello World!
ELF parsed successfully: entry point = 100001a
PANIC: trap.c:131: unexpected trap scause=f, stval=fffffffc, sepc=100001c
```

現時点では U-mode への遷移まで動作しています。最後の `PANIC` はユーザープロセス側で起きた Store ページフォルト（`scause=15`）で、ユーザー空間のスタックをまだ確保していないため発生しています。

## 実装状況

| 機能 | 状態 |
| :--- | :--- |
| ブートシーケンスと BSS のゼロクリア | 実装済み |
| SBI 経由のコンソール出力と `kprintf` | 実装済み |
| `PANIC` マクロ | 実装済み |
| 物理ページアロケータ | 実装済み（bump 方式。解放は未対応） |
| 例外ハンドラ | 実装済み |
| プロセス管理とコンテキストスイッチ | 実装済み |
| Sv32 ページテーブルとプロセスごとのアドレス空間 | 実装済み |
| ELF ローダと U-mode への遷移 | 実装済み |
| ユーザースタックの確保 | 未対応 |
| システムコール | 未着手 |
| ディスクドライバ、ファイルシステム | 未着手 |

## プロセスの状態

| 状態 | 説明 |
| :--- | :--- |
| `PROC_UNUSED` | 未使用のプロセススロット |
| `PROC_RUNNABLE` | 実行可能（スケジューラの切り替え対象） |

## 起動シーケンス

```text
OpenSBI がハードウェアを初期化
  -> boot            kernel.ld の指定により 0x80200000 に配置
  -> kernel_main
       BSS のゼロクリア
       例外ハンドラの登録        trap_init
       アイドルプロセスの生成    proc_init
       shell の ELF をロードしてユーザープロセスを生成
       yield でコンテキストスイッチ
  -> user_entry      sret で U-mode へ遷移
```

## 出典とライセンス

このリポジトリには、次のコードをもとにした部分があります。どれも MIT ライセンスです。著作権表示とライセンスの全文は [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) にあります。

| 出典 | もとにした部分 |
| :--- | :--- |
| [Writing an OS in 1,000 Lines](https://github.com/nuta/operating-system-in-1000-lines)（Seiya Nuta） | `kernel/` の起動処理、リンカスクリプト、SBI 呼び出し、`kprintf`、文字列関数、`PANIC`、例外処理、ページ割り当て、ページテーブル、プロセス管理とコンテキストスイッチ、U-mode への遷移 |
| [xv6](https://github.com/mit-pdos/xv6-public)（MIT） | `kernel/elf.h` の ELF ヘッダの構造体と定数 |
| [xv6-riscv](https://github.com/mit-pdos/xv6-riscv)（MIT） | `kernel/trap.c` の CSR を読み書きする関数、ページテーブルの型と定数の名前 |

教材は、シェルをフラットバイナリとして埋め込みます。このリポジトリでは ELF のまま埋め込み（`kernel/bootelf.S`）、プログラムヘッダを読んで配置します（`kernel/elf.c`）。この処理は教材にない部分です。
