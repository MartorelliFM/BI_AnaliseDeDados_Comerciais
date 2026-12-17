# BI_AnaliseDeDados_Comerciais

Neste projeto vamos trabalhar em um dos muitos processos de uma área comercial e analisar a performance de vendas de uma empresa.

# 📊 Dashboard Analítico de Dados Comerciais — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Dashboard executivo interativo desenvolvido no **Microsoft Power BI** a partir da base `Dados_Comerciais.xlsx`, focado na análise de desempenho comercial, faturamento por segmento, fabricante e categoria, diagnóstico de influenciadores com IA, ranking por ponto de venda e distribuição geográfica da equipe comercial.

---

## 💡 Principais Insights de Negócio
- **Dominância do Segmento Doméstico no Volume Total:** O segmento **Doméstico** concentra **71,47%** do faturamento acumulado (**256,8 Mil**), seguido por **Corporativo** com **25,03%** (**89,95 Mil**) e **Industrial** com **3,49%** (**12,56 Mil**).
- **Fatores que Elevam o Ticket Médio (`ValorVenda`):** O modelo de *Principais Influenciadores* aponta que o fator de maior impacto para aumentar a média de `ValorVenda` ocorre quando o **Segmento é Corporativo** (elevando a média em **+1,55 Mil** e superando **2.200** frente à média de **647,49** dos demais segmentos), seguido pela categoria **Celulares** (incremento médio de **+1,46 Mil**).
- **Liderança por Fabricante:** Entre os **12 fabricantes** analisados, a **Brastemp** lidera com **92.786,30** (**25,82%** do faturamento total — **1.286,94%** acima da **Electrolux**, que registrou **6.690,02**), seguida por **Samsung** (**83 Mil**), **Consul** (**59 Mil**) e **Motorola** (**35 Mil**).
- **Dinâmica de Liderança por Ponto de Venda e Categoria:** A loja **SP8822** lidera nas categorias de maior faturamento (**Eletrodomésticos** com **41 Mil** e **Celulares** com **37 Mil**), mas perde a liderança em **Eletrônicos** (**7 Mil**), categoria dominada pela loja **SP8823** (**17 Mil**).
- **Concentração Regional da Equipe Comercial:** O mapa de desempenho por estado evidencia a concentração das vendas nas praças de **São Paulo** e **Rio de Janeiro**, permitindo comparar a participação proporcional de cada vendedor (**André Pereira**, **Artur Moreira** e **Josias Silva**) por localização.

---

## 🎨 Identidade Visual (Regra 60-30-10)

Para garantir conforto visual em ambientes corporativos e destacar apenas o que importa, a paleta de cores foi definida seguindo a proporção **60-30-10**:

| Proporção | Papel | Cor / Descrição | Hex |
| :--- | :--- | :--- | :--- |
| **60%** | Cor Dominante (Base) | Grafite Escuro (Fundo dos cartões e áreas de respiro) | `#1E1E1E` |
| **30%** | Cor Secundária | Azul Corporativo Profundo (Fundo estrutural e divisão de seções) | `#151C2C` |
| **10%** | Cor de Destaque (Acento) | Ciano Gelo (Badges, indicadores ativos e chamadas visuais) | `#38BDF8` |

---

## 🖥️ Estrutura de Páginas do Dashboard

### 1. Índice (`Dashboard Comercial - Performance de Vendas`)
![Índice e Navegação](Print%20das%20Telas/Pagina01%20-%20Indice.png)

Página inicial de capa e menu interativo com botões de navegação direta (*Page Navigator*) para todas as visões analíticas do relatório:
- **Narrativa Inteligente**
- **Principais Influenciadores de Venda**
- **Faixas de Vendas por Categoria e Pontos de Venda**
- **Performance dos Vendedores Por Região**

---

### 2. Narrativa Inteligente (`Analise de dados Comerciais - Totais de Venda por Segmento, Fabricante e Categoria`)
![Narrativa Inteligente](Print%20das%20Telas/Pagina02%20-%20Narrativa%20Inteligente.png)

