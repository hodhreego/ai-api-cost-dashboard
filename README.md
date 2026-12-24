# AI API Cost Dashboard

Dashboard interativo, em arquivo estático (HTML + CSS + JS), sobre **custos de APIs de IA**.

Publicado em: <https://hodhreego.github.io/ai-api-cost-dashboard/>

## O que tem dentro

- **Visão geral de tokens** — 12 modelos com preço de entrada/saída por 1M de tokens, gráfico comparativo (escala linear/logarítmica), tabela completa com economia frente ao modelo mais caro e tooltip explicando cada conceito.
- **APIs por créditos** — 8 plataformas (Poe, OpenRouter, Perplexity, You.com, xAI, Groq, Cohere e Google Gemini API) que vendem **crédito pré-pago ou pontos de computação** em vez de cobrar por token: planos, taxas embutidas, validade do saldo e regras de expiração.
- **Calculadora de custo mensal** — informe os tokens de entrada e saída por mês e compare o custo de todos os modelos, com toggle de Batch API.
- **Central de chaves de API** — links diretos para a página de criação de chaves de 16 provedores, com a base URL da API e a variável de ambiente correspondente, prontas para copiar.
- **Três conceitos-chave** — DeepSeek Cache ($1,32 → $0,003), Horário de Pico do DeepSeek (01h–04h e 06h–10h UTC = 2×) e Batch API (−50% assíncrono em 24h).
- **Guia informativo em HTML** — o que é 1 milhão de tokens, fórmula e exemplo de custo mensal, 5 alavancas para pagar menos, perguntas frequentes (FAQ), glossário, fontes e metodologia; também inclui `<noscript>` com uma tabela estática de preços, meta tags e dados estruturados (JSON-LD).
- **Dados atualizáveis por API** — os modelos, preços, plataformas e chaves são carregados de `dados.json` a cada abertura (veja abaixo).
- **Temas** — escuro, claro e alto contraste, com persistência em `localStorage`.

## Como usar

Abra o `index.html` direto no navegador. Não há build nem dependência de servidor: todo o CSS e o JavaScript estão embutidos no arquivo. O único recurso externo é o Chart.js, carregado por CDN (o painel tem fallback para canvas 2D caso o CDN falhe).

Aberto via `file://`, o navegador bloqueia a leitura de `dados.json` e o painel usa a cópia embutida no HTML. Via `http(s)` (inclusive no GitHub Pages), ele busca a versão mais recente de `dados.json`.

## Publicação via GitHub Pages

O repositório publica o `index.html` da raiz em:

```
https://hodhreego.github.io/ai-api-cost-dashboard/
```

## Como atualizar os dados via API

Os dados exibidos pelo painel (modelos/preços, plataformas de crédito, chaves de API e datas) ficam em **`dados.json`**, na raiz do repositório. O `index.html` busca esse arquivo a cada abertura — então atualizar o site **não exige mexer no HTML**.

**Endpoints e opções da página**

| Uso | Como |
|---|---|
| JSON de dados publicado | `https://hodhreego.github.io/ai-api-cost-dashboard/dados.json` |
| Usar outra API JSON | `https://hodhreego.github.io/ai-api-cost-dashboard/?dados=https://sua-api.exemplo/dados.json` (ou `?api=...`) — o endpoint precisa responder JSON com CORS liberado |
| Atualização automática | `?auto=60` (em segundos; mínimo 15) |
| Atualizar na hora (sem recarregar) | botão **⟳ Atualizar dados** na página, ou `window.AI_COST.carregarDados(true)` no console |
| Script próprio / teste | `window.AI_COST.aplicarDados(objetoJson)` aplica um objeto já carregado e redesenha o painel |

**Opção 1 — editar `dados.json` pela API REST do GitHub**

1. Pegue o `sha` atual do arquivo.
2. Envie o novo conteúdo em base64 com um `PUT`.

PowerShell (defina `GITHUB_TOKEN` com um token que tenha permissão de conteúdo no repositório):

