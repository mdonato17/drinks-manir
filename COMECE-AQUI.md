# COMECE AQUI — App Drinks Manir

> Porta de entrada desta pasta. (Mapa geral: `../_MAPA-DOS-PROJETOS.md`)

**O que é:** um app web (PWA, funciona offline e instala no celular) com sua carta de coquetéis — catálogo de 80 drinks filtráveis + um gerador que monta receitas com o que você tem em casa.
**Tipo:** 💼 Negócio próprio / ferramenta pessoal (usa o catálogo GS Sabores + sua adega).
**Status agora:** ✅ v2 (27/11/2026): a carta ganhou as receitas da pasta **Drinks** do Instagram (237 receitas de 230 posts, com foto e link do post) + filtro "Ingrediente / sabor" e "Origem"; cada filtro ligado estreita a lista (vodka + maçã = só os que têm os dois).
**Próximo passo:** não há um roadmap escrito — o app está "pronto" em v1. Se quiser evoluir, dá pra criar um plano.

## Onde estão as coisas (pasta plana, ~8 arquivos)
- `index.html` → a carta interativa + a base dos 80 drinks
- as receitas do Instagram ficam DENTRO do `index.html` (entre `IG:INICIO` e `IG:FIM`), geradas por `_captura/montar.py`
- `fotos/` → a foto de cada post (600 px)
- `_captura/` → bruto da captura: lista dos posts, vídeos, transcrições, texto de tela e os scripts (fora do git, 1,2 GB)
- `gerador.html` → o gerador de receitas com filtros e estoque salvo no navegador
- `manifest.webmanifest` + `sw.js` → o que faz virar app instalável e offline
- `icon-*.png` → ícones do app

## Verdade viva
Não tem doc de estado (é um app pronto, não um projeto em obras). O histórico está no próprio código e no git.

_Atualizado: 2026-07-13 · parte do sistema de organização (ver `../_MAPA-DOS-PROJETOS.md`)_


## 📥 Degrau 0 — INGESTÃO de referência (ativo desde 27/07/2026, GO do Manir)

Referência de vídeo ou criativo que o Manir mandar pra este projeto **não entra crua na produção**: vira **ficha estruturada** pela skill `decupador-referencias` (custo ZERO de crédito) antes da ideação — mecanismo do gancho, travas, condições de falha, caminho de réplica. A ideação consome a FICHA, nunca o vídeo cru.

- **Acervo (casa única):** `_CENTRAL-DE-CONSULTA/ACERVO-DE-FICHAS/` · **doutrina e 8 comandos:** `Skills Global/decupador-referencias/SKILL.md`
- Consulta ao banco sempre por **TRABALHO A EXECUTAR**, nunca por nicho — e a tese deste projeto vem ANTES da consulta (a ficha executa a tese, jamais a sugere).
- Cumpre a Lei da Referência Viva (Regra 2.9 H1 do pré-voo) no ato do recebimento.

## 🔴 Vigilância Goldratt Toyota (ativa desde 22/07/2026)

Este projeto está sob vigilância contínua do `@goldratt-toyota` — o guardião de fluxo e conformidade de todos os projetos (agente em `~/.claude/agents/goldratt-toyota.md` · regra sempre ligada em `~/.claude/rules/goldratt-toyota.md`). Os 3 momentos valem em toda ação daqui: pré-condições conferidas no INÍCIO, Jidoka (parar a linha) diante de anormalidade DURANTE, inspeção final no FIM antes de qualquer entrega. Entrega não-conforme NÃO segue até sair correção + contramedida. Decisão criativa, aprovação e GO continuam sendo só do Manir.