Visão executiva dedicada à análise de faturamento e geração dinâmica de insights automatizados em linguagem natural:
- **Total Valor de Venda por Segmento (Gráfico de Pizza):** Distribuição proporcional da receita entre **Doméstico (256,8 Mil / 71,47%)**, **Corporativo (89,95 Mil / 25,03%)** e **Industrial (12,56 Mil / 3,49%)**.
- **Total Valor de Venda por Fabricante (Gráfico de Colunas):** Ranking dos 12 fabricantes, destacando o top 4 (**Brastemp**: 93 Mil, **Samsung**: 83 Mil, **Consul**: 59 Mil e **Motorola**: 35 Mil) até **Electrolux** (7 Mil).
- **Total Valor de Venda por Categoria (Gráfico de Funil):** Hierarquia de faturamento entre **Eletrodomésticos (193,32 Mil)**, **Celulares (98,60 Mil)**, **Eletrônicos (48,33 Mil)** e **Eletroportáteis (19,06 Mil)**.
- **Narrativa Inteligente (*Smart Narrative*):** Resumo automático que destaca a liderança da **Brastemp** (**92.786,30** / **25,82%** do total) e a amplitude de faturamento entre os **12 fabricantes** (**6.690,02** a **92.786,30**).

---

### 3. Principais Influenciadores de Venda (`Analise de dados Comerciais - Principais Influenciadores`)
![Principais Influenciadores de Venda](Print%20das%20Telas/Pagina03%20-%20Principais%20Influencias.png)

Visão analítica baseada em aprendizado de máquina nativo do Power BI para identificar quais atributos impulsionam o crescimento do valor médio de venda:
- **Principais Influenciadores (*Key Influencers*):** Analisa os fatores que levam o `ValorVenda` a **Aumentar**, destacando o **Segmento Corporativo** (impacto de **+1,55 Mil** na média, contra **647,49** de referência dos demais segmentos) e a categoria **Celulares** (impacto de **+1,46 Mil**).
- **Comparativo de Médias por Segmento (Gráfico de Barras Integrado):** Contrasta visualmente a média de `ValorVenda` entre **Corporativo**, **Industrial** e **Doméstico** frente à linha de média global excluindo o fator selecionado.

---

### 4. Faixas de Vendas por Categoria e Pontos de Venda (`Analise de dados Comerciais - Vendas por Categoria e Pontos de Venda`)
![Faixas de Vendas por Categoria e Pontos de Venda](Print%20das%20Telas/Pagina04%20-%20Faixas%20de%20Vendas.png)

Visão comparativa de ranking e fluxo de participação comercial entre as lojas por linha de produto:
- **Total de Vendas por Categoria e Pontos de Venda (Gráfico de Faixas / *Ribbon Chart*):** Ordena os pontos de venda do maior para o menor faturamento dentro de cada categoria (*Eletrodomésticos*, *Celulares*, *Eletrônicos* e *Eletroportáteis*), conectando visualmente a alternância de posições entre as lojas.
- **Guia de Leitura (Nota Executiva):** Quadro explicativo integrado ao painel ilustrando a interpretação do fluxo de ranking e a alternância da loja **SP8822** (**41 Mil** em Eletrodomésticos, **37 Mil** em Celulares, **7 Mil** em Eletrônicos e **3,4 Mil** em Eletroportáteis).

---

### 5. Performance dos Vendedores Por Região (`Total Valor Venda por Estado e Vendedor`)
![Performance dos Vendedores por Região](Print%20das%20Telas/Pagina05%20-%20Total%20Vendas%20Estado%20Vendedor.png)

Visão geográfica dedicada ao acompanhamento regional da força de vendas:
- **Total Valor Venda por Estado e Vendedor (Mapa de Bolhas/Pizza):** Exibe o volume faturado por estado com subdivisão proporcional por vendedor (**André Pereira**, **Artur Moreira** e **Josias Silva**), destacando a atuação comercial em **São Paulo** e **Rio de Janeiro**.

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

```text
├── Arquivos de Apoio/       # Materiais de apoio e levantamento de KPIs (MP2.pdf, etc.)
├── Layout/                  # Imagens de fundo (backgrounds) utilizadas nas telas do Power BI
├── Print das Telas/         # Capturas de tela das 5 páginas do dashboard finalizado
│   ├── Pagina01 - Indice.jpg
│   ├── Pagina02 - Narrativa Inteligente.jpg
│   ├── Pagina03 - Principais Influencias.jpg
│   ├── Pagina04 - Faixas de Vendas.jpg
│   └── Pagina05 - Total Vendas Estado Vendedor.jpg
├── .gitattributes
├── Dados_Comerciais.xlsx    # Base de dados tratada utilizada na modelagem
├── Dados_Comerciais.zip     # Arquivo compactado da base original
├── Dash_Comercial.pbix      # Arquivo principal do projeto no Power BI Desktop
├── LICENSE                  # Licença do projeto
└── README.md                # Documentação técnica e analítica do projeto
```