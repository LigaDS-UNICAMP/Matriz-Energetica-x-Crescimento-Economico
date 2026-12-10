📊 Matriz Energética x Crescimento Econômico

Mostrar imagem Mostrar imagem Mostrar imagem Mostrar imagem

Resumo Executivo: Investigação da relação entre a composição da matriz energética dos países e o seu desempenho econômico ao longo do tempo. A base utilizada é o Energy Data do Our World in Data (23.232 observações país-ano, 130 variáveis, 1900–2025). O entregável desta versão é a análise exploratória (EDA) de 165 países entre 1972 e 2022; clusterização (K-Means), regressão linear exploratória e aplicação em Streamlit fazem parte do escopo, mas ainda não estão neste repositório.

📌 Contexto e Objetivos

A transição energética é um dos principais desafios econômicos e ambientais do século XXI. Governos e instituições defendem a expansão das fontes renováveis como estratégia de crescimento sustentável, mas a relação entre matriz energética e desenvolvimento econômico continua complexa e multifatorial: algumas economias desenvolvidas têm alta participação de renováveis, enquanto outras ainda dependem fortemente de combustíveis fósseis.

As perguntas norteadoras do projeto:

A dependência de combustíveis fósseis está associada a maior crescimento econômico?
Países em transição energética apresentam comportamento distinto?
Existem "perfis energéticos" globais?
A matriz energética pode explicar parte da variação no crescimento do PIB?

Objetivos:

Objetivo 1: Realizar a limpeza, tratamento e análise exploratória dos dados (EDA). ✅ Concluído
Objetivo 2: Identificar perfis estruturais de países por clusterização (K-Means, com PCA para visualização). ⏳ Previsto — fora desta versão
Objetivo 3: Avaliar o poder explicativo de variáveis energéticas sobre o PIB (regressão linear, treino/teste, MAE e RMSE) e construir uma aplicação interativa em Streamlit. ⏳ Previsto — fora desta versão
🗂️ Estrutura do Repositório
text
├── data/               # owid-energy-data.csv (base bruta do Our World in Data)
├── images/             # Gráficos exportados do notebook e usados neste README
├── notebook/           # 01_exploracao_dados.ipynb (EDA)
├── src/                # Reservado para o app Streamlit (Sprint 5)
├── .gitignore          # Arquivos ignorados pelo controle de versão
├── requirements.txt    # Dependências e bibliotecas do projeto
└── README.md           # Documentação principal do projeto
🚀 Cronograma de Desenvolvimento (Sprints)
🔹 Sprint 1 — Definição do Problema, Entendimento da Base e Preparação dos Dados ✅
Fonte dos Dados: Our World in Data — Energy Data (CSV direto)
Recorte: linhas com PIB (gdp) disponível, últimos 50 anos da série (1972–2022) e apenas países com código ISO de 3 letras, o que remove agregados regionais como "World" ou "Europe". Resultado: 165 países e 7.641 observações país-ano.
Variáveis selecionadas: gdp, population, primary_energy_consumption, energy_per_capita, energy_per_gdp, renewables_share_energy, fossil_share_energy e emissões de gases de efeito estufa per capita (ghg_per_capita, calculada a partir de greenhouse_gas_emissions / population).
Notebook: notebook/01_exploracao_dados.ipynb
🔹 Sprint 2 — Análise Exploratória, Estrutural e Formulação de Hipóteses ✅
Principais etapas: distribuições, evolução temporal, correlações de Pearson e comparação entre países. O trabalho foi dividido em duas frentes: ambiental (renováveis, fósseis e emissões) e econômica (PIB e intensidade energética).
Notebook: notebook/01_exploracao_dados.ipynb
🔹 Sprint 3 — Capacitação em Modelagem Preditiva
Sprint formativa (regressão vs. classificação, treino/teste, overfitting, métricas). Sem código no repositório.
🔹 Sprint 4 — Clusterização e Modelagem Exploratória ⏳
Abordagem prevista: K-Means com variáveis normalizadas e interpretação econômica dos grupos; regressão linear para o PIB com treino/teste.
Métricas previstas: MAE e RMSE.
Resultado: ainda não incluído neste repositório.
🔹 Sprint 5 — Desenvolvimento em Streamlit ⏳
Ferramenta prevista: Streamlit (src/app.py), com comparação entre países e visualização dos clusters.
Resultado: ainda não incluído neste repositório.
🔹 Sprint 6 — Revisão Crítica e Apresentação Final
Revisão do pipeline, discussão de limitações e organização do repositório (este README).
💡 Principais Insights e Resultados

