# vivliostyle-slim-container-checkout

`ghcr.io/u1f992/vivliostyle-slim:v11.6.1-0` を GitHub Actions の `container:` に指定し、`actions/checkout` でこのリポジトリを取得して `vivliostyle build` を実行するワークフローです。push と手動実行で起動します。

## ジョブ

| ジョブ | gzip | 実行ユーザー |
| --- | --- | --- |
| `without-gzip (vivliostyle)` | なし | イメージ既定の `vivliostyle` |
| `without-gzip (root)` | なし | `root` |
| `with-host-gzip (vivliostyle)` | あり | イメージ既定の `vivliostyle` |
| `with-host-gzip (root)` | あり | `root` |

`with-host-gzip` は、ランナーホストの `/usr/bin/gzip` をコンテナの同じパスに読み取り専用でマウントします。

各ジョブは次の順に実行します。

1. `actions/checkout@v7.0.1` でリポジトリを取得する
2. `vivliostyle build` で `manuscript.md` から PDF を生成する
3. 生成された PDF が空でないことを確認する
