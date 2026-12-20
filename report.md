# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

```bash
cd starter
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python server.py --host 127.0.0.1 --port 8000
```

```bash
url=http://127.0.0.1:8000/mcp
accept='Accept: application/json, text/event-stream'
version='MCP-Protocol-Version: 2025-11-25'
```

### `initialize`

```bash
curl -sS "$url" -H "$accept" \
  --json '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5","version":"1.0"}}}'
```

```json
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### `notifications/initialized`

```bash
curl -sS -i "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 20:50:53 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### `tools/list`

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

### `tools/call`

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

`inputSchema.properties = {}` → `arguments = {}`

## 6. Поиск аудитории на localhost

### Вывод тестов

```bash
cd starter
```

```text
source .venv/bin/activate
python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Список инструментов после регистрации поиска

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### `orbit`

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### `ORBIT`

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

### Мои команды сборки и запуска

```bash
cd starter
docker build -t hw5-mcp .
docker run -d --rm --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp
```

```text
91d945d9c5d2b3b4ae0aedf5ee58f66565c696b2f2f8f14b97b7887eacba8adf
```

### Вывод одного сеанса на ВМ

```bash
docker ps --filter name=hw5-mcp
```

```text
CONTAINER ID   IMAGE     COMMAND                  CREATED        STATUS        PORTS                      NAMES
91d945d9c5d2   hw5-mcp   "python server.py --…"   1 second ago   Up 1 second   127.0.0.1:8000->8000/tcp   hw5-mcp
```

```bash
url=http://127.0.0.1:8000/mcp
accept='Accept: application/json, text/event-stream'
version='MCP-Protocol-Version: 2025-11-25'
```

```bash
curl -sS "$url" -H "$accept" \
  --json '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5","version":"1.0"}}}'
```

```json
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

```bash
curl -sS -i "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 20:56:48 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

```bash
curl -sS "$url" -H "$accept" -H "$version" \
  --json '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
docker stop hw5-mcp
```

```text
hw5-mcp
```
