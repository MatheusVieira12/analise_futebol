# Análise de dados de futebol

Projeto da disciplina de Análise de Dados e Boas Práticas, desenvolvido por **Matheus Gabriel Vieira Coimbra**.

O objetivo é medir a vantagem de jogar em casa, comparar estatísticas de três ligas europeias e avaliar o ataque, a defesa e a eficiência ofensiva das equipes da Premier League.

## Fonte e abrangência

O arquivo `Matches.csv` integra o conjunto [Club Football Match Data 2000–2025, no Kaggle](https://www.kaggle.com/datasets/adamgbor/club-football-match-data-2000-2025). A base original contém 238.858 partidas e 48 variáveis. A base tratada reúne 238.854 partidas, 19 variáveis e 38 divisões.

O recorte geral da análise inclui **98.683 partidas de 27 divisões entre 2012 e 2024**. Os períodos seguem o ano civil da partida, com os dois extremos incluídos.

## Perguntas de investigação

### H1 — Mando de campo

1. Qual liga apresenta a maior vantagem de jogar em casa?
2. Como se distribuem as vitórias dos mandantes, os empates e as vitórias dos visitantes em cada liga?

### H2 — Comparação entre Premier League, La Liga e Serie A italiana

3. Quais ligas apresentam os maiores e os menores valores de cada indicador?
4. Quais equipes aplicaram mais goleadas em número absoluto e em proporção aos jogos disputados?

### H3 — Desempenho das equipes da Premier League

5. Quais equipes marcaram mais gols por partida?
6. Quais equipes sofreram menos gols por partida?
7. Quais equipes tiveram a maior eficiência ofensiva e como ela variou ano a ano?

## Metodologia

### Preparação e validação

O [notebook de carregamento](notebooks/dataset_carregamento.ipynb) seleciona e tipa as variáveis, padroniza o nome do Nottingham Forest na Premier League e verifica a unicidade da combinação de divisão, data, mandante e visitante.

Quatro partidas com placar ou resultado incompleto foram excluídas. As demais ausências foram preservadas. Quando as finalizações no alvo excediam o total de finalizações, apenas os dois campos da equipe afetada foram marcados como ausentes. O notebook confere o resultado pelo placar e relê o CSV exportado para verificar a igualdade com a base em memória.

### Indicadores e critérios de seleção

O [notebook de análise](notebooks/analise.ipynb) aplica os seguintes critérios.

| Indicador | Período | Cálculo e elegibilidade |
|---|---|---|
| Mando de campo | 2012–2024 | Cada resultado é dividido pelo total de partidas da divisão. A vantagem corresponde ao percentual de vitórias dos mandantes menos o dos visitantes, em pontos percentuais. |
| Estatísticas das três ligas | 2018–2024 | Para cada indicador de contagem, somam-se os valores das duas equipes e calcula-se a média das partidas válidas. A cobertura mínima é de 90% dos jogos da liga. O notebook também apresenta a cobertura de 2012–2024. |
| Goleadas | 2012–2024 | Vitórias por quatro ou mais gols de diferença. A taxa divide as goleadas pelo total de jogos da equipe na liga. Apenas o ranking proporcional exige pelo menos 38 partidas. |
| Ataque e defesa | 2012–2024 | Maior média de gols marcados e menor média de gols sofridos por partida, com pelo menos 38 jogos por equipe. |
| Eficiência ofensiva | 2018–2024 | Total de gols dividido pelo total de finalizações, em percentual, nos jogos com ambos os dados. Exige cobertura mínima de 90% e total de finalizações positivo. |

Na Premier League, o ranking de eficiência exige 38 partidas válidas no período. A evolução anual acompanha as quatro primeiras equipes desse ranking e exige 19 partidas válidas por equipe no ano.

## Principais resultados

- **Mando de campo** — A MLS apresentou a maior vantagem, com 25,40 pontos percentuais. Os mandantes venceram 50,11% dos jogos, os visitantes venceram 24,71% e houve empate em 25,19%.
- **Comparação entre ligas** — A Premier League teve as maiores médias de gols (2,861) e finalizações (25,434) por partida. A La Liga teve as menores médias nesses indicadores (2,560 e 23,469). A Serie A italiana liderou em eficiência ofensiva (11,830%).
- **Goleadas** — O Barcelona liderou os dois rankings, com 87 goleadas em 497 partidas (17,51%).
- **Premier League** — O Manchester City liderou em ataque e defesa, com 2,32 gols marcados e 0,89 sofridos por partida. Também teve a maior eficiência ofensiva de 2018 a 2024 (13,87%), seguido por Arsenal (13,55%), Tottenham (13,54%) e Liverpool (12,97%).

## Tecnologias e estrutura

Os notebooks usam Python, pandas, NumPy, Matplotlib e IPython. Podem ser executados no Jupyter ou no VS Code com a extensão Jupyter. As saídas salvas do carregamento registram Python 3.13.16, pandas 3.1.2 e Matplotlib 3.11.2.

| Caminho | Conteúdo |
|---|---|
| `data/raw/Matches.csv` | Partidas originais usadas no carregamento |
| `data/raw/EloRatings.csv` | Dados de Elo disponíveis no projeto e fora do escopo dos dois notebooks |
| `data/processed/Matches_clean.csv` | Base tratada usada na análise |
| `notebooks/dataset_carregamento.ipynb` | Diagnóstico, tratamento, validação e exportação |
| `notebooks/analise.ipynb` | Sete perguntas, tabelas, rankings e gráficos |

## Como executar

1. Abra a raiz do projeto e confirme que `data/raw/Matches.csv` está disponível.
2. No terminal, instale as dependências no ambiente Python escolhido e inicie o JupyterLab.

   ```sh
   python -m pip install pandas numpy matplotlib ipython ipykernel jupyterlab
   python -m jupyterlab
   ```

3. Selecione o mesmo ambiente como kernel. Execute todas as células de `notebooks/dataset_carregamento.ipynb` em ordem. Essa etapa grava ou substitui `data/processed/Matches_clean.csv`.
4. Execute `notebooks/analise.ipynb` do início ao fim. Se a base tratada já estiver disponível, é possível executar apenas este notebook.

## Limitações

As divisões têm coberturas temporais diferentes e podem apresentar inconsistências nas datas. Os anos civis podem abranger partes de duas temporadas. A disponibilidade de estatísticas varia por indicador, por isso as médias podem usar conjuntos diferentes de partidas. Os resultados são descritivos e não estabelecem causalidade nem preveem partidas futuras.
