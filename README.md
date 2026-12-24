# Análise de campanhas de tráfego com SQL

Projeto de estudo de **Jennifer Santos de Jesus**, criado para praticar SQL básico e transformar experiência com tráfego pago em análise de dados.

> **Status:** em construção. As consultas serão adicionadas conforme forem estudadas e revisadas.
>
> **Dados:** 100% fictícios. Nenhum cliente, conta de anúncio ou resultado real é exposto neste projeto.

## Pergunta do projeto

Como comparar campanhas do **Meta Ads** e do **Google Ads** usando investimento, cliques, conversões e receita para identificar onde o orçamento está gerando melhor retorno?

## Base de dados

A tabela `campanhas` reúne 136 registros fictícios de novembro de 2026, com as colunas:

| Coluna | Descrição |
|---|---|
| `id` | Identificador do registro |
| `data` | Data da campanha |
| `plataforma` | Meta Ads ou Google Ads |
| `campanha` | Nome fictício da campanha |
| `objetivo` | Conversões, Tráfego ou Reconhecimento |
| `impressoes` | Quantidade de impressões |
| `cliques` | Quantidade de cliques |
| `investimento` | Valor investido em reais |
| `conversoes` | Quantidade de conversões |
| `receita` | Receita atribuída em reais |

## Estrutura do repositório

```text
.
├── data/
│   └── campanhas_ficticias.csv
├── docs/
│   └── roteiro.md
└── sql/
    ├── 01_criar_tabela.sql
    └── 02_consultas.sql
```

## O que vou praticar

- `SELECT` para escolher colunas
- `WHERE` para filtrar registros
- `ORDER BY` para ordenar resultados
- `GROUP BY` para resumir por plataforma e campanha
- `SUM`, `COUNT` e cálculos de CPA, ROAS e CTR

## Perguntas que o projeto vai responder

1. Quais registros tiveram o maior investimento?
2. Quais campanhas do Meta Ads geraram conversões?
3. Onde houve investimento alto com poucas conversões?
4. Qual plataforma gerou mais conversões e receita?
5. Qual plataforma teve menor CPA e maior ROAS?
6. Qual campanha teve o melhor CTR?

## Resultados e conclusões

_Seção a preencher depois da execução e revisão das consultas._

## Aprendizados

_Seção a preencher durante o projeto._

## Como executar

1. Abra um ambiente SQL compatível com SQLite ou outro banco relacional.
2. Execute `sql/01_criar_tabela.sql` para criar e popular a tabela `campanhas`.
3. Execute as consultas de `sql/02_consultas.sql`, uma por vez.
