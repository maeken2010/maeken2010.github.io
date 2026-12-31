# CLAUDE.md

このリポジトリは maeken2010 の個人ブログです。

## 技術スタック

- **静的サイトジェネレーター**: Hugo (v0.173.2)
- **テーマ**: PaperMod (git submodule: `themes/PaperMod/`)
- **ホスティング**: GitHub Pages
- **URL**: https://blog.maeken2010.dev/ (alias: https://maeken2010.github.io/)
- **デプロイ**: masterブランチへのpushで GitHub Actions が自動ビルド・デプロイ

## 画像の準備

ブログに画像を追加する前に、以下のスクリプトで変換・リサイズを行う。

```bash
# HEIC/PNG/JPG → JPG変換 + 長辺1280pxにリサイズ
./scripts/convert_images.sh static/images/YYYYMMDD/
```

- HEIC・PNG・JPG・JPEG が混在していても一括処理
- 長辺が1280pxになるようリサイズ（アスペクト比保持）
- 変換後、元のHEIC・PNGファイルは自動削除

## よく使うコマンド

```bash
# ローカルサーバー起動 (下書き含む)
hugo server -D

# ビルド
hugo --minify

# 新規記事作成
hugo new content/blog/YYYYMMDD.md
```

## ディレクトリ構成

```
content/blog/      # ブログ記事 (YYYYMMDD.md 形式)
static/images/     # 画像ファイル (日付ごとのサブディレクトリ)
themes/PaperMod/   # テーマ (git submodule)
layouts/partials/  # カスタムパーシャル
archetypes/        # 記事テンプレート
hugo.toml          # Hugo 設定ファイル
```

## 記事の書き方

### フロントマター (TOML形式)

```toml
+++
title = '記事タイトル'
date = 2026-01-01T00:00:00+09:00
images = ['/images/YYYYMMDD/1/cover.jpg']  # OGP画像 (任意)
+++
```

### 画像の配置

画像は `static/images/YYYYMMDD/` 以下に配置し、記事内では `/images/YYYYMMDD/filename.jpg` で参照する。

### X (Twitter) の埋め込み

`{{< x user="ユーザー名" id="ポストID" >}}` を使う。旧 `tweet` ショートコードは Hugo v0.156.0 で削除済みのため使わない。

### 記事の公開

フロントマターに `draft = true` がある場合は下書き扱いで公開されない。公開するには削除するか `draft = false` にする。

## 注意事項

- テーマ (`themes/PaperMod/`) は git submodule のため、直接編集しない
- Hugo をアップデートしたら `.github/workflows/hugo.yml` の `hugo-version` も同じバージョンに揃える
- `public/` ディレクトリは `.gitignore` に含まれており、GitHub Actions がビルドする
- 執筆には Obsidian を使用しているため `.obsidian/` ディレクトリが存在するが git 管理外
