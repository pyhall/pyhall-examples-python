# pyhall-examples-python

Python worker examples and integrations for the [pyhall](https://pyhall.dev) ecosystem — a compliant implementation of the [Worker Class Protocol](https://workerclassprotocol.dev).

Users are encouraged to share their own integrations. Open a PR.

---

## Workers

| Example | Description |
|---|---|
| [`workers/hello_worker/`](workers/hello_worker/) | Minimal Python worker — routing rules, registry record, full-package structure |
| [`workers/mcp_interop/`](workers/mcp_interop/) | Expose a WCP worker as an MCP tool (Claude Desktop, Claude Code, Cursor, etc.) |

## Integrations

| Integration | Description |
|---|---|
| [`discord/`](discord/) | Discord lab setup — create governed channels and webhooks via the Discord API |

---

## Requirements

```bash
pip install pyhall-wcp
```

## Docs

[pyhall.dev/docs](https://pyhall.dev/docs/getting-started/)

## More examples

- [pyhall-examples-typescript](https://github.com/pyhall/pyhall-examples-typescript)
- [pyhall-examples-go](https://github.com/pyhall/pyhall-examples-go)

## License

Apache 2.0
