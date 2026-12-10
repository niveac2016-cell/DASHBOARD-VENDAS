# 🎮 Dashboard de Vendas — Xbox Game Pass Subscriptions

Dashboard interativo desenvolvido em **Microsoft Excel** para monitoramento de receita, análise de assinaturas, desempenho de planos e venda cruzada (*cross-sell*) de passes sazonais (**EA Play** e **Minecraft Season Pass**) ao longo de 2024.

---

## 🎯 Objetivo do Projeto

Consolidar os dados transacionais de assinantes do **Xbox Game Pass** e responder a perguntas estratégicas de negócio sobre:
- Faturamento total e ticket médio por perfil de assinatura (`Core`, `Standard` e `Ultimate`).
- Impacto da modalidade de cobrança (`Monthly`, `Quarterly` e `Annual`) e da **renovação automática** na receita recorrente.
- Receita incremental gerada por complementos (*add-ons*) como **EA Play Season Pass** e **Minecraft Season Pass**, além do impacto de cupons de desconto.

---

## 📊 Principais Indicadores e Insights (Base 2024)

A base analisada contempla **295 assinantes** entre **01/01/2024 e 16/12/2024**, totalizando **US$ 7.633,00** em receita líquida (**ticket médio de US$ 25,87**):

| Dimensão | Destaque | Receita Total (US$) | Participação |
| :--- | :--- | :---: | :---: |
| **Plano de Assinatura** | **Ultimate** (98 assinantes) | US$ 5.388,00 | **70,6%** |
| | **Standard** (96 assinantes) | US$ 1.801,00 | 23,6% |
| | **Core** (101 assinantes) | US$ 444,00 | 5,8% |
| **Periodicidade** | **Monthly** (139 assinantes) | US$ 3.571,00 | **46,8%** |
| | **Quarterly** (85 assinantes) | US$ 2.308,00 | 30,2% |
| | **Annual** (71 assinantes) | US$ 1.754,00 | 23,0% |
| **Add-ons (Cross-sell)** | **Minecraft Season Pass** (194 vendas) | US$ 3.880,00 | 65,8% de adesão |
| | **EA Play Season Pass** (98 vendas) | US$ 2.940,00 | 33,2% de adesão |

### 💡 Destaques Estratégicos Respondidos na Aba `calculo`
1. **Planos Anuais e Renovação Automática:** Os planos anuais geraram **US$ 1.754,00**, dos quais **US$ 1.537,00 (87,6%)** vêm de clientes com **renovação automática ativa (`Yes`)**, evidenciando forte previsibilidade de caixa nesse segmento.
2. **Motor de Receita no Plano Ultimate:** Embora o número de assinantes seja equilibrado entre os três planos (~96 a 101 clientes cada), o plano **Ultimate** responde por mais de **70% do faturamento**, impulsionado pelo ticket médio de **US$ 54,98** (contra US$ 4,40 no plano `Core`).
3. **Alavanca de Add-ons:** O **Minecraft Season Pass** apresenta alta penetração (presente nos planos `Standard` e `Ultimate`), enquanto o **EA Play Season Pass** é exclusivo dos assinantes `Ultimate` na base analisada.

---

## 🗂️ Estrutura do Arquivo (`DASHBOARD VENDAS.xlsx`)

* **`Dashboard`**: Painel visual executivo com cartões de KPIs, gráficos dinâmicos, segmentação de dados (*Slicers*) e identidade visual inspirada no ecossistema Xbox.
* **`calculo`**: Tabelas Dinâmicas (*Pivot Tables*) e funções `INFODADOSTABELADINÂMICA` (`GETPIVOTDATA`) estruturadas para responder às perguntas de negócio.
* **`bases`**: Base de dados tratada contendo 295 registros e 13 atributos (`Subscriber ID`, `Name`, `Plan`, `Start Date`, `Auto Renewal`, `Subscription Price`, `Subscription Type`, `EA Play Season Pass`, `Minecraft Season Pass`, `Coupon Value` e `Total Value`).
* **`assets`**: Guia de estilo interno com paleta de cores em hexadecimal (`#9BC848`, `#22C55E`, `#2AE6B1`, `#5BF6A8`), logotipos e ícones utilizados no painel.

---

## 🛠️ Ferramentas e Recursos Utilizados

* **Microsoft Excel**: Tabelas Dinâmicas, Segmentação de Dados (*Slicers*), `GETPIVOTDATA`, Gráficos Dinâmicos e Design de Interface (UI/UX para Dashboards).
* **Análise de Negócio & Data Storytelling**: Estruturação orientada a perguntas de negócio e métricas de receita recorrente.

---

## 🚀 Como Visualizar

1. Faça o download do arquivo [`DASHBOARD VENDAS.xlsx`](./DASHBOARD%20VENDAS.xlsx) neste repositório.
2. Abra o arquivo no **Microsoft Excel** (versão desktop recomendada para interação completa com os filtros e segmentações de dados).
3. Navegue até a aba **`Dashboard`** e utilize os filtros interativos para explorar os resultados por plano, periodicidade e renovação automática.

---

## 👩‍💻 Autora

**Nivea Santos Polaro**  
*Estatística | Analista de Dados*  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nivea-polaro-4631bb403) [![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/niveac2016-cell)
