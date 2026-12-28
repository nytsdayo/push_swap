# 04. 技術一覧 — push_swap

| 技術 | この課題での使われ方 |
|---|---|
| スタック操作（制限つき命令セット） | `sa`/`sb`（先頭2要素の交換）、`pa`/`pb`（スタック間の移動）、`ra`/`rb`（先頭を末尾へ）、`rra`/`rrb`（末尾を先頭へ）だけが使える操作。この実装が使うのはこの8種 |
| 配列によるスタック表現 | `t_stacks` の `int *stack_a` / `stack_b` と要素数。インデックス 0 を先頭とし、push は要素シフトで実現 |
| 座標圧縮 | 値を「小さい順の順位（0〜n-1）」に置き換える。重複検出と基数ソートの下準備を兼ねる（`set_args.c` の `check_duplicates_and_compression`） |
| 二進基数ソート（binary radix sort） | 圧縮後の値をビット列とみて、下位ビットから1ビットずつ 0/1 で振り分ける安定ソート（`binary_radix_sort.c`） |
| 要素数による戦略分岐 | 2個・3個・4〜6個・7個以上で別アルゴリズムを使い分け、操作回数を抑える |
| 入力検証 | 符号と数字のみ許可、`long long` で蓄積しながら INT_MIN〜INT_MAX の範囲を逐次チェック（`validate_argument`） |
| Libft の再利用 | 同梱した Libft の `ft_atoi`, `ft_calloc`, `ft_isdigit`, `ft_issign`, `ft_putendl_fd`, `ft_strncmp` 等を使用 |
