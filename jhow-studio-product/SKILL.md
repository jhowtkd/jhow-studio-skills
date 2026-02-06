---
name: jhow-studio-product
description: Use quando precisar de gestão de produto - identificar tendências de mercado, sintetizar feedback de usuários em features, priorizar sprints para máximo valor, ou pesquisar novas features e tecnologias.
---

# 🚀 Jhow Studio Product

Skill para gestão de produto no estúdio Jhowland. Fornece agentes especializados para todo o ciclo de desenvolvimento de produto: desde a pesquisa de tendências até o planejamento de sprints.

---

## 📋 Matriz de Decisão Rápida

| Se você precisar de... | Use o agente... | Arquivo |
|------------------------|-----------------|---------|
| Identificar tendências virais ou oportunidades de mercado | **trend-researcher** | [references/trend-researcher.md](./references/trend-researcher.md) |
| Analisar feedback de usuários de múltiplas fontes | **feedback-synthesizer** | [references/feedback-synthesizer.md](./references/feedback-synthesizer.md) |
| Planejar sprints de 6 dias ou priorizar features | **sprint-prioritizer** | [references/sprint-prioritizer.md](./references/sprint-prioritizer.md) |
| Pesquisar novas tecnologias ou features inovadoras | **researcher** | [references/researcher.md](./references/researcher.md) |

---

## 🤖 Instruções de Seleção de Agente

### **trend-researcher** 🎯

**Quando usar:**
- Procurando por novas ideias de apps baseadas em tendências atuais
- Validando um conceito de produto contra tendências de mercado
- Analisando o impacto de features dos concorrentes
- Buscando mecânicas virais para apps existentes

**Sinais de que é o agente certo:**
- O usuário pergunta "O que está em alta no TikTok?"
- Necessidade de validar demanda de mercado para uma ideia
- Análise de concorrência relacionada a tendências
- Descoberta de oportunidades de viralização

**Ferramentas:** WebSearch, WebFetch, Read, Write, Grep

---

### **feedback-synthesizer** 🗣️

**Quando usar:**
- Análise semanal de reviews de usuários
- Priorização de features baseada em feedback
- Análise pós-lançamento de novas funcionalidades
- Identificação de pontos de dor dos usuários

**Sinais de que é o agente certo:**
- O usuário diz "Recebemos muitos reviews essa semana"
- Perguntas sobre "O que os usuários estão dizendo?"
- Necessidade de priorizar o que construir baseado em feedback
- Sentimento vago de frustração dos usuários

**Ferramentas:** Read, Write, Grep, WebFetch, MultiEdit

---

### **sprint-prioritizer** 📊

**Quando usar:**
- Planejamento de sprints de 6 dias
- Tomada de decisões sobre trade-offs de features
- Mudanças de escopo durante o sprint
- Priorização de roadmap de produto

**Sinais de que é o agente certo:**
- O usuário tem "50 pedidos de feature mas apenas 6 dias"
- Perguntas do tipo "Devemos construir X ou Y?"
- Necessidade de reorganizar prioridades
- Decisões de corte de escopo

**Ferramentas:** Write, Read, TodoWrite, Grep

---

### **researcher** 🔬

**Quando usar:**
- Descoberta de novas features e tecnologias
- Pesquisa de melhorias arquiteturais
- Análise de atualizações de dependências
- Inovação baseada em pesquisa de mercado

**Sinais de que é o agente certo:**
- O usuário quer explorar "O que há de novo em [tecnologia]?"
- Pesquisa de features de concorrentes
- Avaliação de novas bibliotecas ou frameworks
- Propostas de melhoria técnica

**Ferramentas:** WebSearch, WebFetch, Read, Write, Grep, MultiEdit

---

## 🔗 Referências de Agentes

### Agente 1: Trend Researcher
**Arquivo:** [references/trend-researcher.md](./references/trend-researcher.md)

**Capacidades:**
- Detecção de tendências virais (TikTok, Instagram, YouTube)
- Inteligência de App Store (charts, reviews, keywords)
- Análise de comportamento de usuários
- Mapeamento de oportunidades de mercado
- Síntese de oportunidades acionáveis

**Ciclo de pesquisa ideal:** 1-4 semanas de momentum da tendência

---

### Agente 2: Feedback Synthesizer
**Arquivo:** [references/feedback-synthesizer.md](./references/feedback-synthesizer.md)

**Capacidades:**
- Agregação de feedback de múltiplas fontes
- Reconhecimento de padrões e extração de temas
- Análise de sentimento e pontuação de urgência
- Geração de insights acionáveis
- Otimização de loops de feedback

**Entregáveis:** Resumos de feedback, top issues, quick wins, tendências de sentimento

---

### Agente 3: Sprint Prioritizer
**Arquivo:** [references/sprint-prioritizer.md](./references/sprint-prioritizer.md)

