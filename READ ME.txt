<!-- NAVEGAÇÃO SUPERIOR -->
<div align="center">
  <a href="#-sobre-o-projeto"><b>[ 📌 Sobre ]</b></a> •
  <a href="#-links-do-projeto--portfólio"><b>[ 🔗 Links & Portfólio ]</b></a> •
  <a href="#-arquitetura-do-repositório"><b>[ 📁 Estrutura ]</b></a> •
  <a href="#-sumário-das-etapas"><b>[ 📚 Sumário ]</b></a> •
  <a href="#-síntese-executiva-dos-achados-eda"><b>[ 📊 Resultados ]</b></a> •
  <a href="#-roadmap-dos-próximos-passos"><b>[ 🚀 Machine Learning ]</b></a>
</div>

---

# 📦 Supply Chain & Logistics Analytics: Diagnóstico Operacional & Prescrição Preditiva
**Autor:** Fausto Lemos — Data Analyst & Analytics Engineer  
**Metodologia:** CRISP-DM | **Storytelling Executivo:** Pirâmide de Minto  
**Stack Técnica:** Python 3.10+ (Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn) | Excel | PowerPoint  

---

<a id="-links-do-projeto--portfólio"></a>
## 🔗 Links do Projeto & Portfólio

Para navegar pelos entregáveis e visualizar o portfólio completo de projetos de ciência de dados, utilize os acessos abaixo:

| Artefato / Canal | Descrição | Link de Acesso |
| :--- | :--- | :--- |
| **🌐 Portfólio Completo de Projetos** | Hub central com todos os cases de dados e soluções | [Acessar Portfólio do Fausto](https://canva.link/uyu0ddzivyfea8i) |
| **📓 Notebook 01 — EDA & Data Quality** | Análise exploratória, higienização de dados e diagnóstico | [Abrir Notebook 01](./Tratamento%20e%20analise%20de%20dados%20-%20Transportadora.ipynb) |
| **🤖 Notebook 02 — Machine Learning** | Modelagem preditiva e engenharia de *features* *(Em Breve)* | `notebooks/02_machine_learning.ipynb` |
| **📊 Dashboard em Excel** | Relatório de tabelas dinâmicas e indicadores visuais | `docs/dashboard_excel.xlsx` |
| **🖥️ Apresentação Executiva (Deck)** | Lâminas executivas em *Dark Mode* para a diretoria | [Link da Apresentação executiva](#) *(URL em breve)* |

---

<a id="-sobre-o-projeto"></a>
## 📌 Sobre o Projeto

Um dos maiores desafios na gestão de **Supply Chain e Logística** é garantir a previsibilidade e o cumprimento dos prazos de entrega (*SLA*). Prever gargalos e atrasos é fundamental para garantir a satisfação do cliente (CX), otimizar os níveis de estoque nos Centros de Distribuição (CD) e proteger a margem financeira contra custos ocultos de SAC e retenção.

Neste projeto de ponta a ponta, assumimos o papel de **Analistas de Dados Especialistas** para responder à principal dor do negócio:
1. **Identificar os fatores críticos** que causam atrasos na operação logística.
2. **Quantificar o vazamento de margem financeira** decorrente de vendas deficitárias e quebras de prazo.
3. **Estruturar um modelo preditivo (Machine Learning)** capaz de sinalizar antecipadamente pedidos de alto risco para acionamento de medidas prescritivas operacionais.

---

<a id="-arquitetura-do-repositório"></a>
## 📁 Arquitetura do Repositório

```text
├── README.md                                   <- Documentação principal do repositório (esta página)
├── Tratamento e analise de dados - Transportadora.ipynb <- Notebook 01: Análise Exploratória & Data Quality
├── .gitignore                                  <- Filtro de arquivos temporários e checkpoints do Git
├── data/
│   ├── raw/                                    <- Dados brutos (logistica.xlsx)
│   └── processed/                              <- Dados sanitizados (logistica_df_clean.csv)
├── notebooks/
│   ├── 01_eda_e_tratamento.ipynb              <- Cópia padronizada da EDA
│   └── 02_machine_learning.ipynb              <- Notebook 02: Modelagem Preditiva & ROI
└── docs/
    ├── dashboard_excel.xlsx                    <- Planilha interativa com relatórios visuais
    └── apresentacao_executiva.pptx             <- Deck de slides executivos (Pirâmide de Minto)