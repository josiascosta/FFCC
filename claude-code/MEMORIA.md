# Memória do Projeto — FFCC (Financeiro Família Carvalho da Costa)

Este arquivo guarda os combinados de como Josias e o Claude trabalham juntos neste projeto. Deve ser mantido atualizado e lido no início de qualquer sessão de trabalho no FFCC.

## Sobre o projeto

- App de finanças familiares (Josias + Carol), contribuições fixas mensais: Josias R$2.000 / Carol R$1.500
- Frontend: `index.html` único, vanilla HTML/CSS/JS, mobile-first
- Backend: Google Apps Script, lendo/gravando na planilha Google Sheets ("Financeiro Família Carvalho da Costa", aba `Base`)
- Repo público: https://github.com/josiascosta/FFCC — publicado via GitHub Pages em josiascosta.github.io/FFCC
- PRD completo: [`PRD.md`](./PRD.md), nesta mesma pasta

## Fluxo de desenvolvimento (SEMPRE seguir esta ordem)

1. **Orientação** — Josias descreve o que quer (informalmente)
2. **História de usuário** — Claude escreve a história de usuário formal
3. **Validação** — Josias aprova ou pede ajustes na história antes de qualquer código
4. **Atualização do PRD** — Claude atualiza `PRD.md` com a história aprovada, documentando a mudança
5. **Desenvolvimento** — Claude implementa a mudança no `index.html`
6. **Preview local** — Claude sobe a versão modificada no servidor local (Python `http.server`, porta 8080) pra Josias testar
7. **Teste e aprovação** — Josias testa e dá o OK explícito
8. **Changelog** — antes de commitar, Claude atualiza o `CHANGELOG.md` (na raiz do repo) com uma entrada completa e detalhada: o que mudou, qual funcionalidade nova foi entregue, o contexto dela e o problema que ela resolve — não só uma linha genérica tipo "melhorias no front"
9. **Commit e push** — só depois do OK e do changelog atualizado, Claude commita e sobe pro GitHub

**Regra de ouro:** nunca pular direto pro código. Nunca commitar/push sem aprovação explícita de teste. Nunca commitar sem antes atualizar o changelog.

## Ambiente técnico já configurado (2026-09-19)

- Git e GitHub CLI instalados via winget nesta máquina (antes não existiam)
- `gh` autenticado como usuário GitHub `josiascosta`
- Identidade de commit: nome `josiascosta`, e-mail `<id>+josiascosta@users.noreply.github.com` (noreply do GitHub, não expõe e-mail real)
- Clone local: `C:\Users\Josias\Documents\Projetos\FFCC`
- Preview local: `python -m http.server 8080` rodando na pasta do repo — acessar via `http://localhost:8080` no PC. Acesso pelo celular na mesma Wi-Fi ainda pendente de configurar (precisa do IP local da máquina + liberar porta no firewall — combinar com Josias antes de mexer no firewall)
- Conexão MCP do Google Drive/Sheets está quebrada (`deleted_client`) — não dá pra ler a planilha/Apps Script diretamente por enquanto

## Mudanças no front não exigem mexer no backend

O front se comunica com o Apps Script via fetch (POST/GET) mantendo um contrato fixo de parâmetros. Enquanto esse contrato não mudar, dá pra evoluir o `index.html` livremente sem tocar no `Code.gs`.
