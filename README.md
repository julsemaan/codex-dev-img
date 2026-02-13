# codex-dev-img

A development **base image** intended for installing [OpenAI Codex](https://www.npmjs.com/package/@openai/codex) on top of it.

## What this image includes

This image starts from `node:25-bookworm` and installs common tooling used by Codex-driven workflows:

- Node.js (from base image)
- `curl`, `ca-certificates`, `clang-format`
- Go (latest stable at build time)
- `kubectl` (latest stable at build time)
- `rg` / ripgrep (latest release at build time)

## Example usage

Use this image as the base in your own Dockerfile, then install Codex:

```Dockerfile
FROM julsemaan/codex-dev-img:latest

RUN npm i -g @openai/codex

ENTRYPOINT ["codex", "--dangerously-bypass-approvals-and-sandbox"]
```

Reference implementation: [`codex-unleashed-safely.sh`](https://github.com/julsemaan/profile/blob/master/profile/codex-unleashed-safely.sh)
