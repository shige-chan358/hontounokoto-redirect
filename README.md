# hontounokoto-redirect

このリポジトリは、旧サイト **hontounokoto.com** の記事URLを新サイト **adventures-after60.com** の対応記事へ **301転送**するための、転送専用の Cloudflare Pages プロジェクトです。

## 背景

hontounokoto.com は Xserver(WordPress) 上で運用されていましたが、Xserver は2026年9月末に解約予定です。解約後もリンク切れを起こさないよう、転送機能だけをこの独立した Cloudflare Pages プロジェクトに移行しました。

## 中身

```
public/
├─ _redirects   ← 転送ルール本体（143件 × スラッシュあり/なし + catch-all）
├─ index.html   ← 転送に漏れたアクセス用のフォールバック（トップへ誘導）
└─ 404.html     ← 同上（404時のフォールバック）
```

ビルド工程はなく、静的ファイルをそのまま配信するだけです（Cloudflare Pages の設定：ビルドコマンドなし、出力ディレクトリ `public`）。

## 転送ルールの元データ

`public/_redirects` は `lifeafter60/redirects.csv`（143件、列は `source,target,code`）から生成しています。

## 記事を追加・変更した場合

1. `lifeafter60/redirects.csv` を更新する
2. そこから `public/_redirects` を再生成する（各ルールについてスラッシュあり/なしの2行 + 末尾に catch-all `/* https://adventures-after60.com/ 301`）
3. 再デプロイする

## 運用状況

- Xserver 解約予定：2026年9月末
- 本文中の画像（i0.wp.com/hontounokoto.com由来など）の移行は別タスクとして残っている
