# MÓDULO — Kit de qualidade dos agentes (recomendado em 04/12/2026)

**Objetivo:** o trabalho sair melhor de primeira e o André ser chamado **menos** vezes.
**Regra de ouro:** nada deste kit cria um ponto novo de aprovação. O André continua aprovando só o que já aprova (imagens-amostra, marcos/fim de fase, merge na main, gasto de crédito). O resto o agente decide, faz e registra.

Tudo aqui é **recomendação**, não regra. Se uma ferramenta atrapalhar, troque ou largue e anote em `LICOES_APRENDIDAS.md`.

## Ferramentas recomendadas
Existência e descrição conferidas no GitHub em 04/12/2026. **Ainda não testadas no nosso fluxo**: leia o SKILL.md antes de instalar (ver `SKILLS_EXTERNAS.md`).

| Ferramenta | Repositório | Para que serve aqui |
|---|---|---|
| Superpowers | `obra/superpowers` | Planeja → divide em tarefas → um subagente constrói → outro revisa. É a regra "quem constrói não revisa" automatizada. |
| gstack (alternativa) | `garrytan/gstack` | Revisão, QA, trava contra comando destrutivo, PR com evidência. **Use Superpowers OU gstack, não os dois.** |
| Webapp Testing | `anthropics/skills` (skill `webapp-testing`) | Playwright abre o link web do jogo em tela de celular, tira print e lê erros do console. |
| Ponytail | `DietrichGebert/ponytail` | Código mais enxuto; evita biblioteca/arquivo desnecessário. |
| Context7 | `upstash/context7` | Documentação atual da engine (Godot 4, Phaser) para não usar API velha. |

Documentação oficial de apoio: `code.claude.com/docs/en/best-practices`, `/sub-agents`, `/hooks`, `/skills`, `/memory` e o artigo `anthropic.com/engineering/effective-harnesses-for-long-running-agents`.

## Como aplicar em cada jogo
1. **Subagentes fixos** em `.claude/agents/`: `construtor` (Sonnet, executa), `revisor` (contexto novo, não viu a construção), `qa-celular` (usa Webapp Testing). Assim a revisão acontece sem o André intermediar.
2. **Hooks** (configuração do Claude Code): rodar os testes automáticos antes de cada commit e bloquear push direto na main. Hook não pergunta nada ao André: só barra erro.
3. **Antes de mandar link de teste:** print em tela de celular (ex.: 412×915, em pé e deitado), console sem erro, controles de toque visíveis. Se falhar, corrigir antes de avisar.
4. **Arquivo de progresso** (`docs/PROGRESSO.md` ou o equivalente do jogo) atualizado no fim de cada sessão: o que foi feito, o que falta, próximo passo. Qualquer sessão ou IA (Claude/Codex) retoma sem perguntar.
5. **Instalação:** numa sessão com terminal (`/plugin` ou `npx skills add <repo>`), só o necessário. Agente sem rede não instala; registra o pedido.

## O que NÃO usar nos jogos
- Three.js (jogos são 2D).
- Claude-Mem (já registramos tudo no repositório).
- "Clonar app/jogo" (Craft Anything etc.) como produto: só para estudar mecânica; arte e código sempre originais.
- Scrapling, gerador de diagramas: sem uso no fluxo atual.
