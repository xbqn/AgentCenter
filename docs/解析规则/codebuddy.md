# codebuddy · CodeBuddy 会话解析规则

> 适配器 id `codebuddy`｜显示名 CodeBuddy｜存储形态 `JSONL`（新版）/ `SQLite`（旧版）｜解析家族 `codebuddy-jsonl`（旧库按文件类型走 `vscdb`）
> 依据：`core/adapters.mjs`（路径 / `listSessions` 的 `codebuddy-jsonl` 分支）、`core/parse.mjs`（`extractCodeBuddy` / `vscdb` 分支）、`core/conversation.mjs`（`timelineJsonl` 的 codebuddy 分支、`timelineVscdb`）

## 一句话用途

CodeBuddy 换过一次存储格式，适配器**两代都读**：新版把完整会话写成事件流 JSONL（正文、思考、工具调用齐全），旧版只有 SQLite 里的会话元信息。

## 存储位置

| 平台 | 新版（默认，2026-11 起） | 旧版（仍会被扫到） |
|---|---|---|
| Windows | `~\.codebuddy\projects\<项目slug>\<sessionId>.jsonl` | `%APPDATA%\CodeBuddy CN\codebuddy-sessions.vscdb`、`%APPDATA%\CodeBuddy\codebuddy-sessions.vscdb` |
| macOS | `~/.codebuddy/projects/<项目slug>/<sessionId>.jsonl` | `~/Library/Application Support/CodeBuddy CN/codebuddy-sessions.vscdb` |
| Linux | `~/.codebuddy/projects/<项目slug>/<sessionId>.jsonl` | `~/.config/CodeBuddy CN/codebuddy-sessions.vscdb` |

- `detect()` 取**第一个存在**的路径：新版目录存在就用它，否则退回旧库文件。
- 选中新版目录时，`listSessions` 会**额外**把适配器声明里的旧 `.vscdb` 会话补进来——升级 CodeBuddy 不会丢掉历史任务。
- `sessionId` = 文件名去掉 `.jsonl`；旧库的记作 `<库路径>#session=<id>`（注意扩展名在 `#` 之前，分派时必须先 `split('#')`）。
- 适配器根目录（中间文件基准）是 `~/.codebuddy`；`intermediates` 仍按旧版 IDE 目录统计 `blob_storage` / `Cache` / `Code Cache` / `GPUCache` / `Backups`。

## 文件格式（新版）

JSONL，一行一个**事件**（不是一条消息）。实测事件类型与数量级：

| `type` | 含义 | 解析方式 |
|---|---|---|
| `message` | 一条消息，`role` 为 `user`/`assistant` | `content[]` 里取 `input_text`（用户）/ `output_text`（助手） |
| `reasoning` | 模型思考 | 正文在 `rawContent[]` 中 `type=reasoning_text` 的 `text` |
| `function_call` | 工具调用 | `name` + `arguments`（JSON 字符串或对象） |
| `function_call_result` | 工具结果 | `output.type=text` 的 `output.text`；`status !== 'completed'` 视为失败 |
| `ai-title` | IDE 生成的会话标题 | `aiTitle` |
| `session-meta` / `context-usage` / `file-history-snapshot` / `acp-terminal-state` | 运行时元信息 | 忽略 |

代表行（截断）：

```json
{"type":"message","role":"user","timestamp":1730000000000,"sessionId":"<session-uuid>","cwd":"D:\\work\\demo",
 "content":[{"type":"input_text","text":"<system-reminder data-role=\"user-context\">…</system-reminder>"},
            {"type":"input_text","text":"把这个页面的报错信息加一个复制按钮"}]}
{"type":"message","role":"assistant","timestamp":1730000000001,"content":[{"type":"output_text","text":"我先确认路由文件里…"}]}
```

## 如何还原成对话

1. `parseJsonl` 逐行 `JSON.parse`（吞掉坏行）；超过一半行解析失败时记为错误，不影响整轮扫描。
2. 用户消息：拼接 `content[]` 中所有 `input_text`，**剔除** `<system-reminder …>…</system-reminder>`；剔除后为空的行直接丢弃。
   - 这一步是关键：IDE 把「工作区根目录、沙箱说明、工具回执」都塞进用户消息，不剔除会让任务标题变成一段工作区路径。
3. 助手消息：拼接 `output_text`。
4. 工具调用/结果**不计作消息轮次**，只累加到最近一条 user/assistant 上的 `toolCalls` / `toolError`（与 `claude-jsonl` 一致），避免工具回执把任务切成多段。
5. `reasoning` 不进入消息轮次（否则标题与活跃时长会被思考内容带偏）；回放时单独作为「思考」节点展示。
6. `cwd` / `sessionId` 取事件里出现的值；标题优先首条用户消息（`ai-title` 作为兜底写入 `session.title`）。

## 状态判定

与其它 JSONL 家族一致，走 `judgeStatus`：最后一个分段看文件 mtime（2 分钟内）与心跳，末条是助手正常收尾即 `completed`，工具报错未续跑记中断。旧版 `vscdb` 仍按库内 `status` 文本正则判定。

## 坑与注意

- **两代混合**：同一台机器可能同时存在新 JSONL 与旧 vscdb，任务列表会同时出现，`sourceFile` 不同但 `agentId` 都是 `codebuddy`。
- **`subagents/` 子目录**也含 JSONL，会被一并算作会话（属于 CodeBuddy 的子代理运行记录）。
- 用户消息里除 `system-reminder` 外还可能出现 `image_blob_ref` 块（图片引用），目前不解析，只忽略。
- 旧库仍只提供元信息：消息数/工具数为 0、`todos` 为空——这是数据形态，不是解析失败。
- 全程只读：不写源库、不 `VACUUM`、不移动会话文件。

## 引用方式

```
~/.codebuddy/projects/<项目slug>/<sessionId>.jsonl            # 新版
%APPDATA%\CodeBuddy CN\codebuddy-sessions.vscdb               # 旧版（只有元信息）
```

给编码 agent 的指令：这是 CodeBuddy 的会话记录。新版是事件流 JSONL（`type` 为 `message`/`reasoning`/`function_call`/`function_call_result`/`ai-title`），用户正文在 `message.content[].input_text`，需剔除其中的 `<system-reminder>` 注入块；助手正文在 `output_text`。旧版是 SQLite（`ItemTable`，`key like 'session:%'`），只有元信息，不要臆造对话正文。只读，不要写。