# COMECE AQUI — App Drinks Manir

> Porta de entrada desta pasta. (Mapa geral: `../_MAPA-DOS-PROJETOS.md`)

**O que é:** um app web (PWA, funciona offline e instala no celular) com sua carta de coquetéis — catálogo de 80 drinks filtráveis + um gerador que monta receitas com o que você tem em casa.
**Tipo:** 💼 Negócio próprio / ferramenta pessoal (usa o catálogo GS Sabores + sua adega).
**Status agora:** ✅ v3 (29/11/2026): app refeito — filtros vivos (destilado, família, sabor, licores, perfil, ocasião, força, método), **Minha adega** (lista de 242 ingredientes para marcar o que tem; cada drink mostra o que falta ou o que precisa preparar), receita em tela cheia com multiplicador de doses, favoritos e "já fiz", e receita dos 44 xaropes/preparos caseiros. Fonte da tela: `_captura/v3/app.html`; dados montados por `_captura/v3/montar_v3.py` (dicionário de ingredientes em `dic_*.json`, classificação em `cls*.json`, preparos em `preparos.json`). Ícone novo em `_captura/v3/icone.svg`. **29/11 (2ª rodada):** 482 drinks — +24 "Criações da casa" (garrafas especiais do Manir, `novos_casa.json`) e +141 dos perfis de @bevsbybeverly, @nikki.sips e @itscocktailhour_ (`novos_pf*.json`; leitura por `/api/v1/media/{id}/info/` na sessão logada, 60–100 posts recentes por perfil); todas as linhas em ml/g (`nzs*.json`); sugestão de defumação por madeira (o Manir tem defumador: oak, pear, apple, cherry, peach, pecan); 67 preparos caseiros com receita. Pendente: 32 posts de drinks sem receita em lugar nenhum; 32 drinks têm "Preparo sugerido" (o post não trazia o modo de preparo).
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

## Atualização 29/11/2026 (noite) — rodada 2 dos perfis + marshmallow + adega com salvar
- **No ar (cache v8):** 1.047 drinks, 583 itens na adega, 145 preparos caseiros com receita, 0 linhas sem ml/g (medido pelo `montar_v3.py`).
- **Entrou:** 565 receitas lidas de 14 perfis de criadores (`_captura/v3/perfis2-p*.json` → `pf5..19.json` → `novos_pf5..19_*.json`); 16 criações da casa com marshmallow (`novos_casa_marshmallow.json`); botão "Salvar alterações" na Minha adega (`patch_adega.py`); ícone com `?v=3`.
- **Fusão de itens repetidos:** `_captura/v3/fusao2.json` (lido pelo `montar_v3.py`). 10 preparos sem receita na legenda ganharam "Preparo sugerido" em `novos_zz_preparos2.json`.
- **Não conferido:** doses e preparos marcados "Preparo sugerido" são dos agentes de extração, sem segundo olho. 42 drinks sem família. Busca no Instagram por posts com as garrafas especiais: não feita.
- **iPhone:** para o ícone novo aparecer, remover o atalho da tela inicial e adicionar de novo pelo Safari.

## Atualização 12/12/2026 — celular (cache v20)
- **Filtro não rolava no celular:** o painel herdava `align-self:start` do layout de computador e crescia até 3.129 px, sem nada para rolar; o toque passava para a página de trás. Agora só a lista do meio rola, "Fechar" e "Ver drinks" ficam fixos, e a página de trás trava (`trava()` em `app.html`, vale também para as folhas).
- **"Criar drink" voltou ao celular** (tinha a classe `hide-m`). Os 3 botões do topo têm linha própria.
- Entre 29/11 e 30/11 entraram também: busca tolerante a erro, filtro de sabor em 14 tópicos, Adaptar receita, Fotografar rótulo, Xaropes, preparo em passos. Cada um tem o seu `_captura/v3/patch_*.py`.
- Fonte da tela: `_captura/v3/app.html` (nunca editar o `index.html`, que é gerado por `montar_v3.py`).

