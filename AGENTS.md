# Orientações ao Codex — MVP de análise exploratória de futebol

Este arquivo transfere o contexto de trabalho do ChatGPT para o Codex. Deve ficar na raiz do projeto. Antes de modificar qualquer arquivo, inspecione a estrutura e o notebook existentes: o histórico abaixo registra o progresso relatado pelo aluno, não garante que todos os códigos estejam salvos ou que o kernel esteja no estado esperado.

## 1. Objetivo e escopo

Desenvolver um projeto acadêmico de análise exploratória e pré-processamento sobre partidas de futebol nas primeiras divisões nacionais. A análise é descritiva; não é necessário treinar modelos de machine learning.

Fonte principal: Club Football Match Data (2000–2025), de Adam Gábor:
- Kaggle: https://www.kaggle.com/datasets/adamgbor/club-football-match-data-2000-2025
- Documentação do autor: https://adamgabor.eu/img/portfolio/GaborA_MatchData.pdf
- Repositório do autor: https://github.com/xgabora/Club-Football-Match-Data

Os arquivos locais usados na conversa contêm aproximadamente 238.858 partidas e 273.972 registros de Elo, respectivamente, antes da limpeza. Apesar do título do dataset, a cópia utilizada também contém partidas de 2026. Verifique as datas mínima e máxima e documente a versão/data de obtenção real, condições de uso e eventuais temporadas incompletas.

Unidade de observação: uma partida em Matches.csv. EloRatings.csv registra pontuações Elo por clube e data. HomeElo e AwayElo já constam em Matches.csv; a base de Elo é complementar, não é obrigatório fazer merge e nem criar uma quarta investigação.

## 2. Perguntas oficiais de investigação

### H1 — Vantagem do mando de campo
Qual é a influência do mando de campo na probabilidade de vitória nas diferentes ligas?
- Qual liga apresenta maior vantagem de mando?
- Qual o percentual de vitórias dos mandantes, visitantes e empates?
- Como a vantagem varia ao longo dos anos?

Use frequência observada como estimativa descritiva da probabilidade, sem afirmar causalidade. Indicador sugerido: taxa de vitória mandante menos taxa de vitória visitante, em pontos percentuais.

### H2 — Comparação de desempenho entre ligas
Quais ligas se destacam considerando os indicadores estatísticos disponíveis?
- Média de gols por partida, finalizações, finalizações no alvo, eficiência ofensiva, escanteios, faltas e cartões.
- Precisão: finalizações no alvo / finalizações.
- Eficiência ofensiva: gols / finalizações.
- Definir objetivamente os critérios de comparação com o aluno; não assumir que mais faltas ou cartões indicam qualidade superior. Não inventar pesos para ranking geral.
- Calcular numeradores e denominadores sobre o mesmo subconjunto válido, registrar as quantidades e tratar denominadores zero sem substituir valores desconhecidos por zero.

### H3 — Desempenho das equipes
Quais equipes se destacam pelas maiores médias de gols marcados e sofridos nas primeiras divisões?
- Considerar jogos como mandante e visitante; organizar por liga e equipe.
- Opcionalmente complementar com eficiência ofensiva, defesa e mando.
- Definir com o aluno uma quantidade mínima de partidas para rankings, mostrando o número de jogos.

## 3. Projeto local e organização

Caminho informado pelo aluno no Windows:
C:\Users\PC\Desktop\projetos\analise_futebol

Estrutura pretendida (inspecione a estrutura real antes de alterar):
- data/raw/Matches.csv
- data/raw/EloRatings.csv
- data/processed/
- notebooks/analise_futebol.ipynb (o nome real pode ser diferente)
- README.md
- requirements.txt
- .gitignore

Usar Python, pandas, numpy, matplotlib e pathlib. O aluno prefere não usar seaborn. O notebook final deve reunir o código e o relatório, com células organizadas. Trabalhar no VS Code/Jupyter localmente e preparar a entrega reproduzível no Colab.

Preservar os CSVs brutos. Carregar Matches.csv com low_memory=False. Trabalhar em um único DataFrame principal, df_matches, evitando cópias intermediárias desnecessárias. Ao final do pré-processamento, salvar a versão tratada em data/processed/Matches_clean.csv. Caso Parquet seja considerado, combinar com o aluno; CSV é o formato padrão pretendido. CSV não preserva os dtypes, então documentar ou reaplicar a tipagem na leitura posterior. Não sobrescrever raw nem editar manualmente milhares de linhas do CSV.

## 4. Estado da limpeza relatado

Confira o notebook e reproduza as verificações antes de assumir que foram executadas. Não refaça o projeto do zero se já houver células válidas.

### 4.1. Diagnóstico inicial
- Matches.csv: 238.858 linhas, 48 colunas.
- EloRatings.csv: 273.972 linhas, 4 colunas (date, club, country, elo).
- Foram verificadas dimensões, head, info, estatísticas descritivas, ausências, datas e divisões.
- DtypeWarning de MatchTime foi resolvido na leitura com low_memory=False.
- Duplicidades completas e pela chave natural Division, MatchDate, HomeTeam, AwayTeam foram verificadas, sem ocorrências relatadas.

