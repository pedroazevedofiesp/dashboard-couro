# Painel do Setor de Couro e Artefatos — CNAE 15.1 e 15.2

Painel executivo estático (sem framework, sem build step de JS) sobre o curtimento
de couro e a fabricação de bolsas, malas e artefatos de couro no Brasil. Construído
a partir do painel de calçados, que veio do têxtil, do de celulose e papel, do de
borracha e do de fundição.

O seletor de segmento é uma caixa de seleção com 5 recortes:

| Recorte | Código no painel | O que soma |
|---|---|---|
| Couro e artefatos - Total | `total` | as 3 classes |
| Artefatos - Total | `152` | classes 15.21 e 15.29 (grupo 15.2) |
| Curtimento de couro | `1510` | classe 15.10 (grupo 15.1) |
| Bolsas, malas e artigos de viagem | `1521` | classe 15.21 |
| Outros artefatos de couro | `1529` | classe 15.29 |

Os totais somam os dados de origem das classes (bloco `agregados` do
`config_painel.json`). Cada NCM está em uma só classe, então não há dupla contagem
no comércio exterior.

## Divisão 15: o que é do setor e o que não é

Couro e artefatos não são uma divisão CNAE própria. O IBGE só publica alguns dados
por divisão: o índice de produção física (PIM-PF 3.15), o IPP e a
PINTEC. Esses números são da **divisão 15 inteira**, que inclui os
calçados (15.3 e 15.4), a maior parte dela. O painel avisa isso nos textos. RAIS,
CAGED, Comex, BNDES, CEMPRE e a PIA-Empresa são das classes deste setor. Nos totais, a
PIA é a soma das classes: os agregados têm `"divisao_inteira": false` no
`config_painel.json`, para não receberem o número da divisão com calçados.

A PIA por classe cobre só empresas com 30 ou mais pessoas ocupadas (mesma base do
diagnóstico). O IBGE publica os grupos 15.1 e 15.2 também para 5 ou mais, sem abrir por
classe: `PIA_5mais_Grupos_Couro_Artefatos.csv`. O painel usa esse arquivo só para dizer
quanto fica de fora (2024: R$ 14,9 bi contra R$ 10,3 bi de receita líquida).

## Cesta de produtos (comércio exterior)

Não existe correspondência oficial entre atividade (CNAE) e produto (NCM). A cesta
segue o algoritmo por produto do diagnóstico setorial da FIESP, setor "Couro e
calçados", menos os componentes de calçados. Cada componente fica inteiro em uma
classe:

| Classe | Componentes FIESP | NCM |
|---|---|---|
| 15.10 curtimento | 809 a 817 | 4104 a 4107 e 4112 a 4115 |
| 15.21 bolsas, malas e viagem | 819, 821 e 2163 | 4202.1, 4202.2, 4202.9 e 9605 |
| 15.29 outros artefatos | 818, 820 e 826 | 4201, 4202.3, 4205 (e 4204, até 2011) |

Escolhas que **precisam ser validadas com quem conhece o setor**:

- **Carteiras e artigos de bolso (4202.3) em 15.29** (confirmado em 17/12/2026). A CNAE cita carteiras nas duas
  classes. A cesta segue a lista de produtos atual do IBGE (PRODLIST 1529.2033,
  desde 2014). Até 2013 o código era 1521.2020, que também foi para 15.29 para não
  cortar a série.
- **4204.00.10 e 4204.00.90** não estão no algoritmo: são artigos de couro para usos
  técnicos, absorvidos pela 4205.00.00 depois de 2011.
- **Fora da cesta:** couro cru (4101 a 4103), vestuário, luvas e cintos de couro
  (4203, que o algoritmo põe em vestuário), peles com pelo (43), calçados (64) e
  pulseiras de relógio (9113, que a CNAE põe em 15.29 e o algoritmo em eletrônicos).

O comércio por município só abre até 4 dígitos (SH4), então lá toda a posição 4202
fica em 15.21, inclusive as carteiras, e o card do município não é mostrado em 15.29.
A 4105 (ovinos) não entra nesse recorte: o script só aceita SH4 em que a cesta cobre
pelo menos metade dos códigos já criados.

