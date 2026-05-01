# MasterHttpRelay Render Exit Node

## Files

- `package.json`
- `server.js`

## Render settings

Create a Render **Web Service** from this GitHub repo.

Recommended settings:

```text
Name: masterhttprelay-exit
Runtime: Node
Branch: main
Build Command: npm install
Start Command: npm start
Instance Type: Free for test
```

Render will provide a URL like:

```text
https://masterhttprelay-exit.onrender.com
```

## Browser GET test

Open:

```text
https://YOUR-SERVICE.onrender.com/relay
```

Expected:

```json
{
  "ok": true,
  "service": "MasterHttpRelay Render Exit Node",
  "method": "GET",
  "hint": "Use POST with JSON body for relay requests."
}
```

## PowerShell POST test

```powershell
$body = @{
  k = "MRAMIRVAHEDI"
  u = "https://httpbin.org/get"
  m = "GET"
  h = @{}
} | ConvertTo-Json -Depth 10

Invoke-RestMethod `
  -Uri "https://YOUR-SERVICE.onrender.com/relay" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body `
  -TimeoutSec 90
```

Expected output has:

```text
s
h
b
```

## ChatGPT route test

```powershell
$body = @{
  k = "MRAMIRVAHEDI"
  u = "https://chatgpt.com/"
  m = "GET"
  h = @{
    "user-agent" = "Mozilla/5.0"
    "accept" = "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8"
  }
} | ConvertTo-Json -Depth 10

Invoke-RestMethod `
  -Uri "https://YOUR-SERVICE.onrender.com/relay" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body `
  -TimeoutSec 90
```

If `s` is `200`, it is promising.
If `s` is `403`, Render is blocked for ChatGPT.
