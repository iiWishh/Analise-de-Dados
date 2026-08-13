# Análise da Taxa de Alfabetização por UF (Brasil)

Análise exploratória de dados de alfabetização por Unidade Federativa, com base em um arquivo relacionado à Avaliação de Alfabetização do INEP (2023-2024).

> **Nota sobre a fonte:** não foi possível confirmar em documentação oficial a qual avaliação exata (ex.: SAEB-Alfabetização) esta base corresponde, nem o dicionário de códigos da coluna `rede`. Isso está documentado como limitação dentro do notebook — recomenda-se confirmar na fonte original antes de reutilizar as conclusões.

## Estrutura do repositório

```
.
├── data/
│   └── br_inep_avaliacao_alfabetizacao_uf.csv
├── notebooks/
│   └── analise_alfabetizacao.ipynb
├── outputs/
│   ├── evolucao_taxa_alfabetizacao.png
│   ├── ranking_uf.png
│   └── correlacao_taxa_proficiencia.png
├── requirements.txt
└── README.md
```

## Escopo e limitações da base (resumo)

- A base cobre apenas **serie = 2** (2º ano do Ensino Fundamental)
- Apenas **2 anos disponíveis**: 2023 e 2024.
- **DF e RR não aparecem** em nenhum ano.
- A coluna `rede` (valores 0, 2, 3, 5) não tem dicionário de dados confirmado — por isso a análise usa a média geral, sem segmentar por rede.
- As colunas `proporcao_aluno_nivel_0` a `_8` só existem para 2024.

## Resultados principais (após a limpeza)

A taxa média de alfabetização: **55,54%** (2023) → **57,75%** (2024), uma alta de aproximadamente **+2,21 pontos percentuais**. Este aumento não pode ser tratado como tendencia pois estamos tratando de apenas dois anos de dados, todavia, é um aumento considerável.

## Como reproduzir

```bash
python3 -m venv venv
source venv/bin/activate  # no Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/analise_alfabetizacao.ipynb
```

## Principais perguntas exploradas

1. A taxa de alfabetização está subindo ou caindo entre os anos disponíveis?
2. Quais UFs têm as maiores e menores taxas médias?
3. Existe relação entre a taxa de alfabetização e a proficiência média em português?
4. Quais chaves/relações poderiam enriquecer esta base com outras fontes (IDEB, Censo Escolar, IBGE)?

## Próximos passos sugeridos

- Confirmar o dicionário de dados da coluna `rede`.
- Investigar a ausência de DF e RR na fonte original.
- Buscar anos adicionais para consolidar (ou não) a tendência de alta observada entre 2023 e 2024.
