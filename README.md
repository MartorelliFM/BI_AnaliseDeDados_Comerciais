# BI\_AnaliseDeDados\_Comerciais

Neste projeto vamos trabalhar em um dos muitos processos de uma área comercial e analisar a performance de vendas de uma empresa.

# 📊 Dashboard Analítico de Dados Comerciais — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)

Dashboard executivo interativo desenvolvido no **Microsoft Power BI** a partir da base `Dados_Comerciais.xlsx`, focado na análise de desempenho comercial, faturamento por segmento, fabricante e categoria, e geração automatizada de insights executivos.

---

## 💡 Principais Insights de Negócio
- **Dominância do Segmento Doméstico:** O segmento **Doméstico** concentra **71,47%** do faturamento total (**256,8 Mil**), seguido por **Corporativo** com **25,03%** (**89,95 Mil**) e **Industrial** com **3,49%** (**12,56 Mil**).
- **Liderança por Fabricante:** Entre os **12 fabricantes** analisados, a **Brastemp** lidera com **92.786,30** (**25,82%** do faturamento total — **1.286,94%** acima da **Electrolux**, que registrou **6.690,02**), seguida por **Samsung** (**83 Mil**), **Consul** (**59 Mil**) e **Motorola** (**35 Mil**).
- **Concentração por Categoria:** **Eletrodomésticos** responde pela maior fatia de receita com **193,32 Mil**, seguidos por **Celulares** (**98,60 Mil**), **Eletrônicos** (**48,33 Mil**) e **Eletroportáteis** (**19,06 Mil**).

---

## 🖥️ Estrutura de Páginas do Dashboard

### 1. Índice
Página inicial de capa e navegação entre as visões analíticas do relatório *(em construção)*.

---

### 2. Narrativa Inteligente (`Analise de dados Comerciais - Totais de Venda por Segmento, Fabricante e Categoria`)
Visão executiva dedicada à análise de faturamento e geração dinâmica de insights automatizados em linguagem natural:
- **Total Valor de Venda por Segmento (Gráfico de Pizza):** Distribuição proporcional da receita entre **Doméstico (256,8 Mil / 71,47%)**, **Corporativo (89,95 Mil / 25,03%)** e **Industrial (12,56 Mil / 3,49%)**.
- **Total Valor de Venda por Fabricante (Gráfico de Colunas):** Ranking dos 12 fabricantes, destacando o top 4 (**Brastemp**: 93 Mil, **Samsung**: 83 Mil, **Consul**: 59 Mil e **Motorola**: 35 Mil) até **Electrolux** (7 Mil).
- **Total Valor de Venda por Categoria (Gráfico de Funil):** Hierarquia de faturamento entre **Eletrodomésticos (193,32 Mil)**, **Celulares (98,60 Mil)**, **Eletrônicos (48,33 Mil)** e **Eletroportáteis (19,06 Mil)**.
- **Narrativa Inteligente (*Smart Narrative*):** Resumo automático que destaca a liderança da **Brastemp** (**92.786,30** / **25,82%** do total) e a amplitude de faturamento entre os **12 fabricantes** (**6.690,02** a **92.786,30**).

---

## 🛠️ Tratamento de Dados (ETL)

### Power Query (ETL)
- **Importação da Base (`Dados_Comerciais.xlsx`):** Conexão e leitura inicial da planilha comercial.
- **Auditoria de Qualidade dos Dados:**
  - Reconhecimento e promoção de cabeçalhos/títulos das colunas.
  - Verificação de duplicidade de registros.
  - Inspeção de células vazias e valores nulos.
  - Verificação e tratamento de células com erro.
  - Validação e padronização da tipagem das colunas conforme a natureza dos dados.

---

## 📁 Estrutura do Repositório

- `Dash_Comercial.pbix` — Arquivo principal do projeto no Power BI Desktop.
- `Dados_Comerciais.xlsx` / `Dados_Comerciais.zip` — Base de dados utilizada na modelagem.
- `MP2.pdf` / `O Que Representa a Area Comercial Para Uma Empresa.pdf` / `Quais Sao os Principais KPIs da Area Comercial.pdf` — Materiais de apoio e levantamento de KPIs comerciais.
- `README.md` — Documentação técnica e analítica do projeto.