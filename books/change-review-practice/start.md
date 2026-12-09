---
title: "固定版を取得し、実習を始める"
free: true
---

この教材はPOSIX環境、Git、Python 3.12を使います。Pythonの関数と引数、Gitの基本操作を理解している人を対象にしています。Windowsでの手順はこの教材の検証範囲に含めていません。

実習の実行には、追加のPythonパッケージ、DB、AIサービスの契約は必要ありません。最初のcloneにはGitHubへの通信を使い、その後の演習はローカルで行います。自分の仕事用repoや本番環境を、合成コードの実行先にはしません。

## 新しい作業ディレクトリを使う

既存の同名フォルダがない、新しい作業場所から次のブロック全体を実行してください。括弧はsubshellを作り、途中で失敗したときに以降へ進まないようにしています。既存のCoreを別の版へ切り替えるための手順ではありません。

```sh
(
set -eu
git clone https://github.com/RollNuts/veripsa.git veripsa-review-lab
git -C veripsa-review-lab checkout --detach 2c6850617bacaaa5cd31e34a490983597a18086d
git clone https://github.com/RollNuts/zenn-content.git zenn-review-lab
git -C zenn-review-lab checkout --detach 88024daf97fbc72426e3e1c59e50aa24c09d8f84
python3.12 --version
git --version
)
```

どちらも公開コードです。取得・実行するコードの信頼性を確認してから進めてください。Coreの内部ヘルパーも使うため、Coreはこの固定版に結び付けています。安定した公開APIを想定した教材ではありません。

## 解答を見る前に

実習ごとの設問へ先に答えます。予想が外れたときも消さず、観察後に理由を追記してください。結果を先に暗記するより、何を根拠に判断を変えたかを残すためです。

最初は修正を二案比べます。

```sh
python3.12 -B zenn-review-lab/examples/repair-review/lab.py --core veripsa-review-lab
```

次に、解析時点と共変更の二つの対比を実行します。

```sh
python3.12 -B zenn-review-lab/examples/repair-review/evidence_lab.py --core veripsa-review-lab
```

二つ目のJSONには、`time_bases` と `more_coedits` の両方が入ります。観測した値は各章で読みます。CLIが非ゼロで終了したら、成功データとして採点せず準備へ戻ってください。

検証器は次のとおりです。

```sh
python3.12 -B zenn-review-lab/examples/repair-review/verify.py --core veripsa-review-lab
python3.12 -B zenn-review-lab/examples/repair-review/verify_evidence.py --core veripsa-review-lab
```

Gitの実行ファイルを指定したい場合は、各実習・検証コマンドへ `--git /path/to/git` を追加できます。存在しないパスや動作しないGitを、成功の空データとして扱うことはありません。

## 何を実行するか

実習は信頼する固定版Coreと、生成した合成Pythonコードを実行します。生成・編集・実行は一時ディレクトリ内で行い、演習終了時に片付けます。任意のrepoを安全に実行するsandboxではありません。

二つ目の演習ではCoreの `tools.review_file` も使います。このCLI自体は対象のソースを解析し、対象アプリを実行しません。105を観測する実行確認は、実習が別に行います。

CoreのHEADとclean状態を前後で確認しますが、これは完全な改ざん検証や原子的snapshotの保証ではありません。指定版の信頼できるcloneを使い、同時に書き換える処理を止めてください。自分のrepoへ移るときは、「自分の変更へ、根拠を引き継ぐ」章で、実行を伴わないCLIと解析出力の扱いを改めて確認します。

## 購入前に確認できるもの

演習コード、実行条件、簡潔な答え合わせは[公開リポジトリ](https://github.com/RollNuts/zenn-content/tree/88024daf97fbc72426e3e1c59e50aa24c09d8f84/examples/repair-review)にあります。コードを使うために本書を購入する必要はありません。

無料版にも設問と短い自己確認があります。本書では、そこから誤答別の診断、レビュー文の書き直し、要求を変える再考、計算の読解、項目別の自己採点へ進み、実際の変更へ引き継ぐまでを一巡します。入力と実行環境が合うか、公開コードで先に確認できます。