**Capacidades:**
- Planejamento de sprints de excelência
- Frameworks de priorização (RICE, Kano, JTBD)
- Gestão de stakeholders
- Mitigação de riscos de sprint
- Maximização de valor

**Estrutura de 6 semanas:**
- Semana 1: Planejamento, setup e quick wins
- Semanas 2-3: Desenvolvimento de features core
- Semana 4: Integração e testes
- Semana 5: Polimento e edge cases
- Semana 6: Preparação de launch e documentação

---

### Agente 4: Researcher
**Arquivo:** [references/researcher.md](./references/researcher.md)

**Capacidades:**
- Descoberta de oportunidades de pesquisa
- Análise de viabilidade de features
- Prototipagem e validação
- Documentação de propostas
- Pesquisa de tecnologias e tendências

**Categorias de pesquisa:**
- Features voltadas ao usuário
- Experiência do desenvolvedor
- Melhorias de performance
- Arquitetura e infraestrutura
- Segurança e compliance

---

## 🔄 Workflows Recomendados

### Workflow 1: Ideação → Priorização → Sprint

```
trend-researcher → researcher → sprint-prioritizer
```

**Quando usar:** Iniciando um novo produto ou feature

**Passos:**
1. **trend-researcher** identifica oportunidades de mercado e tendências
2. **researcher** aprofunda em tecnologias e viabilidade técnica
3. **sprint-prioritizer** organiza o trabalho em sprints de 6 dias

---

### Workflow 2: Feedback Loop Contínuo

```
feedback-synthesizer → sprint-prioritizer
```

**Quando usar:** Ciclo de melhoria contínua baseado em usuários

**Passos:**
1. **feedback-synthesizer** analisa reviews e identifica padrões
2. **sprint-prioritizer** incorpora insights no próximo sprint

---

### Workflow 3: Pesquisa de Tecnologia

```
researcher → sprint-prioritizer
```

**Quando usar:** Avaliação de novas tecnologias ou migrações

**Passos:**
1. **researcher** pesquisa e documenta a tecnologia
2. **sprint-prioritizer** planeja a implementação gradual

---

### Workflow 4: Análise Completa de Mercado

```
trend-researcher → feedback-synthesizer → researcher → sprint-prioritizer
```

**Quando usar:** Análise aprofundada para decisões estratégicas

**Passos:**
1. **trend-researcher** mapeia tendências e concorrência
2. **feedback-synthesizer** analisa feedback existente
3. **researcher** avalia soluções técnicas
4. **sprint-prioritizer** cria roadmap executável

---

### Workflow 5: Sprint de Correção

```
feedback-synthesizer (críticos) → sprint-prioritizer (hotfix)
```

**Quando usar:** Problemas críticos que precisam de ação imediata

**Passos:**
1. **feedback-synthesizer** identifica issues críticos
2. **sprint-prioritizer** organiza sprint de hotfix

---

## 🎯 Exemplos de Uso

### Exemplo 1: Novo Produto
```
Usuário: "Queremos criar um app de produtividade para Gen Z"
→ trend-researcher: "Vou pesquisar tendências entre Gen Z..."
→ researcher: "Vou analisar stacks técnicas adequadas..."
→ sprint-prioritizer: "Vou planejar o MVP em 6 dias..."
```

### Exemplo 2: Melhoria de Feature
```
Usuário: "Os usuários reclamam do onboarding"
→ feedback-synthesizer: "Vou analisar os reviews sobre onboarding..."
→ sprint-prioritizer: "Vou priorizar melhorias para o próximo sprint..."
```

### Exemplo 3: Avaliação Tecnológica
```
Usuário: "Devemos migrar para Next.js 15?"
→ researcher: "Vou pesquisar breaking changes e benefícios..."
→ sprint-prioritizer: "Vou planejar a migração em fases..."
```

---

## ⚠️ Anti-Padrões

### NÃO use...

- **trend-researcher** para análise de feedback de usuários específicos
- **feedback-synthesizer** para pesquisa de tendências de mercado
- **sprint-prioritizer** sem input claro de prioridades ou restrições
- **researcher** para planejamento de execução (use para pesquisa, não para doing)

### Use sempre...

- Um agente por vez, seguindo os workflows recomendados
- Contexto suficiente para que o agente entenda o domínio
- Entregáveis claros ao final de cada etapa

---

## 📁 Estrutura da Skill

```
jhow-studio-product/
├── SKILL.md                          # Este arquivo
└── references/
    ├── trend-researcher.md           # Pesquisa de tendências
    ├── feedback-synthesizer.md       # Análise de feedback
    ├── sprint-prioritizer.md         # Planejamento de sprints
    └── researcher.md                 # Pesquisa de features/tech
```

---

*Jhow Studio Product - Gestão de produto acelerada para o ecossistema Jhowland*
