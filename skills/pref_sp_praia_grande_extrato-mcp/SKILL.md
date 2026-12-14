---
name: pref_sp_praia_grande_extrato-mcp
description: Skill da REST API do Prefeitura SP Praia Grande: Extrato de Débito Imobiliário na MCP.AI: 1 endpoint em /api/pref_sp_praia_grande_extrato. Prefeitura SP Praia Grande: Extrato de Débito Imobiliário, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Prefeitura SP Praia Grande: Extrato de Débito Imobiliário — REST API skill

Você tem acesso à **Prefeitura SP Praia Grande: Extrato de Débito Imobiliário** REST API na MCP.AI.

> Prefeitura SP Praia Grande: Extrato de Débito Imobiliário, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/pref_sp_praia_grande_extrato
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/pref_sp_praia_grande_extrato/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"inscricao":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/pref_sp_praia_grande_extrato/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `pref_sp_praia_grande_extrato_consultar`

Prefeitura SP Praia Grande: Extrato de Débito Imobiliário, consulta em fonte oficial. _(POST /api/pref_sp_praia_grande_extrato/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `inscricao` | string | Sim | Parâmetro de consulta "inscricao". |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_pref_sp_praia_grande_extrato` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
