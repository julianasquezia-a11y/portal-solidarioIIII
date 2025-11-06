# Portal Solidário — Entrega Final

Este repositório contém a entrega final do projeto **Portal Solidário**, com foco em:
- Controle de versão (Git/GitFlow)
- Acessibilidade (WCAG 2.1 — Nível AA)
- Otimização para produção
- Documentação técnica e deploy

## Estrutura do repositório
```
/ (raiz)
├─ index.html
├─ css/
│  ├─ styles.min.css
├─ js/
│  ├─ app.min.js
├─ README.md
├─ .github/
│  ├─ PULL_REQUEST_TEMPLATE.md
│  └─ ISSUE_TEMPLATE.md
└─ docs/
   ├─ ACCESSIBILITY.md
   └─ GITFLOW.md
```

## Como entregar no GitHub (passo a passo rápido)
1. Crie um repositório público no GitHub (ex: `portal-solidarioIII`).  
2. No seu repositório local:
```bash
git init
git remote add origin https://github.com/SEU-USUARIO/portal-solidarioIII.git
# siga a estratégia GitFlow: main, develop, feature/*, release/*, hotfix/*
```
3. Exemplos de commits semânticos:
```
feat(auth): adicionar login via email
fix(form): corrigir validação do campo email
docs(readme): atualizar seção de deploy
chore: atualizar dependências de build
```

## Requisitos de avaliação (como atendemos)
- **WCAG 2.1 AA**: Skip link, roles, ARIA attributes, teclado, contraste, alto contraste e modo escuro.
- **Git/GitHub**: Incluímos templates de PR/Issue e um guia GITFLOW em `docs/GITFLOW.md`.
- **Otimização**: Arquivos CSS e JS minificados já disponíveis em `css/styles.min.css` e `js/app.min.js`.
- **Documentação**: README, docs/ACCESSIBILITY.md e instruções de deploy.

## Deploy (GitHub Pages)
1. No GitHub, ative GitHub Pages nas configurações do repositório (branch `main` / pasta `/`).
2. Aguarde a URL pública (ex: `https://SEU-USUARIO.github.io/portal-solidarioIII/`).
3. Verifique acessibilidade com Lighthouse e ferramentas como a extensão Axe.

## Checklist de entrega (para garantir que a atividade não será zerada)
- [ ] Repositório público
- [ ] README completo na raiz
- [ ] Histórico de commits organizado (use tags e releases)
- [ ] Issues, milestones e PRs utilizados para documentar o fluxo

## Observações finais
Coloque o link público do repositório no Ambiente Virtual conforme instruções da disciplina. Se quiser, eu posso:
- subir os arquivos para seu repositório **se** você fornecer acesso (token) ou me instruir passo a passo; ou
- gerar o arquivo ZIP com todo o projeto (link abaixo) para você subir manualmente.

Bom trabalho e sucesso na entrega!
