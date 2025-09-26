# ✈️ Análise de Satisfação de Voos

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![Power Query](https://img.shields.io/badge/Power%20Query-107C41?style=for-the-badge&logo=microsoft-excel&logoColor=white) ![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

## 🎯 Sobre o Projeto

Este projeto consiste na criação de um dashboard interativo no Power BI para análise da satisfação dos passageiros.

O dashboard foi desenvolvido para fornecer insights estratégicos sobre a experiência dos passageiros, permitindo à direção tomar decisões data-driven para melhorar a qualidade dos serviços oferecidos.

## 🖼️ Visualizações do Dashboard

### Página Inicial - Menu Principal

![Menu](/reports/exports/images/slide1.png)

### Dashboard de Análise - Relatório Principal

![Relatório Principal](/reports/exports/images/slide2.png)

## 🌐 Dashboard Online

[![Acessar Dashboard Power BI](https://img.shields.io/badge/🔗%20Acessar%20Dashboard%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiMGI3NThkNmEtYzY5Zi00OTA1LThmYTEtMGViNzI0ZWRmZTRmIiwidCI6IjdlYmVmODBjLTEwMjctNDEyOS1iNDg0LWNjZjJiZDNmZDU4ZiJ9&pageName=ReportSection0a805ef1987e330ae200)

## 📈 Principais KPIs Monitorados

**Métricas Gerais:**

- **Total de Passageiros:** 129.880 passageiros analisados
- **Satisfação Média Geral:** 3,29 (escala de 1 a 5)
- **Taxa de Atraso:** 14,25% dos voos

**Satisfação por Categoria de Serviço:**

- Manuseio de Bagagem: 3,63 ⭐
- Conforto do Assento: 3,43 ⭐
- Serviço de Bordo: 3,38 ⭐
- Limpeza: 3,29 ⭐
- Comida e Bebida: 3,20 ⭐
- Entretenimento: 2,84 ⚠️ **(Categoria com maior insatisfação)**

**Análises Segmentadas:**

- Satisfação por Tipo de Voo (Doméstico vs. Longa Duração)
- Satisfação por Tipo de Viagem (Pessoal vs. Trabalho)
- Satisfação por Status do Voo (Normal vs. Atrasado)
- Distribuição por Gênero e Faixas Etárias
- Análise por Classe de Voo (Business, Econômica, Executiva)

## 💡 Insights e Benefícios

**Principais Descobertas:**

- **Entretenimento** é a categoria com menor satisfação (2,84), requerendo atenção imediata
- Viagens a **trabalho** apresentam maior satisfação (3,40) comparado a viagens pessoais (3,05)
- Voos de **longa duração** têm satisfação superior (3,43) aos domésticos (3,17)
- **Voos atrasados** impactam significativamente a satisfação (3,21 vs 3,31)
- Distribuição equilibrada entre gêneros: 50,74% masculino e 49,26% feminino

**Benefícios do Dashboard:**

- Identificação rápida de pontos críticos de melhoria
- Monitoramento contínuo da experiência do cliente
- Análise segmentada para estratégias direcionadas
- Correlação entre atrasos e satisfação do cliente
- Base sólida para tomada de decisões estratégicas

## 📁 Estrutura do Projeto

```text
📁 analise_de_satisfacao_de_voos_powerbi/
├── 📁 data/                              
│   └── raw/                                               # Dados brutos                         
│      └── bd_satisfacao.xlsx                             
│ 
├── 📁 reports/                                           # Relatórios e análises
│   ├── powerbi/                                           # Link Power BI
│   │   └── link_analise_de_satisfacao_v1.txt         
│   └── exports/                                           # Arquivos exportados
│       └── images/                                        # Capturas de Tela
│           └── slide1.png                      
│
└── 📄 README.md                                           # Documentação do projeto
```

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop**: Desenvolvimento do dashboard e modelagem de dados
- **Power Query**: ETL (Extract, Transform, Load) e transformação de dados
- **DAX (Data Analysis Expressions)**: Criação de medidas calculadas e KPIs
- **Excel**: Fonte de dados estruturada (bd_satisfacao.xlsx)
- **Power BI Service**: Publicação e compartilhamento online do dashboard

## 📊 Metodologia de Análise

### **Escala de Satisfação**

O projeto utiliza uma escala de 0 a 5 para avaliar a satisfação dos passageiros:

0: Não avaliado/Sem resposta
1: Muito Insatisfeito
2: Insatisfeito
3: Neutro
4: Satisfeito
5: Muito Satisfeito

### **Categorias Avaliadas**

1. **Serviço de Bordo**: Atendimento da tripulação
2. **Conforto do Assento**: Ergonomia e espaço
3. **Limpeza**: Higienização da aeronave
4. **Comida e Bebida**: : Qualidade do serviço de alimentação
5. **Entretenimento**: Sistema de entretenimento a bordo
6. **Manuseio de Bagagem**: Eficiência no transporte de bagagens

## 📋 Recomendações Estratégicas

Com base na análise dos dados, foram identificadas as seguintes oportunidades de melhoria:

### **Prioridade Alta** 🔴

- **Entretenimento a Bordo**: Categoria com menor satisfação (2,84)
  - Atualizar sistema de entretenimento
  - Expandir catálogo de conteúdo
  - Melhorar conectividade Wi-Fi

### **Prioridade Média** 🟡

- **Gestão de Atrasos**: 14,25% dos voos apresentam atraso
  - Implementar sistema de previsão de atrasos
  - Melhorar comunicação com passageiros
  - Otimizar processos operacionais

### **Prioridade Baixa** 🟢

- **Comida e Bebida**: Satisfação de 3,20
  - Revisar cardápio e fornecedores
  - Personalizar opções por tipo de voo
