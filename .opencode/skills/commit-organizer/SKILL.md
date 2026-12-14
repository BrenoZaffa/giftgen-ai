---
name: commit-organizer
description: Use ONLY when the user asks to create, organize, split, review, or write git commits, commit messages, or staging plans (e.g. "commit", "commitar", "organizar commits", "mensagem de commit", "conventional commits"). Enforces small atomic commits, Conventional Commits in Portuguese, and mandatory AI co-authorship trailers.
---

# Organizador de Commits

## Objetivo
Produzir commits pequenos, atômicos e bem descritos, usando Conventional Commits em português, com coautoria da IA que executou o trabalho.

## Quando usar
- Usuário pedir para commitar, separar commits, revisar staged/unstaged, ou escrever mensagem de commit.
- Não usar para mudanças de código sem pedido de commit.

## Fluxo obrigatório
1. **Inspecionar estado (antes de qualquer commit)**
   - Rodar: `git status`, `git diff --stat`, `git diff`, `git diff --staged`, `git log --oneline -5`.
   - Identificar intenção(ões) reais da mudança; detectar arquivos sensíveis/segredos (nunca commitar).
2. **Planejar commits pequenos (atômicos)**
   - 1 commit = 1 intenção. Prefira vários commits pequenos a um grande.
   - Separar por tipo/tema: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `perf`, `revert`.
   - Não misturar refactor/formatação com mudança funcional. Não misturar feature com fix não relacionado.
   - Se o diff tiver temas diferentes, propor divisão e pedir confirmação quando necessário.
3. **Stage seletivo**
   - Stage apenas arquivos/hunks da intenção atual (`git add <arquivo>` ou `git add -p`).
   - Nunca usar stage cego em mudanças mistas. Conferir com `git diff --staged`.
4. **Escrever mensagem (Conventional Commits, em português)**
   - Formato:
     - `tipo(escopo-opcional): resumo curto`
     - linha em branco
     - corpo opcional (o quê/por quê, não o como óbvio)
     - linha em branco (se houver trailers)
     - trailers (coautoria)
   - Regras:
     - `tipo` no padrão Conventional Commits (inglês): `feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert`.
     - `resumo` e `corpo` em português, claros e objetivos; sem ponto final no resumo; ~72 chars.
     - Use `!` após tipo/escopo ou `BREAKING CHANGE:` no corpo para quebra de compatibilidade.
     - Não inventar escopo; use apenas se fizer sentido no projeto.
5. **Executar commit**
   - Só commitar quando o usuário pedir explicitamente.
   - Não usar `--amend`, `--no-verify`, push, nem criar PR sem pedido explícito.
   - Se hook falhar: corrigir o problema e criar um **novo** commit (nunca amend do commit que falhou).
6. **Validar e reportar**
   - Mostrar `git status` e `git log --oneline -3` após o commit.
   - Reportar quais arquivos/intenções entraram em cada commit.

## Coautoria da IA (obrigatória)
Sempre incluir trailer de coautoria da IA que realizou o commit, no final da mensagem:

```
Co-authored-by: <Nome da IA> <email>
```

Padrão neste ambiente (ajustar se outra IA executar):
```
Co-authored-by: opencode (big-pickle) <noreply@opencode.ai>
```

- Se houver múltiplas IAs envolvidas, incluir um trailer por IA.
- Não remover coautores humanos; apenas adicionar a coautoria da IA.

## Modelo de mensagem

```
tipo(escopo): resumo em português

Contexto curto do motivo/impacto, quando necessário.

Co-authored-by: opencode (big-pickle) <noreply@opencode.ai>
```

## Exemplos

**Simples**
```
fix: corrigir validação de e-mail no cadastro

Co-authored-by: opencode (big-pickle) <noreply@opencode.ai>
```

**Com escopo e corpo**
```
feat(api): adicionar endpoint de geração de sugestões

Permite solicitar sugestões de presentes com base no perfil informado.

Co-authored-by: opencode (big-pickle) <noreply@opencode.ai>
```

**Quebra de compatibilidade**
```
feat(auth)!: exigir token no acesso à API

BREAKING CHANGE: rotas públicas agora exigem autenticação Bearer.

Co-authored-by: opencode (big-pickle) <noreply@opencode.ai>
```

**Divisão recomendada (exemplo)**
- Commit 1: `refactor(ui): extrair componente de cartão de presente`
- Commit 2: `feat(ui): exibir preço estimado no cartão de presente`
- Commit 3: `test(ui): cobrir renderização do preço estimado`

## Checklist antes de commitar
- [ ] Diff revisado (`status`/`diff`/`diff --staged`) e sem segredos.
- [ ] Commit é atômico (uma intenção) e pequeno.
- [ ] Mensagem em Conventional Commits com resumo/corpo em português.
- [ ] Trailer `Co-authored-by` da IA presente.
- [ ] Stage contém apenas o que pertence a este commit.
- [ ] Usuário pediu explicitamente o commit.
