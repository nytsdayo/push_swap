# 02. 構成 — push_swap

## 全体構成図

```mermaid
graph TD
    MAIN["main.c<br/>入口・エラー処理・ソート済み判定"] -->|set_args| SET["set_args.c<br/>検証 + 座標圧縮"]
    SET -->|Libft を使用| LIBFT["Libft/（同梱）<br/>ft_atoi / ft_calloc / ft_isdigit 等"]
    MAIN -->|t_stacks を渡す| DISPATCH["push_swap.c<br/>要素数で戦略を振り分け"]
    DISPATCH -->|2個| SWAPONLY["swap で sa"]
    DISPATCH -->|3個| THREE["three_sort.c"]
    DISPATCH -->|4〜6個| FOUR["four_to_six_sort.c"]
    DISPATCH -->|7個以上| RADIX["binary_radix_sort.c<br/>dispatch_to_b / restore_to_a"]
    THREE --> OPS["操作層"]
    FOUR --> OPS
    RADIX --> OPS
    SWAPONLY --> OPS
    OPS --> OP1["swap.c — sa / sb"]
    OPS --> OP2["pa.c / pb.c — push"]
    OPS --> OP3["rotate_r.c — ra / rb"]
    OPS --> OP4["rotate_rr.c — rra / rrb"]
    OP1 -->|ft_putendl_fd で名前を出力| OUT["標準出力（操作名の列）"]
    OP2 --> OUT
    OP3 --> OUT
    OP4 --> OUT
    ISSORT["ft_issort.c / ps_issort.c<br/>ソート済み判定"] --> MAIN
    ISSORT --> RADIX
```

## 構成要素

### データ構造（includes/push_swap.h）

- `t_stacks`: `int *stack_a`, `int *stack_b`, `size_a`, `size_b` をひとまとめにした構造体。スタックは int 配列で表現し、インデックス 0 が先頭（定数 `STACK_TOP`）
- しきい値定数: `SORT_THRESHOLD_TWO` (2), `SORT_THRESHOLD_THREE` (3), `SORT_THRESHOLD_SIX` (6) が戦略切り替えの境界
- `t_check_arg` / `t_loop`: 引数検証とループ変数の受け渡し用

### ファイルの役割

| ファイル | 役割 |
|---|---|
| `srcs/main.c` | 引数処理の呼び出し、エラー時の `Error\n` 出力と終了、ソート済みなら何もしない分岐、stack_b の確保 |
| `srcs/set_args.c` | 各引数の検証（符号・数字のみ・INT_MIN〜INT_MAX）と、重複チェックを兼ねた座標圧縮 |
| `srcs/push_swap.c` | 要素数で `three_sort` / `four_to_six_sort` / `binary_radix_sort` へ振り分けるディスパッチ |
| `srcs/three_sort.c` | 3要素専用ソート（a側・b側の3要素処理を持つ） |
| `srcs/four_to_six_sort.c` | 4〜6要素用。小さい要素を b へ退避し、3要素ソート後に戻す構成 |
| `srcs/binary_radix_sort.c` | 7要素以上用。ビットごとに b へ振り分け（`dispatch_to_b`）→ a へ戻す（`restore_to_a`）を繰り返す |
| `srcs/swap.c` | `sa` / `sb`。先頭2要素を入れ替え、操作名を出力 |
| `srcs/pa.c` / `srcs/pb.c` | b→a / a→b の push。配列の shift_up / shift_down で要素をずらす |
| `srcs/rotate_r.c` | `ra` / `rb`。先頭要素を末尾へ回す |
| `srcs/rotate_rr.c` | `rra` / `rrb`。末尾要素を先頭へ回す |
| `srcs/ft_issort.c` / `srcs/ps_issort.c` | 配列が昇順かどうかの判定 |
| `Libft/` | 同梱ライブラリ。検証・確保・出力で使用 |

### テスト

`testsdir/run_smoke_tests.py` が `make` を実行し、サンプル入力（ソート済み、逆順3件、5件、重複エラー）に対して出力を再生し、最終スタックがソート済みか、エラーが期待どおりかを確認する。
