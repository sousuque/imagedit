# Imagedit メモ

## 公開先

- https://imagedit.sousuque.com （GitHub Pages、`main` ブランチの直下を公開）
- DNS は Cloudflare の CNAME `imagedit` → `sousuque.github.io`（プロキシはオフ）

## CNAME ファイルについて

- リポジトリにある `CNAME` ファイルは、GitHub がカスタムドメインを設定したときに自動で追加したもの（2026-12-18）。
- **消したり書き換えたりしないこと。** 消すと imagedit.sousuque.com で開けなくなる。

## 作業を始める前に

- GitHub 側に、手元にないコミットが増えていることがある（上の CNAME の追加など）。
- 作業を始める前に `git pull` で最新を取り込んでから、その上にコミットする。
- 取り込まずに push すると拒否される。force push で上書きはしない。
