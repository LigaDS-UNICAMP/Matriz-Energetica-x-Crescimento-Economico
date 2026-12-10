📊 Matriz Energética x Crescimento Econômico — LigaDS UNICAMP

Mostrar imagem Mostrar imagem Mostrar imagem Mostrar imagem Mostrar imagem Mostrar imagem Mostrar imagem

Resumo Executivo: Investigação da relação entre a composição da matriz energética dos países e o seu desempenho econômico ao longo do tempo. A base utilizada é o Energy Data do Our World in Data (23.232 observações país-ano, 130 variáveis, 1900–2025). O entregável desta versão é a análise exploratória (EDA) de 165 países entre 1972 e 2022. Clusterização (K-Means), regressão linear exploratória e aplicação em Streamlit fazem parte do escopo, mas ainda não estão neste repositório.

🔗 Fonte dos dados: Our World in Data — Energy (o dashboard interativo em Streamlit será linkado aqui quando for publicado)

📈 O Projeto em Números
🔢 Indicador	📌 Valor
Base original	23.232 linhas × 130 colunas (1900–2025)
Recorte da análise	gdp disponível, últimos 50 anos da série (1972–2022)
Países analisados	165 (somente códigos ISO de 3 letras)
Observações país-ano	7.641
Notebook	notebook/01_exploracao_dados.ipynb
📌 Contexto e Objetivos

A transição energética é um dos principais desafios econômicos e ambientais do século XXI. Governos e instituições defendem a expansão das fontes renováveis como estratégia de crescimento sustentável, mas a relação entre matriz energética e desenvolvimento econômico continua complexa e multifatorial: algumas economias desenvolvidas têm alta participação de renováveis, enquanto outras ainda dependem fortemente de combustíveis fósseis.

❓ Perguntas norteadoras
Fósseis e crescimento: A dependência de combustíveis fósseis está associada a maior crescimento econômico?
Transição energética: Países em transição energética apresentam comportamento distinto?
Perfis globais: Existem "perfis energéticos" globais?
Poder explicativo: A matriz energética pode explicar parte da variação no crescimento do PIB?
🎯 Objetivos
Objetivo 1: Realizar a limpeza, tratamento e análise exploratória dos dados (EDA). ✅ Concluído
Objetivo 2: Identificar perfis estruturais de países por clusterização (K-Means, com PCA para visualização). ⏳ Previsto — fora desta versão
Objetivo 3: Avaliar o poder explicativo de variáveis energéticas sobre o PIB (regressão linear, treino/teste, MAE e RMSE) e construir uma aplicação interativa em Streamlit. ⏳ Previsto — fora desta versão
🧰 Tecnologias e Conceitos
🐍 Linguagem: Python 3.11+
📚 Bibliotecas: pandas (tratamento de dados), numpy, matplotlib e seaborn (visualização), jupyter (notebooks)
🧠 Conceitos aplicados: Análise Exploratória de Dados (EDA), correlação de Pearson, análise temporal, comparação entre países
🔮 Previstos no escopo: normalização de variáveis, K-Means, PCA, Regressão Linear, MAE/RMSE, Streamlit
🗂️ Estrutura do Repositório
text
├── data/               # owid-energy-data.csv (base bruta do Our World in Data)
├── images/             # Gráficos exportados do notebook e usados neste README
├── notebook/           # 01_exploracao_dados.ipynb (EDA)
├── src/                # Reservado para o app Streamlit (Sprint 5)
├── .gitignore          # Arquivos ignorados pelo controle de versão
├── requirements.txt    # Dependências e bibliotecas do projeto
└── README.md           # Documentação principal do projeto
🗃️ Sobre os Dados
🌍 Fonte: Our World in Data — Energy Data · CSV direto
🧹 Recorte aplicado:
mantidas apenas as linhas com PIB (gdp) disponível (série de 1950 a 2022);
janela dos últimos 50 anos (1972–2022);
apenas países com código iso_code de 3 letras, o que remove agregados como "World" ou "Europe".
🔑 Variáveis selecionadas
Variável	O que representa
gdp	PIB — indicador de desempenho econômico
population	População — variável de controle contra distorções de tamanho
primary_energy_consumption	Consumo total de energia do país
energy_per_capita	Energia per capita — compara intensidade energética entre países
energy_per_gdp	Intensidade energética da economia (energia necessária por unidade de riqueza)
renewables_share_energy	Participação de renováveis na matriz — variável central do projeto
fossil_share_energy	Dependência de fósseis — complementa a análise da transição
ghg_per_capita	Emissões de gases de efeito estufa per capita, calculada como greenhouse_gas_emissions / population

📝 Nota: o planejamento inicial citava co2_per_capita, que não existe nesta versão do dataset. O grupo usou ghg_per_capita (derivada) no lugar.