## Atualização 19/12/2026 — busca da carta corrigida (cache v23, publicado)
- Defeito: "Pera" trazia drinks sem pera, porque a busca achava pedaço de palavra ("esPERA", "temPERAtura") e lia também a descrição e o preparo, com erro de 1 letra liberado em palavra curta.
- Agora (`buscaTem` em `_captura/v3/app.html`, aplicado por `patch_busca.py`): palavra inteira ou plural, só nome, ingredientes, itens e sabores; acento livre; português e inglês (pera/pear, maçã/apple, pêssego/peach etc.); erro de digitação só em palavra com 5 letras ou mais. Medido: pera 50 drinks, 0 sem pera; Pêra = Pera.

## Atualização 15/12/2026 — 50+ drinks por destilado (cache v22, publicado)
- **No ar:** 1.958 drinks · 255 com sugestão de defumação · 106 na aba nova "Mixologia premiada" (receitas de Difford's Guide, Punch, Imbibe, Avuá, Leblon e outras, com botão "Ver a fonte").
- **Destilados de base, todos com 50 ou mais** (medido pelo `_captura/v3/contar.py`): tequila blanco 220 · gin 206 · vodka 152 · bourbon 136 · rum branco 111 · cachaça 94 · reposado 83 · rum escuro 74 · pisco 70 · mezcal 67 · rye 67 · absinto 65 · escocês 63 · conhaque 63 · rum com especiarias 62 · irlandês 61 · calvados 60 · vodka de baunilha 57 · cachaça envelhecida 57 · rum de coco 56. **Abaixo de 50:** bananinha (17) e saborizados (tequila de coco, vodka de lima etc.).
- **Ordens do dono (12 e 15/12):** nenhuma foto de comida (fica sem capa: lista em `_captura/v3/sem_capa.json`) · **sem guirial** · **sem caipirinhas** (qualquer nome com "caipi" é barrado no `montar_v3.py`) · priorizar defumados · preferir mixologistas renomados.
- **Fontes novas no Instagram:** theeducatedbarfly, highproofpreacher, stevethebartender, thecraftycocktail (defumados), moodymixologist, the_shadow_bartender, apartment_bartender, trufflesontherocks, eusouotato, felipegg_, lpbartender, cachacaseleta, barsolpisco, piscoporton, jamesonwhiskey, tullamoredew, novofogo.
- **Receita repetida** (mesmos itens e medidas em outro post) sai sozinha na montagem: 24 removidas.

## Atualização 12/12/2026 — "Criar com os meus ingredientes" (cache v21, publicado)
- Pedido do Manir: digitar os ingredientes, o app reconhecer (mesmo fora do portal) e montar a receita em ml ou g, com ou sem defumado. Motor próprio, grátis, escolhido por ele.
- Fonte: `_captura/motor/` → `juntar.py` (junta as listas `kb_*.json` + `ajustes.json` em `kb.json`, 1.220 ingredientes, 631 fora do portal) · `motor.js` (reconhece, equilibra açúcar/ácido/álcool, 3 versões, fumaça, passos) · `tela.js/.css/.html` · `montar_gerador.py` (embute tudo no `gerador.html`, entre marcadores).
- Provas: `node teste.js 2000` (6.000 receitas sorteadas, 0 problema) e `node auditoria_final.js` (200 combinações na versão embutida, 176 com item fora do portal, 0 problema).
- Na carta: `_captura/v3/patch_motor.py` faz a criação salva chegar com passos, fumaça, força e sabores. Os filtros antigos do gerador também passaram a usar só ml e g.
- **Ingrediente fora da base (pedido do Manir, 12/12):** `_captura/motor/web.js` procura sozinho na Wikipédia (português, depois inglês), descobre o tipo, o sabor e o teor alcoólico quando o texto diz, e a receita sai direto. Barra o que a Wikipédia dá como tóxico (mamona, ackee, espirradeira), remédio e o que não é de beber. Só pergunta quando não acha com certeza (ex.: baobá, Dolly). Fica guardado em `dm_ing_meus`. Teste: `node web_teste.js "jiló, zacapa"`.
- Tela testada em tamanho de iPhone em dois navegadores (WebKit e Chromium), 0 erro. Não testado no aparelho do Manir. **As doses são calculadas, ninguém provou.**
