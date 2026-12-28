# vivliostyle-slim-container-checkout

Vivliostyle CLI のコンテナイメージを GitHub Actions の `container:` に指定し、`actions/checkout` でこのリポジトリを取得して `vivliostyle build` を実行するワークフローです。push と手動実行で起動します。

## ジョブ

| ジョブ | イメージ | gzip | 実行ユーザー |
| --- | --- | --- | --- |
| `without-gzip (vivliostyle)` | `ghcr.io/u1f992/vivliostyle-slim:v11.6.1-0` | なし | イメージ既定の `vivliostyle` |
| `without-gzip (root)` | `ghcr.io/u1f992/vivliostyle-slim:v11.6.1-0` | なし | `root` |
| `with-host-gzip (vivliostyle)` | `ghcr.io/u1f992/vivliostyle-slim:v11.6.1-0` | あり | イメージ既定の `vivliostyle` |
| `with-host-gzip (root)` | `ghcr.io/u1f992/vivliostyle-slim:v11.6.1-0` | あり | `root` |
| `default-image (vivliostyle)` | `ghcr.io/vivliostyle/cli:11.6.1` | あり | イメージ既定の `vivliostyle` |
| `default-image (root)` | `ghcr.io/vivliostyle/cli:11.6.1` | あり | `root` |

`with-host-gzip` は、ランナーホストの `/usr/bin/gzip` をコンテナの同じパスに読み取り専用でマウントします。`default-image` のイメージは gzip と git を含みます。

各ジョブは次の順に実行します。

1. `actions/checkout@v7.0.1` でリポジトリを取得する
2. `vivliostyle build` で `manuscript.md` から PDF を生成する
3. 生成された PDF が空でないことを確認する