Couro cru, laminados sintéticos (5903, o substituto do couro citado no diagnóstico)
e máquinas para couro e calçados (8453) aparecem como produtos relacionados. A
lista completa está em `cesta_componentes.csv` e as regras em
`../Setor Couro Artefatos/2_Scripts/config_setor.R`.

## Aba Cadeia Produtiva

Diagrama de onde vêm os insumos e para quem vai o produto, com as Contas Nacionais
do IBGE (TRU nível 68, 2010–2021, e MIP 2015). Configurada em `cadeia_config.json`:
produto 15001 (calçados e artefatos de couro) e atividade 1500. Nas Contas Nacionais
o IBGE junta couro curtido, artefatos e calçados num produto só, então a aba é da
cadeia inteira, não só deste setor. Em 2021, 73% do produto foi direto para o
consumo das famílias, 14% para exportação e 12% para a própria atividade (couro e
partes que viram calçado ou bolsa). Ver `COMO_REPLICAR_CADEIA.md`.

## Estrutura

```
config_painel.json      Tudo o que é específico do setor (divisão, CNAEs, totais, rótulos, prefixos de arquivo, notas)
cadeia_config.json      Aba Cadeia Produtiva e pesos do cenário de demanda do simulador
cesta_componentes.csv   NCM e PRODLIST de cada produto (componente do algoritmo da FIESP) e a classe CNAE dele
3_Dados_Tratados_CSV/   CSVs tratados, separador ';' e decimal ','
build_data.py           Lê os CSVs e gera data/data.json, data/setores/*.json e data/energia/*.json
build_downloads.py      Lê os CSVs e gera data/downloads/*.xlsx (botão "Baixar dados" de cada seção)
extrair_cadeia.py       Gera os CSVs Cadeia_* a partir das tabelas do IBGE (TRU/MIP)
index.html, css/, js/   O site (js/charts.js: gráficos SVG; js/main.js: filtros, cálculos e gráficos)
tests/test_build_data.py Testes de fumaça do pipeline (pytest)
ATUALIZACAO.md          Como atualizar os dados, fonte por fonte
```

A coleta fica ao lado, em `../Setor Couro Artefatos/` (fora do git): `2_Scripts/` com os
scripts em R e Python e `config_setor.R`, o único arquivo que muda de um setor
para outro. Os caches de microdados grandes (Comex Stat bruto, TRU, PIA-Produto,
PINTEC) são compartilhados com a pasta do painel de celulose e papel por junção
de diretório; a RAIS e o CAGED baixam numa pasta própria.

## Como regenerar os dados

Pré-requisito: Python 3.10+.

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python build_data.py
.venv\Scripts\python build_downloads.py
```

## Como rodar localmente

```powershell
.venv\Scripts\python -m http.server 8798
```

Abre em `http://localhost:8798`.

## Testes

```powershell
.venv\Scripts\python -m pytest
```

## Fontes de dados

| Bloco | Base | Cobertura |
|---|---|---|
| Produção física | IBGE — PIM-PF, divisão 3.15 (índice) | mensal, desde 2002 |
| Financeiro | IBGE — PIA-Empresa por classe (2007–2024) | anual |
| Emprego formal | RAIS (microdados públicos do PDET, FTP) | 2006 em diante (anual) |
| CAGED | CAGED + Novo CAGED (microdados públicos do PDET, FTP) | jan/2008 em diante (mensal) |
| Comércio exterior | MDIC — Comex Stat, por cesta de NCM | 2006 em diante (anual, ano corrente parcial) |
| Comércio exterior (contexto mundial) | UN Comtrade (proxy por HS) | 2015–2024 (anual) |
| Mercado doméstico | IBGE — PIA-Produto + Comex Stat | 2007–2024 (anual) |
| Inovação | IBGE — PINTEC Semestral (divisão 15) | 2021 em diante |
| Energia Industrial | EPE (consumo) + MME/ANEEL (tarifa média faturada) | 2012 em diante (mensal) |
| BNDES | Desembolsos por UF/porte/instrumento | anual |
| Cadeia Produtiva | IBGE — TRU nível 68 + MIP 2015 | 2010–2021 (anual) |

## Publicação (GitHub Pages)

`.github/workflows/build.yml` roda os testes, regenera `data/` e publica o site
a cada push na branch `main`. Endereço:
https://pedroazevedofiesp.github.io/dashboard-couro/ (versão preliminar, no ar desde 17/12/2026).
