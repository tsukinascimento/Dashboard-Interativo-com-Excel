# 🎮 Dashboard de Vendas - Xbox Game Pass

![Badge Concluído](http://img.shields.io/static/v1?label=STATUS&message=CONCLUÍDO&color=GREEN&style=for-the-badge)

## 📋 Descrição do Desafio
Este projeto foi desenvolvido como parte de um desafio técnico de Data Analytics. O objetivo principal foi transformar uma base de dados bruta de vendas de assinaturas (Xbox Game Pass) em um painel gerencial (Dashboard) estratégico para tomada de decisão.

O foco da análise foi identificar padrões de receita, preferência por planos e adesão a serviços adicionais.

## 🗂️ Estrutura do Projeto
O projeto está organizado nas seguintes etapas de **ETL (Extract, Transform, Load)** aplicada ao Excel:

1.  **Base de Dados (Raw Data):** Importação e limpeza de dados de assinantes, contendo ID, datas, tipos de plano e valores.
2.  **Cálculos (Processing):** Utilização de Tabelas Dinâmicas para agregar dados e responder a perguntas de negócio.
3.  **Dashboard (Visualization):** Construção da interface visual com identidade da marca e filtros interativos.

## 📊 Perguntas de Negócio Respondidas
O dashboard permite visualizar rapidamente:
* **Receita Total:** Qual o montante acumulado das assinaturas?
* **Performance por Plano:** Qual a representatividade dos planos *Core*, *Standard* e *Ultimate* no faturamento?
* **Retenção:** Qual a porcentagem de usuários com renovação automática ativada?
* **Cross-selling:** Qual o volume de vendas de adicionais como *EA Play* e *Minecraft Season Pass*?

## 🛠️ Tecnologias Utilizadas
* **Microsoft Excel:**
    * Tabelas Dinâmicas (Pivot Tables)
    * Segmentação de Dados (Slicers)
    * Fórmulas condicionais
    * Design de Dashboard
* **Git/GitHub:** Versionamento e documentação.

## 🎨 Identidade Visual
A paleta de cores foi baseada no *Style Guide* da marca Xbox para garantir imersão e profissionalismo:
* 🟢 **Primary Green:** `#9BC848` / `#22C55E`
* ⚪ **Neutral:** `#E8E6E9` (Fundo/Zonas Negativas)

## 🚀 Como Executar
1.  Baixe o arquivo `dashboard_xbox_finalizado.xlsx` neste repositório.
2.  Abra o arquivo no Microsoft Excel (versão 2013 ou superior).
3.  Navegue pela aba **Dashboard**.
4.  Utilize os filtros laterais para segmentar a análise por tipo de plano ou período.

---
*Desenvolvido por Tsuki Nascimento*