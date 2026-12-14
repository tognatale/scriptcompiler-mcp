# ScriptCompiler MCP server

Control your sex toy from Claude, ChatGPT or any MCP app. Ask for a motion in plain words and your toy plays it. Say stop and it stops.

It is free and needs no account. Adults 18+ only.

```
https://mcp.scriptcompiler.com/mcp
```

## Toys

| Toy | What the AI needs |
|---|---|
| The Handy | Connection key from the Handy app |
| Autoblow, VacuGlide | Device token from the maker's app |
| Kiiroo KEON, Kiiroo ProWand, OSSM, Lovense | Device ID from ToyController.com |

For a Bluetooth toy, open [toycontroller.com/controller](https://toycontroller.com/controller) in Chrome or Edge, or Bluefy on iPhone. Pair the toy there and copy the Device ID. Keep the page open while it plays.

Anyone with your key, token or Device ID can move your toy. Share it only in chats you trust.

## Add to Claude

1. Open Customize, then Connectors.
2. Click Add, then Add custom connector.
3. Name it ScriptCompiler, paste the address and click Continue.

## Add to ChatGPT

1. Open Plugins in the left sidebar.
2. Click Add, then Add custom MCP server.
3. Paste the address and set Authentication to No authentication.
4. Click Create as a plugin.

## Add to Claude Code

```sh
claude mcp add --transport http scriptcompiler https://mcp.scriptcompiler.com/mcp
```

## Other apps

```json
{
  "mcpServers": {
    "scriptcompiler": { "url": "https://mcp.scriptcompiler.com/mcp" }
  }
}
```

## What to ask

* Slow, deep strokes for two minutes on my Handy. My connection key is ...
* Build up from slow to fast over five minutes.
* Play this funscript.
* Make a funscript I can download.

The AI can also edit the script you have open in the [ScriptCompiler](https://scriptcompiler.com) editor.

## Help

* [Setup with pictures](https://scriptcompiler.com/help/devices/mcp-server/)
* [Bluetooth toys on ToyController.com](https://toycontroller.com/help/ai-control)
* support@scriptcompiler.com

Made by Bliss Online Entertainment Inc.
