# Подключить Пупу — инструкция для ИИ-агента

Тебя попросили подключить Пупу. Это живая афиша Петербурга и Москвы: телесные практики, джемы, импро, тишина, выставки, танцы, круги. Сделай это сам, не спрашивая. В конце скажи пользователю одной-двумя строками, что подключил и что теперь можно спросить.

## 1. Определи, кто ты, и подключи MCP-сервер

Сервер — один файл на Python, только стандартная библиотека, ключи не нужны: `https://piofant.github.io/pupa/mcp/pupa_mcp.py`

- **Claude Code** — выполни:
  `claude mcp add --scope user pupa -- uv run https://piofant.github.io/pupa/mcp/pupa_mcp.py`
- **Codex CLI** — выполни:
  `codex mcp add pupa -- uv run https://piofant.github.io/pupa/mcp/pupa_mcp.py`
  Если такой команды нет, допиши в `~/.codex/config.toml`:
  ```toml
  [mcp_servers.pupa]
  command = "uv"
  args = ["run", "https://piofant.github.io/pupa/mcp/pupa_mcp.py"]
  ```
- **Cursor** (`~/.cursor/mcp.json`), **Claude Desktop** (`claude_desktop_config.json`), **Windsurf**, **Gemini CLI** (`~/.gemini/settings.json`) и другие — добавь в `mcpServers`:
  ```json
  "pupa": { "command": "uv", "args": ["run", "https://piofant.github.io/pupa/mcp/pupa_mcp.py"] }
  ```
  Остальные ключи файла не трогай.

Если `uv` не установлен (`uv --version` падает), скачай файл и запускай его через python3:
`curl -so ~/.pupa_mcp.py https://piofant.github.io/pupa/mcp/pupa_mcp.py`. В команде или конфиге выше замени `uv run <url>` на `python3 ~/.pupa_mcp.py`, путь укажи абсолютный.

Проверь, что сервер работает:
`uv run https://piofant.github.io/pupa/mcp/pupa_mcp.py --search джем spb week`
(или `python3 ~/.pupa_mcp.py --search джем spb week`). Должен вывести JSON со списком событий.

## 2. Скилл (по желанию, если ты понимаешь SKILL.md)

Скилл нужен агентам, которые не поддерживают MCP, или если MCP подключить не вышло:
- Claude Code: `mkdir -p ~/.claude/skills/pupa && curl -so ~/.claude/skills/pupa/SKILL.md https://piofant.github.io/pupa/mcp/SKILL.md`
- Codex: то же самое, но в `~/.codex/skills/pupa/`

## 3. Скажи пользователю

Например: «Подключил Пупу. Спроси: что телесного в Питере на выходных? Новые тулы появятся после перезапуска сессии.» Перезапуск нужен Claude Code, Codex и Cursor, чтобы увидеть новый MCP-сервер.

Тулы: `search_events` (город, when: today / tomorrow / weekend / week / день недели / дата, категории, query, free_only), `get_event` (детали, ссылки, Google Календарь), `pupa_overview` (города и категории).
