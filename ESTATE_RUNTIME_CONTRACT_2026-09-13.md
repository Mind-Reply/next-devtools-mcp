# Next DevTools MCP — Estate Runtime Contract

Status: KEEP AS TOOL / RESEARCH-INTEGRATION SURFACE.

The repository is a Next.js development-tools MCP server. Its manifest exposes build, test, E2E and typecheck workflows and publishes a CLI entrypoint from `dist/index.js`.

Use it as developer tooling for the MindReply/A11-K engineering control plane; do not duplicate production business logic here. Any integration must preserve the upstream repository provenance and pass its existing typecheck/test/build contract.

No production routing, credentials, DNS or billing changes are authorized by this file.
