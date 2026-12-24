# dinheiro-fácil — ofertas ML

**Aplicativo pessoal que busca ofertas no Mercado Livre pela API oficial e deixa a mensagem de divulgação pronta, com o seu link de afiliado.** Você revisa, copia e publica — o último clique é sempre seu.

<p align="center">
  <img src="docs/demo/01-busca.png" alt="Interface local do dinheiro-fácil mostrando a busca por fone bluetooth e os cards de ofertas classificados" width="860">
</p>

## Sobre o aplicativo

O **dinheiro-fácil** é uma ferramenta de uso pessoal para quem divulga ofertas de afiliado. Ele consulta produtos na **API oficial do Mercado Livre**, aplica os critérios de escolha do próprio usuário, evita repetir produtos já divulgados e monta as mensagens prontas. Tudo roda no computador do usuário, com uma interface web local e um histórico em SQLite.

| | |
| --- | --- |
| **Finalidade** | Uso pessoal e próprio do dono do app: encontrar ofertas e preparar mensagens para divulgação manual com a própria tag de afiliado. Não é um serviço público, SaaS ou produto para terceiros. |
| **O que faz** | Busca produtos por palavra-chave na API oficial (`/sites/MLB/search`), com filtros opcionais de frete grátis, condição (novo/usado) e promoções; monta o link de afiliado; filtra por desconto, faixa de preço, nota e categoria; pontua e escolhe o top N; gera a mensagem e grava um lote em `outbox/`. |
| **O que não faz** | Não envia mensagens automaticamente, não usa automação não oficial de WhatsApp, não faz scraping, não cria ou altera anúncios, pedidos ou envios, não acessa dados de terceiros e não faz login em contas do Mercado Livre. |
| **Acesso à API** | Somente leitura de catálogo (`/sites/MLB/search`). A autenticação é OAuth `client_credentials` com o App ID e o Client Secret do próprio dono, guardados em `.env` e usados apenas no processo local. O token fica em memória no servidor/CLI e é reutilizado até perto de expirar. |
| **Dados** | O histórico fica em `data/offers.db` e as mensagens em `outbox/`, ambos no computador do usuário e fora do controle de versão. O `.env` também fica fora do git. |
| **Execução** | Servidor local em `127.0.0.1` (loopback), sem CORS; Node.js 26+, TypeScript nativo, `node:sqlite`, zero dependências de runtime e nenhum passo de build. |
| **Divulgação** | Toda mensagem inclui a divulgação de link de afiliado. Os links usam a tag `SEUTAG` ou `matt:USUARIO:TOOLID` configurada pelo próprio usuário. |

Fluxo interno:

```
lista colada ──▶ INGEST ──▶ FILTER ──▶ DEDUPE ──▶ SCORE ──▶ COMPOSE ──▶ DELIVER
busca API ML ──▶ (parser     (regras)   (histórico)  (top N)   (template)   (outbox)
                  ou API)                                                      │
                                                                   você revisa e clica
```

## Demonstração

Telas da interface local (`npm run web`) em uma execução de exemplo com **dados fictícios em uma API simulada**; as imagens dos produtos são ilustrações. Nenhuma credencial real aparece.

**1. Busca e classificação das ofertas**

<p><img src="docs/demo/01-busca.png" alt="Tela de busca com o termo fone bluetooth, critérios ativos e cards mostrando score, desconto, preço, nota, vendas, frete e status Elegível ou Fora do lote" width="860"></p>

Cada card mostra preço, desconto, nota, vendas, condição, frete, score e o status já considerando filtros e cooldown. O botão **Gerar lote (top 2)** grava as mensagens; nada é enviado.

**2. Prévia da mensagem e cópia em um clique**

<p><img src="docs/demo/02-previa-copia.png" alt="Card com a prévia da mensagem do WhatsApp aberta, botão Copiado e aviso de que o último clique é do usuário" width="860"></p>

O texto já sai com título, preço, desconto, frete, link de afiliado e a divulgação. “Copiar mensagem” copia para a área de transferência; “WhatsApp” abre o `wa.me` com o texto — o destino e o envio são escolhidos por você.

**3. Lote gerado e layout no celular**