🚀 Cronograma de Desenvolvimento (Sprints)
Sprint	Tema	Status
1	Definição do problema e preparação dos dados	✅ Concluída
2	EDA e formulação de hipóteses	✅ Concluída
3	Capacitação em modelagem preditiva	📚 Formativa
4	Clusterização e modelagem exploratória	⏳ Fora desta versão
5	Aplicação em Streamlit	⏳ Fora desta versão
6	Revisão crítica e apresentação final	📝 Este README
🔹 Sprint 1 — Definição do Problema, Entendimento da Base e Preparação dos Dados
Fonte dos Dados: Our World in Data — Energy Data
Principais etapas: análise estrutural do dataset, delimitação do escopo, seleção justificada de variáveis, tratamento de valores ausentes e construção do dataset consolidado.
Notebook: notebook/01_exploracao_dados.ipynb
🔹 Sprint 2 — Análise Exploratória, Estrutural e Formulação de Hipóteses
Principais etapas: distribuições, evolução temporal, correlações de Pearson e comparação entre países.
Divisão em frentes: Ambiental (renováveis, fósseis e emissões) e Econômica (PIB e intensidade energética).
Notebook: notebook/01_exploracao_dados.ipynb
🔹 Sprint 3 — Capacitação em Modelagem Preditiva
Conteúdo: regressão vs. classificação, variável alvo, divisão treino/teste, overfitting e métricas. Sprint formativa, sem código no repositório.
🔹 Sprint 4 — Clusterização e Modelagem Exploratória ⏳
Abordagem prevista: K-Means com variáveis normalizadas e interpretação econômica dos grupos; regressão linear para o PIB com treino/teste.
Métricas previstas: MAE e RMSE.
Resultado: ainda não incluído neste repositório.
🔹 Sprint 5 — Desenvolvimento em Streamlit ⏳
Ferramenta prevista: Streamlit (src/app.py).
Funcionalidades previstas: comparação entre países e visualização dos clusters.
Resultado: ainda não incluído neste repositório.
🔹 Sprint 6 — Revisão Crítica e Apresentação Final
Entregas: revisão do pipeline, discussão de limitações, organização do repositório e escrita deste README.
💡 Principais Insights e Resultados

Todos os números abaixo são do recorte 1972–2022, 165 países.

📉 Evolução da participação de renováveis

Evolução da participação de renováveis

🌱 Insight 1 — Renováveis e emissões

A participação de renováveis tem correlação negativa moderada com as emissões de gases de efeito estufa per capita (Pearson = −0,38, 1.817 observações país-ano). Países com mais renováveis tendem a emitir menos, mas a relação está longe de ser determinística.

Renováveis vs emissões per capita

💰 Insight 2 — Renováveis e PIB

Quase não há associação linear entre o PIB e a participação de renováveis (−0,04). Já a correlação entre PIB e consumo de energia primária é de 0,96, o que reflete sobretudo o tamanho das economias.

Correlação entre variáveis

PIB vs participação de renováveis

🔄 Insight 3 — Renováveis x fósseis

As duas participações são fortemente opostas (−0,89): a transição energética aparece como substituição de uma fonte pela outra.

🏆 Insight 4 — Perfis extremos
Mais renováveis (média 2020–2022): 🇮🇸 Islândia (84,2%), 🇳🇴 Noruega (70,6%), 🇸🇪 Suécia (51,2%), 🇧🇷 Brasil (46,1%) e 🇳🇿 Nova Zelândia (41,0%).
Menos renováveis: Turcomenistão, Trinidad e Tobago, Kuwait, Arábia Saudita e Catar, todos com quase 100% de matriz fóssil.
Série completa (1972–2022): 4 dos 5 países com menor participação de renováveis são do Oriente Médio (Kuwait, Arábia Saudita, Catar e Omã).
⚠️ Limitações
Correlação não implica causalidade: os resultados são exploratórios.
Nível vs. crescimento: a EDA usa o nível do PIB, e não o seu crescimento, que é a pergunta central do projeto.
Modelagem pendente: clusterização e regressão ainda não foram incluídas.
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
O navegador abrirá automaticamente. Use Kernel → Restart & Run All para reproduzir todas as análises.
A base data/owid-energy-data.csv já acompanha o repositório. Para atualizá-la, baixe a versão mais recente pelo CSV direto e substitua o arquivo na pasta data/.
👥 Equipe Responsável
Maria Eduarda de Souza Gomes — Responsável pelo projeto · GitHub
João e Raissa — Análise Exploratória (frente ambiental) · GitHub
Victor e Duda — Análise Exploratória (frente econômica) · GitHub
Liga de Ciência de Dados (UNICAMP) — Gestão & Revisão Técnica
<!-- TODO: completar sobrenomes e links de GitHub dos membros (nomes extraídos dos cabeçalhos do notebook). -->
📚 Fonte e Créditos
🌍 Dados: Our World in Data — Energy Data
🏛️ Instituição: Universidade Estadual de Campinas (UNICAMP) · Liga de Ciência de Dados
