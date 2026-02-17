## ステップ 2: ワークフローファイルにジョブを追加する

_お疲れ様です！:tada: ワークフローファイルが追加されました！_

`welcome-workflow` ブランチの `welcome.yml` ファイルの各エントリの意味は次のとおりです。

- `name: Post welcome comment` はワークフローに名前を付けます。この名前はリポジトリの「アクション」タブに表示されます。
- `on: pull_request: types: [opened]` は、リポジトリで誰かがプルリクエストを開くたびにワークフローが実行されることを示します。
- `permissions` は、リポジトリを操作するためのワークフロー権限を割り当てます。
- `pull-requests: write` は、プルリクエストへの書き込み権限をワークフローに割り当てます。これはウェルカムコメントを作成するために必要です。

次に、実行するジョブを指定する必要があります。

**ジョブとは？**: ジョブとは、ワークフロー内の一連のステップで、同じランナー（ランナーとは、トリガーされるとワークフローを実行するサーバー）で実行されます。ワークフローにはジョブがあり、ジョブにはステップがあります。ステップは順番に実行され、互いに依存しています。このコースの後半で、ワークフローにステップを追加します。ジョブの詳細については、「[ジョブ](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#jobs)」を参照してください。

次のアクティビティでは、ワークフローに「ビルド」ジョブを追加します。利用可能な最も高速で低コストのジョブランナーとして、`ubuntu-latest` を指定します。このランナーを使用する理由について詳しくは、「[ワークフローファイルについて](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#understanding-the-workflow-file)」の記事の `runs-on: ubuntu-latest` 行のコード説明をご覧ください。

### :keyboard: アクティビティ: ワークフローファイルにジョブを追加する

1. 別のブラウザタブで、`welcome-workflow` ブランチにいることを確認し、`.github/workflows/welcome.yml` ファイルを開きます。
1. ファイルを編集し、内容を次のように更新します。

```yaml copy
name: Post welcome comment
on:
pull_request:
types: [opened]
permissions:
pull-requests: write
jobs:
build:
name: Post welcome comment
runs-on: ubuntu-latest
```

1. ワークフローエディターの右上にある「**Commit changes**」をクリックします。
1. コミットメッセージを入力し、変更内容を `welcome-workflow` ブランチに直接コミットします。
1. 約 20 秒待ってから、このページ（手順を実行しているページ）を更新します。別のワークフローが実行され、この README ファイルの内容が次のステップの指示に置き換えられます。