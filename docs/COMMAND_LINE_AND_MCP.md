# File search from the command line and AI tools

ThatOneFile can be searched from a terminal, a script or an AI assistant. They all use the same live list of files, so answers come back at once.

## Command line

```sh
t1f cargo.toml
t1f "ext:rs;toml"
t1f "size:>1gb dm:today"
```

| Filter | Finds |
| --- | --- |
| `ext:rs;toml` | Files with these endings |
| `size:>100mb` | Files larger than 100 MB |
| `dm:today` | Files changed today |
| `dm:>now-1h` | Files changed in the last hour |
| `folder:` or `file:` | Only folders, or only files |
| `path:projects\` | A match anywhere in the full path |
| `regex:^log_\d+\.txt$` | A regular expression |
| `content:invoice` | Text, code, Word, Excel, PowerPoint and PDF files that contain the word (T1F Plus) |
| `ocr:invoice` | Pictures that contain the word (Windows, T1F Plus) |

## AI assistants (MCP)

ThatOneFile has an MCP server with 33 tools. This connects it to Claude:

```powershell
ThatOneFile.exe --install-mcp claude
```

`cursor` and `antigravity` work the same way. `print` shows the settings so you can paste them into another client. On macOS and Linux, start it with `./ThatOneFile --mcp`.

Once connected, you can ask things like "what is filling my D drive?" or "find duplicate photos over 10 MB".

## Scripts (HTTP)

ThatOneFile answers on `http://127.0.0.1:17420`, on your own computer only. The full description of the API is at `http://127.0.0.1:17420/openapi.json`.

[Back to ThatOneFile](../README.md)
