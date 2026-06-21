# pipeline-playground

Ephemeral execution sandbox for **[pedramcv.me](https://pedramcv.me)** — the Live Pipeline Playground.

When a visitor edits code on the site and chooses the **GitHub Actions** engine, their
program is dispatched here and runs on a real GitHub‑hosted runner. The real run status and
output are streamed back into the site's animated pipeline. This repo holds no application
code of its own — only the workflow that safely runs untrusted submissions.

## How it works

```
visitor → pedramcv.me → proxy (holds scoped token) → workflow_dispatch → this workflow
                                   ▲                                            │
                                   └──────────── POST /api/result ◀─────────────┘
```

1. The site's proxy (on the origin server, the token never touches the browser) dispatches
   [`playground.yml`](.github/workflows/playground.yml) with the language, a `nonce`, and the
   program **base64‑encoded**.
2. The workflow decodes the program and runs it inside a locked‑down container.
3. The final step posts the captured output + exit code back to `https://pedramcv.me/api/result`,
   authenticated with a callback secret.

## Security model

Anonymous, arbitrary code execution is a real abuse surface, so it is contained on every side:

| Control | Detail |
| --- | --- |
| **No network** | `docker run --network none` — submissions cannot mine, scan, call home, or exfiltrate. |
| **Resource caps** | `--memory=256m --cpus=1 --pids-limit=128`, read‑only rootfs, 16 MB `/tmp`. |
| **Time limit** | `timeout -s KILL 20` inside the container; `timeout-minutes: 3` on the job. |
| **No secrets in reach** | `permissions: {}`; the callback secret is only used in a step that runs **after** the sandbox, never inside it. |
| **No script injection** | Every untrusted input is read via `env:`, never interpolated into a shell script; code travels as base64. |
| **Serialized** | A global `concurrency` group means runs never fan out across runners. |
| **Rate limited upstream** | The proxy enforces per‑IP limits, a global concurrency cap, and a daily quota before anything is dispatched. |

## Notes

- Output is truncated to 16 KB.
- `124` (timeout) and `137` (OOM / killed) are surfaced as a friendly message.
- Public repository → GitHub Actions minutes on standard runners are free.

License: [MIT](LICENSE).
