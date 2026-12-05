# Turbo Soccer

Painel para **Turbo Soccer** (Roblox). Predição de bola, ESP, bot Nexto, auto-queue.

## Instalar

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yCheatersCompany/TurboSoccerKeySystem/main/TurboSoccer.lua"))()
```

A janela de licença abre. Clique em **Copiar link da key**, conclua o checkpoint
no navegador e cole a key em **SUA KEY** → **ATIVAR**.

A key fica salva em `TurboPanel/license.json` e é revalidada sozinha na próxima
sessão — você não digita de novo.

## Requisitos

- Executor com `loadstring`, `Drawing`, `request`, `getconnections`, `writefile`
- A key trava na primeira máquina que a usar (HWID)

## Controles

| Tecla | Ação |
|---|---|
| `RightShift` | minimiza / restaura o painel |
| bolinha | arrasta para qualquer canto da tela |

## Problemas comuns

| Mensagem | Causa |
|---|---|
| `key invalida ou expirada` | key expirada, usada em outro PC, ou com espaço |
| `key sem acesso a este script` | key de outro produto |
| `versao X disponivel — atualize` | build antigo, pegue o loadstring novo |
| `em manutencao` | desligado temporariamente |
| painel não abre | executor sem `Drawing` ou `getconnections` |

## Aviso

Este repositório contém apenas o build ofuscado. O código-fonte não é público.