```powershell
$repo    = 'hodhreego/ai-api-cost-dashboard'
$token   = $env:GITHUB_TOKEN
$headers = @{ Authorization = "Bearer $token"; Accept = 'application/vnd.github+json' }

$atual = Invoke-RestMethod "https://api.github.com/repos/$repo/contents/dados.json" -Headers $headers
$json  = Get-Content .\dados.json -Raw -Encoding UTF8

$corpo = @{
  message = 'Atualiza dados de precos via API'
  content = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($json))
  sha     = $atual.sha
} | ConvertTo-Json

Invoke-RestMethod "https://api.github.com/repos/$repo/contents/dados.json" `
  -Method Put -Headers $headers -Body $corpo -ContentType 'application/json'
```

curl (bash):

```bash
REPO=hodhreego/ai-api-cost-dashboard
SHA=$(curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/$REPO/contents/dados.json" | jq -r .sha)

jq -n --arg m "Atualiza dados via API" --arg s "$SHA" --arg c "$(base64 -w0 dados.json)" \
  '{message:$m, sha:$s, content:$c}' |
curl -s -X PUT \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -d @- "https://api.github.com/repos/$REPO/contents/dados.json"
```

O GitHub Pages republica sozinho (leva cerca de 1 minuto). Quem abrir depois já vê os dados novos; quem já estiver com a página aberta pode clicar em **⟳ Atualizar dados**.

**Opção 2 — servir o JSON em outra API**

Qualquer endpoint que devolva o mesmo formato (Cloudflare Workers, Apps Script publicado como JSON, Supabase, etc.) funciona com `?dados=https://...`. O painel valida o básico de cada lista; se a leitura falhar, continua exibindo a cópia embutida no HTML e mostra o aviso na barra de status.

### Campos do `dados.json`

| Campo | Tipo | Descrição |
|---|---|---|
| `versao` | texto | Rótulo de versão exibido no rodapé (`v...`) |
| `atualizado` | `AAAA-MM-DD` | Data de atualização mostrada na barra de status e no rodapé |
| `precosReferencia` | `AAAA-MM-DD` | Data de referência dos preços dos modelos |
| `creditosReferencia` | `AAAA-MM-DD` | Data de referência dos dados de créditos |
| `eliteRef` | texto | `id` do modelo usado como referência "Elite" (padrão `gpt6-astra`) |
| `batchProvedores` | lista | Provedores com Batch API (−50%): `["OpenAI","Anthropic","Google"]` |
| `modelos` | lista | `id`, `prov`, `name`, `cat` (`elite`/`balanced`/`agile`), `in` e `out` (USD por 1M tokens). Opcionais: `pico`, `offpeak`, `inOff`, `outOff` (DeepSeek) |
| `plataformas` | lista | `id`, `name`, `initials`, `acc` (cor), `type`, `url`, `metric {v,l}`, `bullets[]`, `plans[{n,p,c,d}]`, `entry {price,credit}` |
| `chaves` | lista | `id`, `name`, `in`, `acc`, `key`, `site`, `base`, `env`, `tag` |
| `nota` | texto | Observação livre sobre os dados |

Campos ausentes caem no valor embutido do HTML — dá para enviar só `modelos`, por exemplo.

Observação: nomes e descrições vindos do JSON são renderizados como HTML (o mesmo formato do arquivo original); use apenas uma fonte confiável de sua autoria.

## Aviso sobre os dados

Os **preços dos 12 modelos** são ilustrativos, fornecidos como referência de estudo. Os **dados da seção de créditos** (planos, taxas, validades) foram levantados em 28/10/2026 e podem mudar — consulte sempre a página oficial de cada provedor antes de decidir.

## Arquivos

- `index.html` — painel interativo, guia informativo, FAQ, glossário e fontes.
- `dados.json` — base de dados editável carregada pela página (atualizável via API).
- `favicon.svg` — ícone do site.
