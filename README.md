# Extension Craft 更新通知

CurseForgeのMODパック [Extension Craft](https://www.curseforge.com/minecraft/modpacks/extension-craft) (Project ID: `1600089`) の更新を3時間おきにチェックして、新しいファイルが出たらDiscordに通知するGitHub Actionsワークフロー。

## 仕組み

1. `.github/workflows/check-update.yml` が3時間おきに実行される
2. CurseForge APIで最新の `fileId` を取得
3. リポジトリ内の `state.json` に保存された前回の `fileId` と比較
4. 変わっていたら Discord Webhook に通知 → `state.json` を更新して自動コミット

初回実行時(`state.json` の `fileId` が `null` のとき)は記録だけして通知しない。

## セットアップ手順

### 1. CurseForge APIキーを取得

1. [console.curseforge.com](https://console.curseforge.com/) にログイン(無料)
2. 左メニューの **API Keys** からキーをコピー

### 2. Discord Webhookを作成

1. 通知したいDiscordチャンネルの **設定 → 連携サービス → ウェブフック**
2. ウェブフックを作成してURLをコピー

### 3. GitHubリポジトリを作成してpush

```bash
cd extension-craft-notifier
git init
git add .
git commit -m "init"
gh repo create extension-craft-notifier --private --source=. --push
# ghコマンドがなければGitHub上でリポジトリを作ってgit remote add + git push
```

### 4. Secretsを登録

リポジトリの **Settings → Secrets and variables → Actions → New repository secret** で2つ登録:

| Name | 値 |
|---|---|
| `CF_API_KEY` | CurseForgeのAPIキー |
| `DISCORD_WEBHOOK_URL` | DiscordのWebhook URL |

### 5. 初回実行

**Actions** タブ → **Extension Craft 更新チェック** → **Run workflow** で手動実行。
これで現在のfileIdが `state.json` に記録されて、以降は更新があったときだけ通知が飛ぶ。

## 監視対象を変えたいとき

`check-update.yml` の `PROJECT_ID` と `PROJECT_URL` を書き換えるだけ。
