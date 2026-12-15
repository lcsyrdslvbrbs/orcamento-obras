# Orçamento de Obras

Sistema web de orçamento de obras, construído passo a passo enquanto aprendo programação e IA. Ele vai cadastrar insumos e composições de custo unitário, montar orçamentos com BDI e gerar a curva ABC.

> **Status:** Fase 0 (preparação). Ainda não há código: o repositório tem só este README e o arquivo de notas.

## O que o sistema vai fazer

O escopo completo cobre o orçamento, o cronograma e o acompanhamento da obra. Ele é construído em duas etapas.

### Primeira versão (dentro do plano de 12 meses)

- **Insumos:** materiais, mão de obra e equipamentos, com preço unitário, data-base e fonte do preço (SICRO, SINAPI ou cotação).
- **Cotações:** registro de cotações de mercado para insumos sem referência, com o preço adotado (por exemplo, a mediana).
- **Composições de custo unitário:** insumos com seus coeficientes.
- **Transporte:** momentos de transporte e DMTs (distâncias médias de transporte), calculados a partir das distâncias e das composições de transporte.
- **Orçamento:** itens (composição × quantidade), agrupados em administração local, canteiro de obras, mobilização e desmobilização e serviços, com BDI, total e curva ABC.
- **Planilhas e relatórios:** importação e exportação em Excel, e relatórios do orçamento (sintético, analítico e curva ABC).

### Versões seguintes (depois do plano)

- **Cronograma físico-financeiro.**
- **Medições.**
- **Relatórios de acompanhamento da obra.**
- **Diário de obra.**
- Várias empresas e usuários, e cobrança.

## Roteiro

O projeto cresce em fases, de dezembro de 2026 a dezembro de 2027. Cada fase termina com uma entrega publicada aqui.

| Fase | Período | Entrega | Ferramentas | Status |
| --- | --- | --- | --- | --- |
| 0 | dez/2026 | Repositório com README e notas | Git, GitHub, VS Code | Em andamento |
| 1 | jan a mar/2027 | Script que lê uma planilha de composições e gera, em Excel, a curva ABC e o custo por grupo de serviço | Python, pandas, openpyxl | Não iniciada |
| 2 | abr e mai/2027 | API de insumos, composições e orçamentos, com cálculo do custo unitário e do BDI e com testes | FastAPI, SQLAlchemy, SQLite, PostgreSQL, pytest | Não iniciada |
| 3 | jun e jul/2027 | Telas para editar composições, montar o orçamento e ver a curva ABC | HTML, CSS, JavaScript, React | Não iniciada |
| 4 | ago e set/2027 | Sistema em containers, publicado na internet, com testes automáticos e um fluxo de importação de planilhas | Docker, docker compose, GitHub Actions, n8n | Não iniciada |
| 5 | out a dez/2027 | Módulo de IA: extração de itens de orçamento a partir de PDF, assistente sobre manuais e normas citando a fonte, e conferência de preços | API de modelos de IA, embeddings, pgvector | Não iniciada |

## Estrutura do repositório

As pastas aparecem conforme cada fase começa.

```text
orcamento-obras/
├── scripts/            # Fase 1
├── backend/            # Fase 2
├── frontend/           # Fase 3
├── docker-compose.yml  # Fase 4
├── ia/                 # Fase 5
├── docs/notas.md       # dúvidas, erros e soluções
└── README.md
```

## Dados

O projeto usa só tabelas públicas de referência:

- **SICRO**, do DNIT.
- **SINAPI**, da Caixa.

Nenhum dado de processo, contrato ou cliente real entra neste repositório.

## Como rodar

Ainda não há nada para rodar. A partir da Fase 1, esta seção vai explicar como instalar as dependências e executar os scripts.

## Notas de estudo

Dúvidas, erros e soluções ficam em [docs/notas.md](docs/notas.md).

## Autor

Lucas, engenheiro civil, aprendendo programação para construir ferramentas de orçamento e fiscalização de obras.