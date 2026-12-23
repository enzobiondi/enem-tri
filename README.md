# Simulação da nota TRI do ENEM 2023

Estimativa da nota de cada área do ENEM (Matemática, Ciências da Natureza,
Ciências Humanas e Linguagens) a partir do padrão de acertos do candidato,
com regressão logística penalizada (TRI) e refinamento com XGBoost.

Projeto em grupo das disciplinas Prática em Ciência de Dados I (SME0852)
e Aprendizado de Máquina (SCC0276), USP.

## Dados

Amostra aleatória de 60 mil candidatos por ano, extraída dos microdados
do ENEM (Inep). As tabelas de correspondência entre as cores de prova
foram compiladas a partir das resoluções do Curso Objetivo.
Os arquivos derivados (parquet) estão incluídos em `03_modelagem/`.

## Resultados (conjunto de teste)

| Área | R² |
|---|---|
| Matemática | 0,989 |
| Ciências Humanas | 0,991 |
| Linguagens | 0,989 |
| Ciências da Natureza | 0,971 |

Baseline (nota média pelo número de acertos): R² = 0,895 em Matemática
(validação). Bootstrap com IC de 95% para o R² da etapa 1 em Matemática:
0,974 a 0,982.

## Método

1. **Mapeamento das provas:** as respostas de todas as cores de prova são
   alinhadas à prova azul, para usar um único gabarito
   (`01_banco_de_dados/Mapeamento.ipynb`).
2. **Parâmetros das questões:** para cada questão, ajuste dos parâmetros
   a, b e c da função logística da TRI, com penalização Ridge em torno
   de valores a priori.
3. **Proficiência θ:** estimada por minimização global (basinhopping),
   registrando a incerteza (amplitude dos mínimos locais e curvatura).
4. **Refinamento:** XGBoost usando essas medidas de incerteza.

Divisão treino/validação/teste de 80/10/10.

## Estrutura

- `01_banco_de_dados/`: SQL do banco SQLite e mapeamento das provas
- `02_exploratoria/`: análise exploratória
- `03_modelagem/`: modelo de Matemática e dados derivados

## Como executar

```
pip install -r requirements.txt
```

Abra `03_modelagem/modelo.ipynb` (os parquets necessários estão na
mesma pasta).

## Autores

Enzo Biondi, João Rissi, Julia Pravato, Letícia Barbanera e
Murilo Lirani.

## Observações

Alguns notebooks contêm caminhos locais e do Google Colab do ambiente
original.
