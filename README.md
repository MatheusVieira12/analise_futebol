# Análise do desempenho de clubes de futebol em diferentes ligas (2000–2025)

Projeto de análise exploratória e pré-processamento. Unidade de observação: uma partida.

## Estrutura
```text
analise-futebol/
├── data/
│   ├── raw/          # Matches.csv e EloRatings.csv originais
│   └── processed/    # Bases derivadas, com transformações documentadas
├── notebooks/
│   └── analise_futebol.ipynb
├── README.md
└── requirements.txt
```

## Fonte
[Kaggle — Club Football Match Data 2000–2025](https://www.kaggle.com/datasets/adamgbor/club-football-match-data-2000-2025)

Registre no notebook a data de obtenção, versão/snapshot, período efetivo, recortes e licença/condições de uso.

## Execução
Coloque `Matches.csv` e `EloRatings.csv` em `data/raw/`. Abra o notebook no Colab, disponibilize a pasta no Google Drive, ajuste `PROJECT_DIR` e execute as células em ordem.

O notebook começa inspecionando as colunas reais. Campos e códigos de competições devem ser confirmados na base/documentação antes de executar as análises.

## Limpeza e diagnóstico

Execute `python limpar.py` com pandas (testado com 2.3.3). As saídas ficam em `data/processed/`. Ao ler Matches_clean.csv com pandas, use `low_memory=False` e `parse_dates=["MatchDate"]`.

- Matches_clean.csv contém 238.854 partidas de 38 competições entre 28/07/2000 e 03/09/2026. Foram mantidas as 48 colunas. Quatro partidas sem resultado final ficaram em partidas_incompletas.csv.
- EloRatings_clean.csv contém 273.972 avaliações em 629 datas entre 01/07/2000 e 01/09/2026, com 984 nomes de clubes e 19 países. Não houve ausências nem necessidade de excluir avaliações.
- Não foram encontradas duplicatas por competição, data, mandante e visitante ou por data, clube e país. Os resultados informados conferem com os placares.
- alteracoes.csv registra 43 nomes com espaços externos removidos, 15 odds decimais até 1 e dois handicaps de -99,9 tratados como ausentes. Em 20 pares de contagens contraditórias, ambos os campos de chutes da equipe ficaram vazios. Valores extremos sem contradição comprovada foram preservados.
- qualidade.csv mostra as ausências por coluna antes e depois da limpeza. Os campos vazios foram mantidos sem imputação. Apenas 140.711 partidas (58,91%) têm Elo para ambos os times. As avaliações são periódicas e a cobertura de clubes difere entre as bases.

Na amostra completa, os mandantes venceram 44,57% dos jogos, os visitantes venceram 28,93% e houve 26,50% de empates. A média foi de 2,64 gols por partida. Para o recorte do título, filtre as datas até 31/12/2025.