<p><img src="docs/demo/03-mobile-lote.png" alt="Tela mobile após gerar o lote: aviso de lote salvo em outbox e primeiro card em cooldown" width="300"></p>

Depois de gerar o lote, os produtos emitidos passam para **Em cooldown** e o botão vira **Gerar próximo lote**. O histórico SQLite garante que o mesmo produto não seja divulgado de novo dentro do prazo configurado.

## Requisitos

- Node.js 26 ou mais novo (roda TypeScript direto, sem build e sem dependências).
- Para buscar no Mercado Livre: sua tag de afiliado e, de preferência, um app no Mercado Livre (veja [Busca no Mercado Livre](#busca-no-mercado-livre-api-oficial)).

## Uso rápido

```bash
npm run ofertas -- config check
npm run ofertas -- run tests/fixtures/ofertas-simuladas.txt --dry-run
npm run ofertas -- run minha-lista.txt
npm run ofertas -- search "fone bluetooth" --dry-run
npm run ofertas -- search "fone bluetooth"
npm run web
npm run ofertas -- history
npm test
```

`npm run search -- "air fryer" --limit 10` e `npm run web -- --port 3001` são atalhos para os mesmos comandos.

Opções gerais (valem para `run`, `search` e `web`):

| Opção | Efeito |
| --- | --- |
| `--config <arquivo>` | Configuração (padrão: `config/filters.json`). |
| `--db <arquivo>` | Banco SQLite do histórico (padrão: `data/offers.db`). |
| `--outbox <pasta>` | Pasta de saída (padrão: `outbox`). |
| `--template <arquivo>` | Template da mensagem (padrão: `config/templates/whatsapp.txt`). |
| `--top <n>` | Sobrescreve `selection.topN` (no `web`, vale para os lotes gerados pela interface). |

Opções de `run` e `search`: `--dry-run` (simula, sem gravar banco, lote ou histórico) e `--json` (imprime o resultado em JSON). `run -` lê a lista da entrada padrão. Se existir um arquivo `.env` na raiz, ele é carregado antes de rodar.

## Busca no Mercado Livre (API oficial)

A busca usa a API oficial (`/sites/MLB/search`), sem scraping. Copie `.env.example` para `.env` e preencha:

| Variável | Para que serve |
| --- | --- |
| `ML_AFFILIATE_TAG` | **Obrigatória** em `search`/`web`. Formatos: `SEUTAG` (adiciona `?tag=SEUTAG`) ou `matt:USUARIO:TOOLID` (adiciona `?matt_word=USUARIO&matt_tool=TOOLID`). |
| `ML_APP_ID`, `ML_CLIENT_SECRET` | Credenciais do app no Mercado Livre. Ficam só no servidor/CLI, nunca vão para o navegador. O sistema obtém um token OAuth (`client_credentials`) e o reutiliza até expirar. |
| `ML_API_BASE_URL` | Opcional; sobrescreve a base da API (útil em testes/mock). |

- Pegue a sua tag no [painel de afiliados](https://afiliados.mercadolivre.com.br/) e crie o app em [developers.mercadolivre.com.br](https://developers.mercadolivre.com.br). **Não use a tag de outra pessoa** — a comissão iria para ela.
- O token é cacheado por processo: no CLI, uma busca por execução; no `web`, o mesmo token é reutilizado entre buscas até perto de expirar.
- Sem `ML_APP_ID`/`ML_CLIENT_SECRET` o cliente tenta a busca pública; se a API responder `403`, o erro orienta a configurar as credenciais.
- O link é montado acrescentando os parâmetros à URL do anúncio (`tag` ou `matt_word`/`matt_tool`). Antes de divulgar, confirme no painel de afiliados que o formato escolhido está sendo rastreado — se o esquema mudar, você não perde comissão em silêncio.
- Nomes de arquivo e erros nunca expõem as credenciais; `.env` está no `.gitignore`.

Opções específicas de `search`:

| Opção | Efeito |
| --- | --- |
| `--limit <n>` | Quantidade de resultados da API (1 a 50; padrão: 20). |
| `--sort <modo>` | `relevance` (padrão), `price_asc` ou `price_desc`. |
| `--free-shipping` | Só ofertas com frete grátis (`shipping=free`). |
| `--condition <estado>` | `new` (novos) ou `used` (usados). |
| `--deals` | Só promoções (`DEAL=true`). |

O `search` roda o mesmo pipeline do `run`: filtra, deduplica, pontua, grava o lote em `outbox/` e registra o histórico. Use `--dry-run` para só espiar. Os resultados da API não trazem comissão nem categoria; por isso `minRating` e `minCommissionPct` só reprovam quando o dado existe (veja [Configuração](#configuração-configfiltersjson)).

## Interface web local

```bash
npm run web
# abra http://127.0.0.1:3000
```

A interface sobe só em `127.0.0.1` (loopback), sem build e sem dependências de front-end.

- **Buscar e filtrar:** termo, ordenação, quantidade, condição, frete grátis e promoções. Os critérios ativos da sua configuração aparecem no topo.
- **Prévia fiel:** cada card mostra preço, desconto, nota, vendas, condição, score, link de afiliado e a mensagem renderizada. O status já considera **filtros + cooldown** lendo o histórico SQLite (a leitura não cria o banco).
- **Copiar / WhatsApp:** “Copiar mensagem” copia o texto pronto; “Prévia” abre a mensagem; “WhatsApp” abre `wa.me` com o texto preenchido — **você escolhe o destino e faz o último clique**.
- **Gerar lote (top N):** executa a mesma busca de novo e roda o pipeline de verdade, gravando `NN-*.txt`, `resumo.txt` e o histórico. Os cards emitidos passam para “Em cooldown” e o botão vira “Gerar próximo lote” para os próximos elegíveis. Nada é enviado.
- **O lote é sempre o top N:** a interface não permite escolher itens fora da ordem de score; o lote gerado é o top N da configuração (ou do `--top`), igual ao CLI.

Rotas internas (servidor local):

| Rota | Efeito |
| --- | --- |
| `GET /api/config` | Critérios ativos e se tag/app estão configurados. Não devolve valores de `.env`. |
| `GET /api/search?q=...&limit=&sort=&condition=&shipping=free&deal=true` | Busca + prévia com elegibilidade e cooldown. Não grava nada. |
| `POST /api/batch` | Corpo JSON `{ "query", "limit"?, "sort"?, "freeShipping"?, "condition"?, "dealsOnly"? }`. Busca e roda o pipeline gravando lote + histórico. |

O servidor valida parâmetros (lista permitida de campos, limites, tamanho do corpo), não abre CORS (`Access-Control-Allow-Origin` não é enviado), aplica CSP e cabeçalhos de segurança. As imagens dos produtos vêm do CDN do Mercado Livre e são carregadas direto pelo navegador.

## Formato da lista colada (`run`)

O parser aceita delimitador `|`, tab, `;` ou `,`, com ou sem cabeçalho, com ou sem aspas. Linhas em branco e linhas iniciadas por `#` são ignoradas.

```text
titulo | preco | preco_original | desconto | nota | vendas | categoria | url | link_afiliado | comissao | frete_gratis | imagem | condicao
Fone Bluetooth XYZ | R$ 199,90 | R$ 399,80 | | 4,8 | 2.350 | Eletrônicos | https://... | https://... | 8 | sim | https://.../foto.jpg | novo
```

- **Obrigatórios:** título e preço. Todo o resto é opcional.
- **Sem link de afiliado** a oferta é descartada com o motivo `sem link de afiliado` — a menos que `affiliateLink.template` esteja configurado.
- **Desconto:** se a coluna vier vazia, é calculado a partir de `preco` e `preco_original`.
- **Preços e números:** aceita `R$ 1.234,56`, `1,234.56`, `1234.56`, `4,8`, `15%`, `1.234 vendidos`.
- **Frete grátis:** aceita `sim`, `s`, `true`, `1`, `yes`, `y`, `verdadeiro` (e os negativos equivalentes). Outro valor vira erro de parse.
- **Imagem:** URL `http(s)` validada; aparece em `{{imagem}}` no template e como miniatura na interface web.
- **Sem cabeçalho:** a ordem padrão é `titulo, preco, preco_original, desconto, nota, vendas, categoria, url, link_afiliado, comissao, frete_gratis, imagem, condicao`.
- **Cabeçalhos reconhecidos** (sem diferenciar maiúsculas, acentos ou `%`):

| Campo | Nomes aceitos |
| --- | --- |
| título | `titulo`, `title`, `nome`, `produto`, `product`, `descricao`, `description` |
| preço | `preco`, `price`, `valor`, `valor_atual`, `preco_atual`, `current_price` |
| preço original | `preco_original`, `original_price`, `preco_antigo`, `old_price`, `preco_de`, `valor_original`, `de` |
| desconto | `desconto`, `discount`, `desconto_pct`, `desconto_percentual`, `percentual_desconto`, `desconto_percent`, `off` |
| nota | `nota`, `rating`, `avaliacao`, `estrelas`, `review_rating` |
| vendas | `vendas`, `sales`, `vendidos`, `quantidade_vendida`, `qtd_vendida`, `vendas_quantidade` |
| categoria | `categoria`, `category` |
| URL | `url`, `link`, `link_produto`, `produto_url`, `product_url` |
| link de afiliado | `link_afiliado`, `affiliate_url`, `affiliate_link`, `url_afiliado`, `link_afiliado_ml` |
| ID do produto | `id`, `id_produto`, `product_id`, `item_id`, `codigo`, `codigo_produto` |
| plataforma | `plataforma`, `platform`, `loja`, `store`, `site`, `marketplace` |
| comissão | `comissao`, `commission`, `comissao_pct`, `commission_pct`, `percentual_comissao` |
| frete grátis | `frete_gratis`, `frete`, `free_shipping`, `envio_gratis`, `freeshipping` |
| imagem | `imagem`, `image`, `image_url`, `imagem_url`, `thumbnail`, `foto` |
| condição | `condicao`, `condition`, `estado` |

Se a plataforma não vier na lista, é deduzida do domínio da URL (`Mercado Livre`, `Amazon`, `Shopee`, `AliExpress` ou o próprio domínio). Ofertas da busca do Mercado Livre já chegam com plataforma, condição, imagem, frete e link de afiliado preenchidos.

## O que sai em `outbox/`

Cada rodada cria `outbox/<AAAAMMDD-HHmmss>/` com:

- `01-<slug-do-titulo>.txt`, `02-...` — uma mensagem pronta por oferta emitida, na ordem de pontuação;
- `resumo.txt` — o que foi emitido, o que foi descartado (linha, etapa e motivo) e o que ficou fora do top N.

Um lote sem nada emitido ainda é registrado, só com o `resumo.txt`, para você ver o motivo. Se duas rodadas caírem no mesmo segundo, o nome do lote recebe um sufixo (`-1`).

## Configuração (`config/filters.json`)

```json
{
  "filters": {
    "minDiscountPct": 15,
    "minRating": 4.0,
    "minPriceCents": 1000,
    "maxPriceCents": 500000,
    "excludedCategories": ["bebidas", "limpeza"],
    "minCommissionPct": null
  },
  "score": {
    "weights": { "discount": 0.5, "rating": 0.25, "sales": 0.15, "commission": 0.1 },
    "discountCapPct": 70,
    "salesCap": 10000,
    "commissionCapPct": 20
  },
  "selection": { "topN": 5 },
  "dedupe": { "cooldownDays": 30 },
  "affiliateLink": { "template": null, "tagEnv": "AFFILIATE_TAG" }
}
```

- **`filters`:** limites em que `null` significa "sem limite". Categorias excluídas comparam por trecho normalizado (`bebidas` pega "Bebidas alcoólicas").
- **Nota e comissão:** só reprovam quando o valor vem informado. Se não vier (comum nos resultados da API do ML), a oferta não é descartada por isso e o componente vale 0 no score. Categoria ausente também não dispara categorias excluídas.
- **`score`:** cada componente vira 0–1 e entra na média ponderada (0–100). Desconto satura em `discountCapPct`; nota 3 vale 0 e 5 vale 1; vendas usam escala log até `salesCap`; comissão satura em `commissionCapPct`.
- **`selection.topN`:** quantas ofertas saem por lote.
- **`dedupe.cooldownDays`:** por quantos dias uma oferta emitida não pode repetir.
- **`affiliateLink.template`:** opcional, para listas coladas. Se a lista trouxer só a URL do produto, o link é montado substituindo `{url}` pela URL da oferta e `{tag}` pelo valor da variável de ambiente indicada em `tagEnv` (veja `.env.example`). Ex.: `"https://exemplo.com/ir?tag={tag}&url={url}"`. O template precisa conter `{url}`. A busca do Mercado Livre não usa esse template: ela monta o link com `ML_AFFILIATE_TAG`.

`npm run ofertas -- config check` valida o arquivo e lista os valores efetivos.

## Deduplicação

- A chave é o ID do produto quando existe: campo `id`/`codigo`, ou um código `MLB...` encontrado na URL. Resultados da API já vêm com `MLB...`, então uma oferta buscada não repete se você colar a mesma depois — e vice-versa.
- Sem ID, a chave é o hash do título normalizado (sem acento, sem pontuação, minúsculo) — pega variações como `Fone Bluetooth XYZ` e `FONE BLUETOOTH XYZ!` como o mesmo produto.
- O mesmo produto repetido **no mesmo lote** é descartado (`repetido no mesmo lote`).
- Produto já emitido dentro do cooldown é descartado (`já emitido em AAAA-MM-DD (cooldown de N dias)`). Depois do cooldown pode ser emitido de novo.
- Descartado por filtro é reavaliado a cada lote — mudou a regra, a oferta volta a concorrer.

O histórico fica em `data/offers.db` (SQLite, criado em runtime, fora do git). `history` lista as emissões.

## Template da mensagem (`config/templates/whatsapp.txt`)

```text
🔥 *{{titulo}}*

💰 *{{preco}}* {{descontoTexto}} {{frete}}
🛒 {{link}}

🔗 Link de afiliado — posso receber comissão se você comprar.
```

Marcadores disponíveis: `titulo`, `preco`, `precoOriginal`, `desconto` (só o número), `descontoTexto` (`(37% OFF)` ou vazio), `frete` (`🚚 Frete GRÁTIS` ou vazio), `nota` (`4,8/5`), `vendas` (`2.350 vendidos`), `categoria`, `plataforma`, `condicao`, `imagem`, `link`. Marcadores desconhecidos são mantidos como estão. Espaços no fim da linha são removidos, espaços repetidos viram um e o texto é normalizado. Se o arquivo de template não existir, é usado o template embutido no código. O template padrão já traz a divulgação de afiliado — mantenha uma.

## Testes

```bash
npm test
```

Cobrem parser, normalização/deduplicação, filtros, score, composição, validação de configuração, CLI, o pipeline completo com a loja simulada (`tests/fixtures/ofertas-simuladas.txt`), o cliente da API do Mercado Livre (token, cache, mapeamento e erros) e a interface web (rotas, validação, segurança, prévia com cooldown e geração de lotes). Os testes não acessam a rede: a API do ML é simulada.

## Limites de propósito

- **Não envia nada automaticamente** em WhatsApp comum, nem usa bibliotecas não oficiais de WhatsApp. A entrega é o lote de mensagens prontas, a cópia ou o `wa.me` com texto preenchido — o envio é sempre um clique seu.
- **Não faz scraping.** A entrada é a lista que você cola/exporta ou a API oficial.
- O link de afiliado é montado por parâmetros na URL do anúncio; confirme o rastreamento no painel de afiliados.
- Inclua a divulgação de link de afiliado nas mensagens (o template padrão já traz).

## Como estender

- **Nova saída (ex.: bot de API do Telegram):** crie outro módulo em `src/deliver/` e chame-o a partir do CLI/pipeline; o núcleo não muda.
- **Nova entrada:** ajuste apelidos de coluna em `src/ingest/parser.ts` ou crie um adaptador que produza `OfferInput`/`ParsedRow` (como `src/ingest/mercadolivre.ts`).
- **Nova tela (web):** a interface atual consome as rotas de `src/web/app.ts`; o núcleo (`runPipeline`, `resolveOffer`) continua independente de terminal ou navegador.
- **Nova plataforma:** adicione o cliente/mapeamento em `src/ingest/`, o construtor de link em `src/compose/affiliate-link.ts` e use o mesmo pipeline.
- **Novo critério de score:** adicione o componente em `src/filters/score.ts` e o peso em `config/filters.json`.
