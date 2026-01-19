# 🏋️‍♀️ Model Fitness — Análise e Predição de Rotatividade (Churn)
Sobre o Projeto

Este projeto analisa a rotatividade de clientes da rede de academias Model Fitness usando dados históricos de perfil, frequência e consumo. A ideia é parar de apagar incêndio e começar a prever quem vai sair, entender por quê e o que fazer a respeito.

## 🎯 Objetivo Principal

Prever a probabilidade de churn no próximo mês.

Identificar perfis típicos de clientes (leais vs. propensos a sair).

Descobrir os fatores que mais impactam a rotatividade.

Propor ações práticas de retenção.

## 📌 Dados Utilizados

Arquivo: gym_churn_us.csv

Principais grupos de variáveis:

Perfil do cliente: gênero, idade, proximidade da academia, parceiro, telefone.

Relacionamento: tempo de vida (lifetime), tipo e duração do contrato.

Comportamento: frequência histórica e no mês atual, participação em aulas em grupo.

Receita adicional: gastos extras (produtos e serviços).

Alvo: Churn (saída no mês seguinte).

## 🔍 O Que Foi Feito
**1. Análise Exploratória (EDA)**

Verificação de valores ausentes.

Estatísticas descritivas (média, desvio padrão).

Comparação entre clientes que ficaram vs. churn.

Histogramas e distribuições por grupo.

Matriz de correlação para identificar variáveis relevantes.

**2. Modelagem Preditiva de Churn**

Divisão treino/validação (train_test_split, com random_state).

Modelos testados:

Regressão Logística

Random Forest

Métricas avaliadas:

Acurácia

Precisão

Recall (sensibilidade)

Comparação dos modelos para escolher o mais eficiente.

**3. Segmentação de Clientes (Clustering)**

Padronização das variáveis.

Análise hierárquica (dendrograma) para entender a estrutura dos dados.

Agrupamento com K-means (k=5).

Análise dos clusters:

médias das características;

distribuições por grupo;

taxa de churn por cluster.

Resultado: identificação clara de grupos leais, em risco e altamente propensos à saída.

## 🧩 Conclusões e Recomendações

A estratégia aqui é simples: parar de tratar todo mundo igual e agir por cluster.

**🎯 Cluster 3 — Alto risco (prioridade máxima)**

Foco total em recuperação rápida:

Onboarding agressivo nos primeiros 7 dias.

Aula experimental + acompanhamento de personal trainer.

Contato humano (WhatsApp real, sem automação fria).

Incentivo de curto prazo (ex.: 2 semanas grátis).

Sem reação em 30 dias → parar de investir.

**⚠️ Cluster 4 — Risco moderado**

Objetivo: criar hábito e engajamento contínuo:

Campanhas de frequência (ex.: "3x por semana").

Desafios gamificados com metas realistas.

Comunicação focada em progresso, não em desconto.

Cross-sell leve (aulas coletivas, eventos).

**🙂 Clusters 1 e 2 — Estáveis, mas atentos**

Manter engajamento sem sobrecarregar:

Campanhas de frequência.

Gamificação simples.

Comunicação baseada em evolução pessoal.

Cross-sell moderado.

**💎 Cluster 0 — Alta lealdade (ouro da casa)**

Esse grupo sustenta o negócio:

Programas de fidelidade.

Benefícios exclusivos.

Estratégias de comunidade e pertencimento.

Indicação premiada.

👉 Regra de ouro: nunca tratar o cluster 0 como os demais.

## 🚀 Entregáveis

Notebook com EDA, modelos e clusters.

Comparação objetiva de modelos de churn.

Segmentação acionável de clientes.

Recomendações claras para reduzir rotatividade.

Projeto direto, aplicado e com foco em decisão — perfeito para portfólio de dados e machine learning aplicado.
