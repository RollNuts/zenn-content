---
title: "再現記録と、無料の資料"
free: true
---

本書の観測は次の固定版で確認しています。

| 対象 | 固定版 |
| --- | --- |
| Core | `2c6850617bacaaa5cd31e34a490983597a18086d` |
| 実習コード | `88024daf97fbc72426e3e1c59e50aa24c09d8f84` |
| Python | 3.12 |
| 検証した環境 | POSIX環境のmacOS、ローカルの合成repo |

通常実行と `python -O` の最適化実行の両方で、三つの対比と、意図的に不一致を作った検証を確認しました。期待値が違うのに成功扱いになる問題、要約フラグだけを信じて元のJSONの不整合を見逃す問題は、公開前のレビューで修正しています。これは今回の検査で確認できた範囲であり、未知の不具合がないという宣言ではありません。

実際に観測した値は、次の無料の記録へ対応します。

- [二つの修正案のJSON](https://github.com/RollNuts/zenn-content/blob/88024daf97fbc72426e3e1c59e50aa24c09d8f84/examples/repair-review/expected-output.json)
- [解析時点と共変更のJSON](https://github.com/RollNuts/zenn-content/blob/88024daf97fbc72426e3e1c59e50aa24c09d8f84/examples/repair-review/evidence-output.json)
- [実行手順と短い解説](https://github.com/RollNuts/zenn-content/blob/88024daf97fbc72426e3e1c59e50aa24c09d8f84/examples/repair-review/README.md)
- [CoreのローカルCLIの入力と制約](https://github.com/RollNuts/veripsa/blob/2c6850617bacaaa5cd31e34a490983597a18086d/docs/LOCAL_FILE_REVIEW.md)
- [既存の4ケース合成デモ](https://github.com/RollNuts/veripsa/tree/2c6850617bacaaa5cd31e34a490983597a18086d/examples/structural-overlap)
- [共変更の既存実装](https://github.com/RollNuts/veripsa/blob/2c6850617bacaaa5cd31e34a490983597a18086d/_cg_cochange.py)

## 作者と、制作の範囲

Veripsa Coreは、並行する開発で頻発するGitコンフリクトを減らしたいという問題から始まりました。その過程でコードグラフ、Co-change、保存・管理の仕組みが作られています。本書は、その一部を、第三者が手元で確かめて判断する学習へ使います。

本書の原稿作成、実習コード、レビュー、実行検証にはAIを活用しています。作者RollNutsが、ここに書かれた全操作や検証を手作業で実施したという説明はしていません。合成例の要求や、架空のレビュー文も、実運用の合意や顧客事例として提示しません。

作者の公開作品とその記録は[GitHubプロフィール](https://github.com/RollNuts)から確認できます。Coreのホスト型GitHub Appは停止中で、教材の購入や実行によって稼働するサービスではありません。Coreのコード利用は既存のBusiness Source License 1.1に従います。

今回の三実験は、一般的な検出精度、AIの見落とし削減、時間短縮、売上や利用実績を測ったものではありません。学習用に構成した対比と、実際に残した観測を、読み手が再実行して確認できることを基準にしています。
