## ステップ 3: ワークフローファイルにステップを追加する

_ワークフローにジョブを追加できてよかったです！ :dancer:_

ワークフローにはジョブがあり、ジョブにはステップがあります。それでは、ワークフローにステップを追加しましょう。

**ステップとは**: アクションステップは、ワークフロージョブが処理される際に、指定された順序で上から下へ実行されます。各ステップが成功しないと、次のステップは実行されません。

各ステップは、実行されるシェルスクリプト、または実行されるアクションへの参照で構成されます。ここで言うアクション（小文字の「a」）とは、再利用可能なコード単位を指します。アクションについては「[アクションの検索とカスタマイズ](https://docs.github.com/en/actions/learn-github-actions/finding-and-customizing-actions)」で詳しく説明していますが、ここではワークフローステップでシェルスクリプトを使用します。

ワークフローを更新して、新しいプルリクエストにコメントを投稿するようにします。[bash](https://en.wikipedia.org/wiki/Bash_%28Unix_shell%29) スクリプトと [GitHub CLI](https://cli.github.com/) を使用して行います。

### :keyboard: アクティビティ: ワークフローファイルにステップを追加します

1. `welcome-workflow` ブランチで作業中の状態で、`welcome.yml` ファイルを開きます。
1. ファイルの内容を次のように更新します。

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
steps:
- run: gh pr comment $PR_URL --body "Welcome to the repository!"
env:
GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
PR_URL: ${{ github.event.pull_request.html_url }}
```

**注:** 追加したステップでは、GitHub CLI (`gh`) を使用して、プルリクエストが開かれたときにコメントを追加します。GitHub CLI がコメントを投稿できるようにするために、`GITHUB_TOKEN` 環境変数を、ワークフロー実行時に作成されるインストールアクセストークンである `GITHUB_TOKEN` シークレットの値に設定しています。詳細については、「[自動トークン認証](https://docs.github.com/en/actions/security-guides/automatic-token-authentication)」を参照してください。`PR_URL` 環境変数を、新しく作成されたプルリクエストの URL に設定し、これを `gh` コマンドで使用します。

1. ワークフローエディターの右上にある [**Commit changes**] をクリックします。
2. コミットメッセージを入力し、変更をブランチに直接コミットします。
3. 約20秒待ってから、このページ（指示に従っているページ）を更新します。別のワークフローが実行され、このREADMEファイルの内容が次のステップの指示に置き換えられます。