# 01. 概要 — push_swap

## 目的

コマンドライン引数で与えられた整数列を、2つのスタックと決められた操作だけを使って昇順にソートするプログラムを作る。プログラム自体は並び替えた数列ではなく「使った操作名の列」を出力し、操作回数の少なさが評価対象になる。

## 要件（このリポジトリの実装から確認できる範囲）

- 実行形式: `./push_swap <整数> <整数> ...`。引数の順序がそのままスタック a の初期状態（先頭引数がスタックの先頭）
- 出力: 実行した操作名を1行ずつ標準出力へ（操作関数は `ft_putendl_fd(str, 1)` で名前を出す）
- この実装が実際に使う操作: `sa`, `sb`（swap）、`pa`, `pb`（push）、`ra`, `rb`（rotate）、`rra`, `rrb`（reverse rotate）
- 入力エラー時は標準エラーへ `Error\n` を書いて終了コード 1 で終わる（`main.c` の `put_error_and_exit`）。エラーになるのは次の場合:
  - 数値でない引数、符号だけの引数など形式が不正
  - int の範囲（INT_MIN〜INT_MAX）を超える値
  - 重複する値
- 引数がない場合（`argc < 2`）は何もせず終了コード 0 で終わる（`set_args.c`）
- すでにソート済みの場合は操作を一切出力しない（`main.c` が `ft_issort` で先に判定する）

## 提出物

| パス | 役割 |
|---|---|
| `srcs/` | 本体の `.c` 群（詳細は 02） |
| `includes/push_swap.h` | `t_stacks` 等の型とプロトタイプ、しきい値定数 |
| `Libft/` | 同梱した Libft（`ft_atoi`, `ft_calloc`, `ft_putendl_fd` 等を使用） |
| `Makefile` | Libft を先にビルドし、`push_swap` を生成 |
| `testsdir/run_smoke_tests.py` | ビルドとサンプル入力の実行、出力を再生してソート完了を確かめるスモークテスト |

## 使い方

```sh
make            # Libft をビルドしてから ./push_swap を生成
./push_swap 3 2 1 0
make clean      # .o を削除（Libft 側も）
make fclean     # 実行ファイルまで削除
make re         # 作り直し
```

Makefile には外部テスター（push_swap_tester）を一時的に取り込む `test` ターゲットもある。
