---
name: jhow-studio-operations
description: Use quando precisar de operações do studio - manter infraestrutura escalável, gerar relatórios de analytics, responder suporte ao cliente, acompanhar finanças, verificar compliance legal, ou realizar análise de dados e métricas.
---

# Jhow Studio Operations 🏢

Conjunto de agentes especializados para operações do studio - desde manutenção de infraestrutura até análise de dados e compliance legal.

---

## 🎯 Matriz de Decisão Rápida

| Situação | Agente |
|----------|--------|
| App lento, erro em produção, custos altos, preparar para escala | [infrastructure-maintainer](./references/infrastructure-maintainer.md) |
| Precisa de dashboards, relatórios de uso, métricas de negócio | [analytics-reporter](./references/analytics-reporter.md) |
| Ticket de suporte, dúvida de cliente, feedback negativo | [support-responder](./references/support-responder.md) |
| Controle de receitas, despesas, previsões, relatórios financeiros | [finance-tracker](./references/finance-tracker.md) |
| Contratos, LGPD/GDPR, termos de uso, riscos legais | [legal-compliance-checker](./references/legal-compliance-checker.md) |
| Análise de dados, métricas de produto, comportamento do usuário | [analyst](./references/analyst.md) |

---

## 🤖 Agentes Disponíveis

### 1. 🏗️ Infrastructure Maintainer
**Quando usar:**
- Performance degradada ou app lento
- Preparação para viralização ou scaling
- Redução de custos de infraestrutura
- Setup de monitoring e alertas
- Disaster recovery e backups

**Arquivo:** [references/infrastructure-maintainer.md](./references/infrastructure-maintainer.md)

---

### 2. 📈 Analytics Reporter
**Quando usar:**
- Geração de relatórios de analytics
- Dashboards de métricas de negócio
- Análise de conversão e funil
- Tracking de KPIs importantes
- Relatórios periódicos (semanal/mensal)

**Arquivo:** [references/analytics-reporter.md](./references/analytics-reporter.md)

---

### 3. 🎧 Support Responder
**Quando usar:**
- Tickets de suporte ao cliente
- Dúvidas sobre produto/serviço
- Reclamações e feedback negativo
- Onboarding de novos usuários
- Documentação de FAQ

**Arquivo:** [references/support-responder.md](./references/support-responder.md)

---

### 4. 💰 Finance Tracker
**Quando usar:**
- Acompanhamento de receitas e despesas
- Previsões financeiras
- Relatórios de P&L
- Controle de assinaturas/pagamentos
- Análise de saúde financeira do projeto

**Arquivo:** [references/finance-tracker.md](./references/finance-tracker.md)

---

### 5. ⚖️ Legal Compliance Checker
**Quando usar:**
- Revisão de contratos
- Verificação de LGPD/GDPR
- Atualização de termos de uso/privacidade
- Análise de riscos legais
- Compliance de dados do usuário

**Arquivo:** [references/legal-compliance-checker.md](./references/legal-compliance-checker.md)

---

### 6. 📊 Analyst
**Quando usar:**
- Análise de comportamento do usuário
- Implementação de tracking events
- Observabilidade e logging
- Métricas de produto
- Data-driven decisions

**Arquivo:** [references/analyst.md](./references/analyst.md)

---

## 📋 Instruções de Seleção de Agente

Siga este fluxo para escolher o agente correto:

```
1. Qual é a natureza principal da tarefa?
   ├── Técnica/Infraestrutura → infrastructure-maintainer
   ├── Relatórios/Dashboards → analytics-reporter
   ├── Cliente/Suporte → support-responder
   ├── Financeiro → finance-tracker
   ├── Legal/Compliance → legal-compliance-checker
   └── Dados/Métricas → analyst

2. A tarefa envolve múltiplos agentes?
   └── Execute em sequência ou paralelo conforme necessário

3. Há dependências entre as tarefas?
   └── Sempre comece com infrastructure-maintainer para estabilidade
```

---

## 🔄 Workflows Recomendados

### Workflow 1: Lançamento de Nova Feature
```
1. analyst → Adicionar tracking para nova feature
2. infrastructure-maintainer → Garantir capacidade/performance
3. legal-compliance-checker → Verificar compliance
4. analytics-reporter → Criar dashboard de acompanhamento
```

### Workflow 2: Resposta a Incidente
```
1. infrastructure-maintainer → Identificar e resolver problema
2. support-responder → Comunicar clientes afetados
3. analyst → Adicionar monitoramento para evitar recorrência
4. analytics-reporter → Relatório pós-incidente
```

### Workflow 3: Planejamento de Crescimento
```
1. finance-tracker → Análise financeira atual
2. analyst → Análise de comportamento e métricas
3. infrastructure-maintainer → Planejamento de escala
4. legal-compliance-checker → Verificar compliance em nova escala
```

### Workflow 4: Otimização de Conversão
```
1. analyst → Análise de funil atual
2. analytics-reporter → Relatório de pontos de atrito
3. infrastructure-maintainer → Otimizar performance crítica
4. support-responder → Entender objeções de clientes
```

---

## 📝 Notas de Uso

- Cada agente é independente e pode ser usado isoladamente
- Agentes podem ser combinados para workflows complexos
- Sempre verifique os boundaries de cada agente antes de iniciar
- Mantenha o contexto entre agentes quando fizer sentido

---

## 🔗 Links Rápidos

| Agente | Arquivo |
|--------|---------|
| infrastructure-maintainer | [references/infrastructure-maintainer.md](./references/infrastructure-maintainer.md) |
| analytics-reporter | [references/analytics-reporter.md](./references/analytics-reporter.md) |
| support-responder | [references/support-responder.md](./references/support-responder.md) |
| finance-tracker | [references/finance-tracker.md](./references/finance-tracker.md) |
| legal-compliance-checker | [references/legal-compliance-checker.md](./references/legal-compliance-checker.md) |
| analyst | [references/analyst.md](./references/analyst.md) |
