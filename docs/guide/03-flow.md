# 03. 処理の流れ — push_swap

## 全体の流れ

```mermaid
flowchart TD
    A["./push_swap 引数列"] --> B{"argc < 2 ?"}
    B -->|Yes| Z0["何もせず終了 (0)"]
    B -->|No| C["set_args: is_valid_args<br/>符号・数字のみ・INT範囲を検証"]
    C --> D{"形式が不正?"}
    D -->|Yes| ERR["標準エラーへ Error を出力し<br/>終了コード 1"]
    D -->|No| E["ft_atoi で int 配列化"]
    E --> F["check_duplicates_and_compression<br/>重複チェック + 座標圧縮（順位化）"]
    F --> G{"重複あり?"}
    G -->|Yes| ERR
    G -->|No| H{"ft_issort: ソート済み?"}
    H -->|Yes| Z1["操作を出さず終了 (0)"]
    H -->|No| I["stack_b を確保し push_swap へ"]
    I --> J{"要素数"}
    J -->|2| K["先頭2要素が逆順なら sa"]
    J -->|3| L["three_sort"]
    J -->|4〜6| M["four_to_six_sort<br/>小さい要素を b へ退避 → 3要素ソート → 戻す"]
    J -->|7以上| N["binary_radix_sort<br/>ビットごとに振り分けと復元"]
    K --> O["操作名の列が標準出力へ"]
    L --> O
    M --> O
    N --> O
    O --> P["メモリを解放して終了 (0)"]
```

## binary_radix_sort の流れ

```mermaid
flowchart TD
    A["bit = 0, bit_size = 要素数のビット長<br/>(get_bit_size)"] --> B{"bit < bit_size かつ<br/>a が未ソート?"}
    B -->|Yes| C["dispatch_to_b: a の全要素を見る<br/>bit 目が 1 → ra で残す<br/>bit 目が 0 → pb で b へ"]
    C --> D["restore_to_a: b の全要素を見る<br/>次のビットが 0 → rb で後回し<br/>それ以外 → pa で a へ戻す<br/>（最終ビットでは全て pa）"]
    D --> E["bit++"]
    E --> B
    B -->|No| F["完了"]
```

## ポイント

- 入力: コマンドライン引数。出力: 操作名の列（数列そのものは出力しない）
- エラー分岐は前処理に集中している。検証（`is_valid_args`）→ 変換 → 重複チェックの順で、どれかで落ちれば `Error\n` を標準エラーへ出して終了する。本体ソートに入ってからのエラー分岐はない
- 座標圧縮後の値は 0 〜 要素数-1 の順位になるため、基数ソートは負数を扱わずに済む
- `binary_radix_sort` は各ビットの処理前に `ft_issort` を確認し、途中でソートが完了したら残りのビットを回さない
