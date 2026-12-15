# Tyk AI Studio extras

Optional Python services that can sit next to [Tyk AI Studio](https://github.com/TykTechnologies/ai-studio).
They are community extras: Tyk AI Studio does not need them, and they are not
part of the supported product.

| Directory | What it does | Image |
|-----------|--------------|-------|
| [`reranker/`](reranker/) | Reranks query/passage pairs with `BAAI/bge-reranker-large` (`POST /rerank`). | `tykio/reranker_cpu` |
| [`transformer_server/`](transformer_server/) | Serves Hugging Face models: OpenAI-style `/v1/embeddings` and `/v1/summarize`. | `tykio/transformer_server_cpu` |
| [`transformer-host/`](transformer-host/) | An older variant of the transformer server. Built and scanned, not published. | none |

Each directory has a `dockerfile.cpu` and a `dockerfile.gpu`, and pins every
Python dependency in `requirements.txt`.

## Building

```bash
docker build -f reranker/dockerfile.cpu -t reranker:dev reranker
```

## CI and releases

`.github/workflows/python-extras.yml` builds every image on each pull request
and push to `main`, and fails on a fixable High or Critical Trivy finding.
Pushing a tag `extras-vX.Y.Z` also publishes `tykio/reranker_cpu` and
`tykio/transformer_server_cpu` as `vX.Y.Z` and `latest` (linux/amd64 and
linux/arm64). Publishing needs the `DOCKER_USERNAME` and `DOCKER_PASSWORD`
repository secrets.

## History

This code lived in the `ai-studio` repository under `extra/` and
`utils/transformer-host/` until December 2026. Its history was carried over.

## License

[GNU Affero General Public License v3](LICENSE.md), the same as Tyk AI Studio.
