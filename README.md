# 🤖 Jhow Studio Skills

Coleção completa de skills para Kimi Code CLI, baseada no ecossistema Jhowland Studio de 54+ agentes de IA especializados.

## 📦 Skills Incluídas

| Skill | Agentes | Descrição |
|-------|---------|-----------|
| [`jhow-studio-autonomous`](./jhow-studio-autonomous/) | 7 | Agentes autônomos para melhorias contínuas |
| [`jhow-studio-development`](./jhow-studio-development/) | 10 | Desenvolvimento de software |
| [`jhow-studio-design`](./jhow-studio-design/) | 8 | Design e UX |
| [`jhow-studio-marketing`](./jhow-studio-marketing/) | 7 | Marketing e growth |
| [`jhow-studio-product`](./jhow-studio-product/) | 4 | Gestão de produto |
| [`jhow-studio-project-mgmt`](./jhow-studio-project-mgmt/) | 3 | Gestão de projetos |
| [`jhow-studio-operations`](./jhow-studio-operations/) | 6 | Operações do studio |
| [`jhow-studio-testing`](./jhow-studio-testing/) | 7 | Testes e QA |
| [`jhow-studio-bonus`](./jhow-studio-bonus/) | 2 | Agentes bônus |

**Total: 54 agentes especializados em 9 skills organizadas**

---

## 🚀 Instalação

### Opção 1: Copiar para diretório de skills do Kimi

```bash
# Clone o repositório
git clone https://github.com/jhowtkd/jhow-studio-skills.git

# Copie as skills para o diretório do Kimi
cp -r jhow-studio-skills/* ~/.config/agents/skills/
```

### Opção 2: Usar como submódulo

```bash
cd ~/.config/agents/skills
git submodule add https://github.com/jhowtkd/jhow-studio-skills.git jhow-studio
cp -r jhow-studio/* .
```

---

## 🎯 Como Usar

As skills são carregadas automaticamente pelo Kimi Code CLI quando você descreve uma tarefa relevante.

### Exemplos de Uso

```
"Otimize a performance desta página React"
→ Carrega: jhow-studio-autonomous (bolt)

"Revise este código por segurança"
→ Carrega: jhow-studio-autonomous (sentinel)

"Crie um MVP de app de delivery"
→ Carrega: jhow-studio-development (rapid-prototyper)

"Melhore a acessibilidade deste componente"
→ Carrega: jhow-studio-design (palette)

"Analise o schema do banco de dados"
→ Carrega: jhow-studio-development (database-engineer)

"Faça code review deste PR"
→ Carrega: jhow-studio-development (code-reviewer)

"Crie conteúdo para Instagram"
→ Carrega: jhow-studio-marketing (instagram-curator)
```

---

## 📁 Estrutura

Cada skill segue a estrutura padrão do Kimi:

```
skill-name/
├── SKILL.md                    # Metadados e instruções
└── references/
    ├── agente-1.md             # Agente especializado
    ├── agente-2.md             # Agente especializado
    └── ...
```

---

## 🔗 Links

- **Repositório original:** [jhowtkd/jhowlandstudio](https://github.com/jhowtkd/jhowlandstudio)
- **Documentação Kimi Skills:** [Kimi Code CLI Docs](https://docs.kimi.ai)

---

## 📄 Licença

MIT - Baseado no ecossistema Jhowland Studio

---

**Versão:** 1.0.0  
**Atualizado:** 2026-02-06