### 4.2. Seleção de colunas
Remover apenas as 20 colunas:
MatchTime, C_LTH, C_LTA, C_VHD, C_VAD, C_HTB, C_PHB,
HandiSize, HandiHome, HandiAway,
OddHome, OddDraw, OddAway, MaxHome, MaxDraw, MaxAway,
Over25, Under25, MaxOver25, MaxUnder25.

Restam 28 colunas originais. Form3/5 e resultados de primeiro tempo foram mantidos nessa etapa, apesar de não serem essenciais às três perguntas; não remover novas colunas sem verificar a necessidade com o aluno.

### 4.3. Resultados ausentes
Excluir somente linhas sem FTHome, FTAway ou FTResult. Foram encontradas quatro partidas e removê-las deixou 238.854 linhas antes de filtrar as divisões. Verificar novamente com isna().sum(). Não usar dropna() no DataFrame inteiro.

### 4.4. Tipagem
- MatchDate: datetime64[ns] (validar possíveis datas inválidas).
- Division, FTResult, HTResult: category.
- HomeTeam, AwayTeam: string.
- HomeElo, AwayElo: float64.
- FTHome, FTAway: int64, pois já não têm nulos.
- Form3Home, Form5Home, Form3Away, Form5Away, HTHome, HTAway e todas as 12 estatísticas detalhadas: Int64 do pandas, com suporte a pd.NA.
- Antes de converter contagens, verificar valores negativos e fracionários.
- Não é necessário adicionar Year permanentemente agora. Usar MatchDate.dt.year durante as análises; se já existir no notebook, decidir se deve permanecer.

### 4.5. Consistência dos dados
Verificações realizadas ou propostas:
- FTResult deve ser H quando FTHome > FTAway, A quando FTHome < FTAway, D em empate.
- Gols e contagens não devem ser negativos nem fracionários.
- HTHome/HTAway não devem exceder os respectivos placares finais, quando disponíveis.
- HomeTeam e AwayTeam não devem ser iguais.
- HomeTarget <= HomeShots e AwayTarget <= AwayShots, quando ambos estiverem preenchidos.
- Não excluir zeros válidos ou outliers automaticamente; investigar extremos e distinguir erro de registro de observação real.

Foram identificadas 17 partidas com finalizações inconsistentes antes do filtro de divisões. A decisão foi preservar as partidas e invalidar somente o par de atributos do lado afetado (HomeShots/HomeTarget ou AwayShots/AwayTarget), atribuindo pd.NA aos dois, pois não sabemos qual valor está errado. Use máscaras calculadas antes da alteração, com fillna(False) quando necessário. Verifique se restaram violações. Não substituir por zero ou inverter valores arbitrariamente. Confirme se o tratamento já está efetivamente aplicado no notebook.

### 4.6. Primeiras divisões
Excluir as divisões inferiores E1, E2, E3, EC, D2, F2, I2, SP2, SC1, SC2, SC3, verificando antes/depois os códigos presentes e removendo categorias não utilizadas.

Os 27 códigos das primeiras divisões observados após o filtro foram:
ARG, AUT, B1, BRA, CHN, D1, DEN, E0, F1, FIN, G1, I1, IRL, JAP, MEX, N1, NOR, P1, POL, ROM, RUS, SC0, SP1, SUI, SWE, T1, USA.

Mapeamento para o relatório: Argentina, Áustria, Bélgica, Brasil, China, Alemanha, Dinamarca, Inglaterra, França, Finlândia, Grécia, Itália, Irlanda, Japão, México, Países Baixos, Noruega, Portugal, Polônia, Romênia, Rússia, Escócia, Espanha, Suíça, Suécia, Turquia, Estados Unidos, respectivamente. Verificar a nomenclatura histórica das competições se necessário. Não confundir ROM com ROU ou JAP com JPN: respeitar os códigos presentes no arquivo.

## 5. Estratégia definitiva para valores ausentes e recortes

Não fazer web scraping, nem preencher estatísticas ausentes com zero, média ou mediana. Preservar todas as partidas com resultado válido no DataFrame principal das 27 ligas.

As 12 colunas estatísticas são:
HomeShots, AwayShots, HomeTarget, AwayTarget, HomeFouls, AwayFouls,
HomeCorners, AwayCorners, HomeYellow, AwayYellow, HomeRed, AwayRed.

O diagnóstico revelou cerca de 58% de ausências em estatísticas detalhadas após filtrar as primeiras divisões. Foram observadas 57.204 partidas completas nos 12 indicadores históricos, concentradas em 11 ligas. As demais 16 ligas apresentaram 0% de partidas simultaneamente completas (não significa necessariamente que todos os indicadores estejam ausentes).

Foi feita uma comparação efetiva entre recortes iniciados em 2000, 2018, 2020, 2023, 2024 e 2025. A partir de 2018, as seguintes 11 ligas apresentam cobertura conjunta muito alta:
- E0 (Premier League), D1 (Bundesliga), SP1 (La Liga), I1 (Serie A), F1 (Ligue 1), N1 (Eredivisie), P1 (Primeira Liga), SC0 (Scottish Premiership): 100% relatado.
- G1 (Grécia): 99,80%.
- B1 (Bélgica): 99,67%.
- T1 (Turquia): 98,94%.

