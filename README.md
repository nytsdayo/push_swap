# push_swap

42Tokyo の課題。2つのスタック（a / b）と制限された操作だけを使って、整数列をソートするプログラム。

## 構成

- `srcs/` — 本体。操作（`pa.c`, `pb.c`, `swap.c`, `rotate_r.c`, `rotate_rr.c` など）、要素数に応じたソート（`three_sort.c`, `four_to_six_sort.c`, `binary_radix_sort.c`）、引数処理（`set_args.c`）
- `includes/push_swap.h` — 宣言
- `Libft/` — 同梱した Libft
- `testsdir/` — テスト用コード
- `Makefile` — `push_swap` をビルドする（`test` ターゲットあり）

## 使い方

```sh
make
./push_swap 3 2 1 0
```

引数で与えた整数列を、使った操作名を1行ずつ出力しながらソートする。

## 解説

要素数で戦略を切り替える構成で、少数個は専用ソート、多数個は基数ソート（binary radix sort）を使う。Libft をコピー同梱しているため、Libft 本体リポジトリ側の修正は自動では反映されない。

## 解説資料

複数ページの解説資料: [docs/guide/README.md](docs/guide/README.md)