Todos os números abaixo são do recorte descrito na Sprint 1 (1972–2022, 165 países).

Evolução da participação de renováveis

Insight 1 — Renováveis e emissões: a participação de renováveis na matriz tem correlação negativa moderada com as emissões de gases de efeito estufa per capita (Pearson = −0,38, 1.817 observações país-ano). Países com mais renováveis tendem a emitir menos, mas a relação está longe de ser determinística.

Renováveis vs emissões per capita

Insight 2 — Renováveis e PIB: quase não há associação linear entre o PIB e a participação de renováveis (−0,04). A correlação entre PIB e consumo de energia primária é de 0,96, o que reflete sobretudo o tamanho das economias.

Correlação entre variáveis

PIB vs participação de renováveis

Insight 3 — Renováveis e fósseis: as duas participações são fortemente opostas (−0,89), então a transição energética aparece como substituição de uma fonte pela outra.
Insight 4 — Perfis extremos: entre 2020 e 2022, Islândia (84,2%), Noruega (70,6%) e Suécia (51,2%) lideram o uso de renováveis, seguidas por Brasil (46,1%) e Nova Zelândia (41,0%). No outro extremo, Turcomenistão, Trinidad e Tobago, Kuwait, Arábia Saudita e Catar têm quase 100% de matriz fóssil. Considerando todo o período 1972–2022, quatro dos cinco países com menor participação de renováveis são do Oriente Médio (Kuwait, Arábia Saudita, Catar e Omã).

⚠️ Limitações: esta é uma análise exploratória. Correlação não implica causalidade, e a EDA usa o nível do PIB, não o seu crescimento (a pergunta central do projeto). A modelagem preditiva e a clusterização ainda não foram incluídas.

▶️ Como Executar Localmente (Passo a Passo)

Pré-requisitos: Ter o Python (marque "Add python.exe to PATH" na instalação) e o Git instalados no computador.

Abra o terminal na pasta desejada:
No Windows, abra o Explorador de Arquivos, entre na pasta onde deseja salvar o projeto (ex: Documentos), clique na barra de endereço lá em cima, digite cmd e pressione Enter.
Baixe o projeto (clone) e entre na pasta dele: (Execute um comando por vez, apertando Enter após cada linha)
bash
git clone https://github.com/LigaDS-UNICAMP/Matriz-Energetica-x-Crescimento-Economico.git
bash
cd Matriz-Energetica-x-Crescimento-Economico
Crie um ambiente virtual isolado (venv):
bash
python -m venv venv
Ative o ambiente virtual:
No Windows (Prompt de Comando / CMD):
bash
venv\Scripts\activate
No Linux / macOS:
bash
source venv/bin/activate

(Você saberá que funcionou quando aparecer (venv) no início da linha do terminal.)

Instale as bibliotecas necessárias:
bash
pip install -r requirements.txt
Abra o notebook de análise:
bash
jupyter notebook notebook/01_exploracao_dados.ipynb
O navegador abrirá automaticamente. Use Kernel → Restart & Run All para reproduzir todas as análises. A base data/owid-energy-data.csv já acompanha o repositório; para atualizá-la, baixe a versão mais recente pelo CSV direto e substitua o arquivo na pasta data/.
👥 Equipe Responsável
Maria Eduarda de Souza Gomes — Responsável pelo projeto · GitHub
João e Raissa — Análise Exploratória (frente ambiental) · GitHub
Victor e Duda — Análise Exploratória (frente econômica) · GitHub
Liga de Ciência de Dados (UNICAMP) — Gestão & Revisão Técnica
<!-- TODO: completar sobrenomes e links de GitHub dos membros (nomes extraídos dos cabeçalhos do notebook). -->

Fonte dos dados: Our World in Data — Energy Data.
