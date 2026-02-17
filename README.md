<header>

# GitHub Actions へようこそ

_GitHub Actions ワークフローを作成して実行しましょう。_

</header>

## ステップ 1: ワークフローファイルを作成する

_「Hello GitHub Actions」へようこそ！ :wave:_

**_GitHub Actions_ とは？**: GitHub Actions は、チームのソフトウェアワークフローのほぼすべての側面を自動化できる柔軟な方法です。テストの自動化、継続的なデプロイ、コードレビュー、問題やプルリクエストの管理など、さまざまな機能を備えています。さらに優れた点は、これらのワークフローがリポジトリにコードとして保存され、チーム間で簡単に共有・再利用できることです。詳細については、以下のリソースをご覧ください。

- GitHub Actions の機能ページについては、[GitHub Actions](https://github.com/features/actions) をご覧ください。
- 「GitHub Actions」のユーザードキュメントについては、[GitHub Actions](https://docs.github.com/actions) をご覧ください。

**_ワークフロー_ とは？**: ワークフローとは、1 つ以上のジョブを実行する、設定可能な自動化プロセスです。ワークフローは `.github/workflows` ディレクトリ内の特別なファイルで定義され、選択したイベントに基づいて実行されます。この演習では、`pull_request` イベントを使用します。

- ワークフロー、ジョブ、イベントの詳細については、「[GitHub Actions を理解する](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)」を参照してください。
- `pull_request` イベントを使用する前に詳細を知りたい場合は、「[pull_request](https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads#pull_request)」を参照してください。

開始するために、新しいリポジトリで Actions ワークフローを実行し、作業用の `welcome-workflow` というブランチを作成しました。

### :keyboard: アクティビティ: ワークフローファイルの作成

1. 新しいブラウザタブを開き、同じリポジトリに移動します。次に、このタブの指示を読みながら、2つ目のタブの手順を実行します。
1. プルリクエストを作成します。このプルリクエストには、このコースのこのパートで行うすべての変更が含まれます。

[**Pull Requests**] タブをクリックし、[**New pull request**] をクリックして、`base: main` と `compare:welcome-workflow` を設定し、[**Create pull request**] をクリックして、もう一度 [**Create pull request**] をクリックします。

1. [**Code**] タブに移動します。
1. [**main**] ブランチのドロップダウンから、[**welcome-workflow**] ブランチをクリックします。
1. `.github/workflows/` フォルダに移動し、[**Add file**] を選択して [**Create new file**] をクリックします。
1. 「**ファイル名**」フィールドに「welcome.yml」と入力します。
1. 「welcome.yml」ファイルに以下の内容を追加します。

```yaml copy
name: Post welcome comment
on:
pull_request:
types: [opened]
permissions:
pull-requests: write
```

1. 変更をコミットするには、「**Commit changes**」をクリックします。
2. コミットメッセージを入力し、「**Commit directly to the welcome-workflow branch**」を選択して、「**Commit changes**」をクリックします。
3. 約 20 秒待ってから、このページ（手順を実行しているページ）を更新します。リポジトリ内の別の Actions ワークフロー（作成したワークフローではありません）が実行され、この README ファイルの内容が次のステップの指示に自動的に置き換えられます。

<footer>

---

&copy; 2023 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

</footer>
