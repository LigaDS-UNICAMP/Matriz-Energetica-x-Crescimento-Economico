# ⚡ Análise da Relação entre Matriz Energética e Crescimento Econômico

![Status](https://img.shields.io/badge/Status-EDA%20Conclu%C3%ADda-brightgreen)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Liga DS](https://img.shields.io/badge/Liga%20de%20Data%20Science-FCA%20%2F%20UNICAMP-red)

## 📋 Resumo Executivo

Este projeto investiga a relação entre a composição da matriz energética dos países e seu desempenho econômico ao longo do tempo, utilizando dados históricos globais do **Our World in Data (OWID)**. A etapa atual contempla a **Análise Exploratória de Dados (EDA)** abrangendo o recorte recente de 50 anos (1972–2022) para países com dados consolidados de Produto Interno Bruto (PIB), avaliando tendências de transição energética, intensidade de emissões de gases de efeito estufa (GEE) e eficiência energética (`energy_per_gdp`).

---

## 🎯 Contexto e Objetivos

A transição energética é um dos principais desafios econômicos e ambientais do século XXI. Enquanto algumas economias apresentam alta participação de fontes renováveis, outras mantêm forte dependência de combustíveis fósseis para sustentar sua atividade econômica.

**Perguntas norteadoras:**
- Existe associação entre participação de energias renováveis e desempenho/crescimento econômico?
- Países com maior participação de renováveis apresentam menores emissões per capita de gases de efeito estufa?
- Economias mais ricas consomem proporcionalmente mais energia ou apresentam maior eficiência energética?
- Existem perfis energéticos distintos entre países e regiões (Sprint 4 — previsto)?

**Objetivos do projeto:**
1. Construir uma base analítica consolidada a partir do dataset global de energia do OWID.
2. Realizar análise temporal, ambiental e econômica das matrizes energéticas nacionais.
3. Identificar perfis estruturais de países via clusterização com K-Means *(previsto)*.
4. Avaliar de forma exploratória o poder explicativo de indicadores energéticos sobre o PIB via Regressão Linear *(previsto)*.
5. Disponibilizar uma aplicação interativa em Streamlit para exploração dos resultados *(previsto)*.

---

## 📁 Estrutura do Repositório

```text
├── data/
│   └── owid-energy-data.csv          # Base de dados principal (Our World in Data)
├── images/                           # Gráficos gerados na análise exploratória
├── notebook/
│   └── 01_exploracao_dados.ipynb     # Notebook limpo de limpeza e EDA (Sprints 1 e 2)
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 🏃 Sprints

- [x] **Sprint 1 — Definição do Problema, Entendimento da Base e Preparação dos Dados:** Análise estrutural da base (23.232 registros e 130 variáveis entre 1900 e 2025), filtragem de agregados regionais via `iso_code` de 3 letras, seleção de registros com `gdp` válido e delimitação do recorte temporal de 50 anos.
- [x] **Sprint 2 — Análise Exploratória, Estrutural e Formulação de Hipóteses:** Análise de distribuições, séries históricas de fontes renováveis e fósseis, criação da métrica `ghg_per_capita`, matriz de correlação de Pearson e comparações econômicas (`energy_per_capita` e `energy_per_gdp`).
- [ ] **Sprint 3 — Capacitação em Modelagem Preditiva:** *(Etapa formativa interna da Liga).*
- [ ] **Sprint 4 — Clusterização e Modelagem Exploratória:** *(Previsto / código ainda não incluído no repositório)* — Agrupamento via K-Means com redução de dimensionalidade (PCA) e Regressão Linear exploratória.
- [ ] **Sprint 5 — Desenvolvimento em Streamlit:** *(Previsto / código ainda não incluído no repositório)* — Interface interativa para comparação de países e visualização dos clusters.
- [ ] **Sprint 6 — Revisão Crítica, Avaliação Final e Apresentação:** *(Em andamento / organização do repositório).*

---

## 💡 Insights

Os achados abaixo referem-se à etapa de Análise Exploratória (`notebook/01_exploracao_dados.ipynb`), considerando países com código ISO-3 e dados válidos de PIB no recorte histórico recente:

1. **Relação inversa entre renováveis e emissões per capita:** Observa-se uma correlação linear negativa moderada ($r = -0.38$) entre a participação de energias renováveis na matriz (`renewables_share_energy`) e as emissões de gases de efeito estufa per capita (`ghg_per_capita`).
2. **Heterogeneidade estrutural na adoção de renováveis:** A maioria dos países apresenta baixa participação percentual de renováveis na matriz energética total, enquanto países com condições geográficas favoráveis (como Brasil, Colômbia e países nórdicos) destacam-se acima da média global.
3. **Concentração fóssil vs. liderança renovável:** Entre os países com menor participação média de energias renováveis e maior dependência de fontes fósseis, há forte predominância de economias exportadoras de petróleo do Oriente Médio; no extremo oposto, países nórdicos lideram o uso relativo de renováveis.
4. **PIB elevado não implica proporcionalidade direta no consumo energético:** A análise cruzada entre `gdp`, `energy_per_capita` e `energy_per_gdp` demonstra que economias desenvolvidas (como o Reino Unido) reduziram sua intensidade energética ao longo das décadas, gerando mais riqueza por unidade de energia consumida em comparação a economias em fase de industrialização intensiva.

> **Limitações metodológicas:** As associações observadas na EDA refletem correlações estatísticas e diferenças estruturais/geográficas entre países, não implicando relação direta de causalidade entre transição energética e crescimento do PIB.

---

## 🚀 Como Executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/LigaDS-UNICAMP/](https://github.com/LigaDS-UNICAMP/)<Nome-Do-Projeto>.git
   cd <Nome-Do-Projeto>
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # Linux/macOS:
   source venv/bin/activate
   # Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o notebook da análise exploratória:**
   ```bash
   jupyter notebook notebook/01_exploracao_dados.ipynb
   ```

---

## 👥 Equipe

- **Maria Eduarda de Souza Gomes** — Responsável pelo projeto / Análise Econômica <!-- TODO: adicionar link do GitHub e LinkedIn -->
- **João** — Análise Ambiental <!-- TODO: adicionar sobrenome completo e link do GitHub -->
- **Raissa** — Análise Ambiental <!-- TODO: adicionar sobrenome completo e link do GitHub -->
- **Victor** — Análise Econômica <!-- TODO: adicionar sobrenome completo e link do GitHub -->
