# Instalação detalhada

Prefeitura SP Praia Grande: Extrato de Débito Imobiliário é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_pref_sp_praia_grande_extrato`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_pref_sp_praia_grande_extrato` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_pref_sp_praia_grande_extrato` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_pref_sp_praia_grande_extrato` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.pref_sp_praia_grande_extrato` (ou `servers.pref_sp_praia_grande_extrato` no VS Code) do config do cliente e reinicie.