A escolha acordada é:
- H1 e H3: todas as 27 ligas, de 2000 até a última data disponível em 2026.
- H2: somente B1, D1, E0, F1, G1, I1, N1, P1, SC0, SP1 e T1, a partir de 2018 até a última data disponível.

A cobertura de 90% foi um critério metodológico sugerido, não uma regra universal. Recalcular resultados do notebook real, indicar registros disponíveis e verificar o período efetivamente coberto por cada liga, principalmente 2026 parcial. Na comparação por ano/temporada, evitar comparação de calendários incompletos sem ressalvas.

Não aplicar esse recorte de H2 ao arquivo principal: criar filtros temporários somente durante a respectiva análise. No cálculo dos indicadores, documentar a política de casos completos ou de disponibilidade por métrica, com denominadores alinhados e contagens. Não somar estatísticas mandante/visitante se uma das duas for desconhecida.

## 6. Próximo passo imediato

O aluno pediu simplificação após muitas etapas. Pare de propor diagnósticos redundantes. Lendo o notebook existente:
1. Conferir que a limpeza executada é consistente com as decisões acima e que nenhuma etapa pendente impede a exportação.
2. Validar dimensão, códigos, chaves duplicadas, dtypes, ausência de nulos nos resultados e coerência dos placares/finalizações.
3. Salvar df_matches em data/processed/Matches_clean.csv com index=False e encoding UTF-8. Conferir que o arquivo pode ser relido. Não sobrescrever os originais. Não descartar registros com nulos nas estatísticas.
4. Começar H1 (mando), depois H2 e H3, uma seção por vez. Auxiliar na implementação e mostrar as saídas; o aluno deve interpretar os resultados.

Não é preciso criar o recorte separado de estatísticas neste momento. Não refazer códigos existentes, introduzir pipelines complexos, mudar a fonte ou treinar modelos sem solicitação. Explicar cada mudança de forma direta e em português.

## 7. Exigências acadêmicas (enunciado MVP)

O notebook é o relatório do trabalho. Utilizar o template oficial e preservar seus títulos principais:
https://colab.research.google.com/drive/183mCH-PPPs8MLtcgq2Z1CeHzEJNyMXgJ?usp=sharing

- Apresentar problema, relevância, unidade de observação, H1–H3, fonte, versão/data de obtenção, período, recortes e condições de uso. Incluir dicionário de cada variável efetivamente utilizada, significado, tipo, unidades, códigos e ausência.
- Apresentar dimensões, inspeção, tipos, ausências, duplicidades, inconsistências e valores extremos. Estatísticas numéricas pertinentes devem incluir mínimo, máximo, mediana, moda, média, desvio-padrão e número de ausências; para categorias, frequências. Examinar distribuições e relações pertinentes.
- Registrar ao menos D1–D3: problema evidenciado, alternativas, decisão e justificativa, verificação e limitação. Sugestões: D1 seleção de atributos/escopo; D2 tratamento de resultados ausentes e inconsistências; D3 preservação dos nulos estatísticos e comparação efetiva dos recortes (2000 x 2018 x demais). Incluir medidas antes/depois.
- Após cada figura ou conjunto explícito de painéis, o aluno deve escrever sua própria interpretação específica sustentada por evidência, vinculada a uma pergunta e acompanhada de limitações. Não afirmar causalidade ou significância estatística não verificada.
- Conclusão: o aluno deve responder H1–H3 com suas evidências, incertezas, limitações e próximos passos. Não são necessários modelos de ML. Justificar a não aplicação da divisão treino/teste e de técnicas preditivas nesta análise descritiva.
- Preservar a declaração de uso de IA. Não colocar prompts de IA no notebook. Remover placeholders, TODO[MVP], células de exemplo e instruções do template na entrega final. Incluir checklist de entrega com localização dos itens e justificativa de não aplicabilidade.
- Entrega: notebook .ipynb no GitHub público; link do Colab com permissão de leitura e escrita exigida pelo enunciado; dados acessíveis ao avaliador sem credenciais do aluno; não depender exclusivamente de caminhos locais Windows. Verificar as condições de uso antes de publicar os dados. Documentar dependências/versões e garantir execução completa em um Colab novo. Respeitar o prazo/commit de entrega.

**Regra de integridade acadêmica:** o enunciado permite IA como apoio operacional/técnico (programação, tratamento, gráficos, implementação de métodos e correção de erros). A interpretação, identificação de padrões, insights e conclusões são responsabilidade do aluno. Não gerar automaticamente essas partes para apresentação como trabalho do aluno. Solicitar que ele formule suas próprias interpretações; ajudar com perguntas orientadoras e revisão de coerência.

Critérios: execução 1 ponto, documentação 2, código limpo 1, análise de dados 2, checklist e pré-processamento 2, capricho/qualidade 2.
