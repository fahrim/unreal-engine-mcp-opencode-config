# Unreal Engine 5.8 MCP for OpenCode Config


This repository contains minimal configuration to connect the MCP server in **Unreal Engine** to **OpenCode**.

## Contents
- `opencode.json` → Unreal MCP configuration for OpenCode

## Installation Steps

1. Clone this repository or copy the files to your project.
2. Place the `opencode.json` file in the **root directory of your Unreal project**.
3. In Unreal Editor, enable the **Unreal MCP** plugin and turn on the **Auto Start Server** option.
4. Check the MCP server in OpenCode:

```bash
opencode mcp list
```

## opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "unreal-mcp": {
      "type": "remote",
      "url": "http://127.0.0.1:8000/mcp",
      "enabled": true
    }
  }
}
```

## Notes
- If the port number is different on the Unreal side (e.g., 13579), update the url accordingly.
- You can also use `type: "http"` if you prefer.
- To add multiple MCP servers, add new entries to the `mcp` object.


___

# TR: Turkish

Bu repository, **Unreal Engine**'deki MCP server'ını **OpenCode**'a bağlamak için minimal konfigürasyon içerir.

## İçerik
- `opencode.json` → OpenCode için Unreal MCP ayarı

## Kurulum Adımları

1. Bu repository'yi klonlayın veya dosyaları projenize kopyalayın.
2. `opencode.json` dosyasını **Unreal projenizin kök dizinine** yerleştirin.
3. Unreal Editor'da **Unreal MCP** plugin'ini aktif edin ve **Auto Start Server** seçeneğini açın.
4. OpenCode'ta MCP server'ını kontrol edin:

```bash
opencode mcp list
```

## opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "unreal-mcp": {
      "type": "remote",
      "url": "http://127.0.0.1:8000/mcp",
      "enabled": true
    }
  }
}
```

## Notlar

- Port numarası Unreal tarafında farklıysa (örneğin `13579`), `url` kısmını buna göre güncelleyin.
- İsterseniz `type: "http"` olarak da kullanabilirsiniz.
- Birden fazla MCP eklemek için `mcp` objesine yeni girdiler ekleyebilirsiniz.
