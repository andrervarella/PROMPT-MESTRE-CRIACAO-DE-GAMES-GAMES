# CHANGELOG — METODOLOGIA UNIVERSAL DE GAMES COM IA

Registra **mudanças aprovadas e publicadas** na metodologia universal. Não confundir com mudanças em jogos específicos.

## [4.9] — 2026-12-10 (regra de modelos de IA do dono; proposta por PR)

**Motivo:** o dono definiu (10/12/2026) como dividir o trabalho entre modelos em todos os jogos: Sonnet no simples e operacional (economia), Opus no complexo, crítico ou repetido e na revisão, Fable só quando o criativo realmente pedir. Evidência: no PROTOCOLO ZERO, a correção crítica do tamanho do personagem não devia ficar com o modelo mais simples.

- `modulos/MODELOS_E_PARALELISMO.md`: seção nova no topo com a regra; prevalece sobre a tabela de níveis quando houver conflito.
- `CLAUDE.md` e `AGENTS.md`: linha de modelos atualizada (antes: "criativo no Fable, execução no Sonnet, Opus não é padrão").
- Mesma regra registrada nos repositórios PROTOCOLO-0-GAME (dev), ARASHI-VANGUARD-GAME (dev) e 8-segundos-GAME (main).
- Compatibilidade: só troca a escolha de modelo; nada muda nos portões, no fluxo de tarefas nem no acervo.

## [4.8] — 2026-12-01 (8 lições novas; proposta por PR)

**Motivo:** o dono jogou o PROTOCOLO ZERO no celular em 01/12 e apontou erros novos (prints): arte provisória aparecendo, personagem que diz uma coisa e faz outra, golpe que trava o jogador, avisos de impacto "arcaicos", animação de "boneco", objeto de cenário cortado, minigame sem consequência para o erro. Pediu que os erros virassem regra.

- `modulos/LICOES_APRENDIDAS.md`: lições 65–72 (fala = ação; nenhum golpe prende o jogador; aviso de impacto no acabamento; animação sem cara de boneco; erro com consequência clara; nenhum placeholder no build exportado; abertura do estúdio na web; objeto de cenário inteiro) e 4 itens novos no checklist (§12).
- Compatibilidade: só acrescenta; nada muda nos portões, no fluxo de tarefas nem no acervo.

## [4.7] — 2026-12-01 (lições aprendidas; proposta por PR)

**Motivo:** pedido do dono (01/12/2026): transformar os erros corrigidos na criação dos jogos em protocolo, para não repeti-los no mesmo jogo nem nos próximos. Evidência: `docs/40_LICOES_DO_DONO.md` (33 itens) e `docs/44_REVISAO_GERAL.md` (34 achados) do PROTOCOLO ZERO, mais o que os agentes aprenderam no processo (worktrees, testes, ferramentas de imagem).

- Novo `modulos/LICOES_APRENDIDAS.md`: 64 lições em 11 temas (pensar antes, escala, imagens de IA, personagem/arma, história, combate/chefes, furtividade, minigames, celular, agentes/Git, comunicação), checklist de entrega (§12) e regra de manutenção (§13). Registra o contexto do processo: o dono cria **pelo celular, sem computador**; a parte que depende disso será revista quando houver computador.
- Novo modelo `MODELO_PROJETO/docs/LICOES_DO_DONO.md`.
- `AGENTS.md`, `PROMPT_MESTRE.md` (seção 0, item 11), `README.md` e `MODELO_PROJETO/AGENTS.md` (item 14) apontam para o módulo.
- Compatibilidade: não altera portões, Contrato de Evidência, fluxo de tarefas nem acervo. Os PRs abertos da V4.6 (#9, #10, #11) seguem independentes.

## [4.5] — 2026-11-15 (DEC-015, proposta por PR; pendente de merge na main)

**Motivo:** tornar a separação Drive × GitHub inequívoca para todos os jogos, a partir da DEC-015 aprovada no ARASHI VANGUARD (`dev`, `docs/DECISOES.md` e `docs/ACERVO_DRIVE.md`).

- **GitHub:** código, engine, documentação, decisões, tarefas, manifestos e **somente assets finais otimizados usados pelo jogo em runtime**. O build deve funcionar sem Drive.
- **Drive:** `GAMES_IA/NOME DO JOGO/` (00–05), com originais aprovados, rascunhos, descartes, sprites em produção, cenários em alta resolução, vídeos, fontes de áudio e ZIPs. Não duplicar tudo.
- **Manifesto:** ID, versão, status, caminho lógico no Drive, caminho no GitHub e SHA-256 de cada representação presente.
- **Upload grande:** o conector do Claude no caso ARASHI teve teto observado de ~3,1 MB por arquivo (não é teto universal do Drive). Em vez de partes soltas, usar PNG recomprimido ou WebP lossless; comparar pixels RGBA e dimensões **exatamente por script**, registrar hash original e da cópia. ZIP redundante não precisa ser reenviado.
- **Privacidade:** avisar que GitHub público mostra arte não lançada. Só o dono decide privatizar. Não apagar assets existentes sem autorização. **Nunca publicar links do Drive**, URLs assinadas ou credenciais no GitHub.
- **Três estados:** salvo no Drive / presente no GitHub / acesso do outro agente verificado. Só afirmar sincronização após verificar.
- **Arquivos atualizados neste PR:** `modulos/ACERVO_DRIVE_GITHUB.md`, `AGENTS.md`, `PROMPT_MESTRE.md`, `README.md`, `CHANGELOG.md`, `modulos/COMUNICACAO_CLAUDE_CODEX.md` e templates em `MODELO_PROJETO/`.
- Compatibilidade: Portões V/1/2/3, revisão de tarefas, branches e regras de aprovação permanecem inalterados. **Nenhuma migração ou remoção automática** de assets de jogos.

## [4.4] — 2026-11-15 (padronização Drive/GitHub; PR desta alteração)

**Decisão do proprietário:** usar Google Drive como acervo mestre de assets de todos os jogos, criando uma pasta por jogo, e o GitHub como fonte de código, documentação, manifestos e assets finais de runtime.

- Novo módulo `modulos/ACERVO_DRIVE_GITHUB.md`: pastas `GAMES_IA/NOME DO JOGO/00...05`, papéis das duas plataformas, manifesto/versão/checksum, controle de permissões e confirmação de sincronização.
- Ajustes em `AGENTS.md`, `PROMPT_MESTRE.md`, `COMUNICACAO_CLAUDE_CODEX.md`, `README.md` e modelo de projeto; esclarece que uma IA não herda acesso Drive de outra, e que o projeto deve compilar sem depender de transferências manuais.
- Exemplo de configuração inicial: pasta `GAMES_IA/ARASHI VANGUARD/` e suas subpastas criadas no Drive, verificadas via listagem. **Os arquivos de imagem ainda não estão necessariamente transferidos**; não declarar upload automático.
- Compatibilidade: o fluxo de tarefas, revisão, testes, branches, Portões V/1/2/3 e aprovação do proprietário permanece válido.

## [4.2] — 2026-11-14 (PR #3)

**Motivo:** ideias de um vídeo sobre organização de jogos feitos com IA (quadro de tarefas para agentes, revisão por agente separado, registro de decisões, skills), comparadas com o protocolo e aprovadas pelo dono. Tudo com recursos gratuitos.

- **Regra fixa 9 e módulo `TAREFAS_REVISAO_TESTES`:** sem tarefa aberta em `docs/TAREFAS.md`, não se edita o jogo (pedido do dono vira tarefa na hora).
- **Etapas por tarefa:** FAZER → REVISAR → TESTAR → FECHADA (ou BLOQUEADA). "Pronto" sem prova não avança; teste falhou, volta para FAZER.
- **Revisão independente/cruzada:** quem revisa não escreveu (de preferência a outra IA; senão subagente novo; senão "REVISÃO NÃO FEITA"). Checklist inclui relógio dos efeitos (tempo real × tempo de jogo em câmera lenta/hit-stop), estados presos e regras do protocolo. Revisão em lote para economizar crédito.
- **Testes que rodam de verdade:** `npm test` desde o primeiro código (Vitest para lógica, Playwright para smoke test), modelo de GitHub Actions em `MODELO_PROJETO/.github/workflows/testes.yml`; bug achado vira teste novo.
- **Um commit por tarefa**, começando pelo ID (`T-012: ...`); decisões citam o ID.
- **Skills de aprendizado:** o que deu trabalho vira skill (`.claude/skills/` e `.agents/skills/`), com o "ok" do dono.
- **Templates:** `TAREFAS.md` com revisor, etapa, teste e commit; em revezamento a IA com a vez edita TAREFAS. `MODELO_PROJETO/AGENTS.md` regra 11.
- **Não adotado:** Obsidian (o GitHub já guarda a memória do projeto) e trava automática (opcional; em repositório privado pode exigir plano pago).
- **Não comprovado:** nenhum jogo rodou ainda com a V4.x; suporte do Codex à pasta `.agents/skills/` não verificado.

## [4.1] — 2026-11-13 (PR #2)

**Motivo:** pedido do dono de poder trocar de IA a qualquer momento sem uma sobrescrever a outra; revisão independente do Fable (média 6,6 de 10 na V4.0 com o PR #2 parcial; as 4 lacunas P0 e as P1 foram aplicadas aqui); e o jeito de trabalhar do dono (jogo completo de uma vez, testador único, áudio em duas fases). Nenhuma nota nova foi dada à V4.1.

- **Troca livre de IA** (`COMUNICACAO` seção 8) e **regra anti-sobrescrita**: vale o histórico do Git, não as anotações; listar branches e PRs abertos; comparar com o commit-base; editar sobre a versão recém-lida; parar e perguntar em caso de contradição.
- **Revezamento** (uma IA por vez) como modo padrão: a IA com a vez atualiza ESTADO e HANDOFF e usa a branch `dev`; merge na `main` nos portões. O modo colaborativo (executora não edita ESTADO/TAREFAS) só vale com duas IAs ao mesmo tempo. Corrige a contradição entre README/AGENTS e COMUNICACAO.
- **Modo "jogo completo"** (`MODO_JOGO_COMPLETO`): o dono aprova imagens-amostra e história no começo; depois a IA toca o jogo inteiro em sequência, parando só no Portão 1, em custos e em bloqueios. Escopo do jogo completo fechado no início.
- **Abertura a sugestões:** o fluxo padrão não é trava; qualquer IA avisa e sugere outro caminho (motivo, 2 opções, recomendação) quando achar que o jogo fica melhor; muda só com o "ok" do dono e registro em DECISOES.
- **Testador único (dono) aceito** em todos os portões, registrado como "SÓ DONO" (Portão 3: "CONCLUÍDO — SÓ DONO", com aviso do risco de clareza). Jogadores de fora seguem como o ideal (3) e valem mais quando existirem.
- **Áudio em duas fases:** música durante a produção; efeitos sonoros e vozes por último (ElevenLabs ou outra ferramenta, com acesso dado pelo dono). O código toca pelo nome do evento, então trocar o arquivo não muda o código.
- **História curta** passa a fazer parte da aprovação inicial.
- **Lote-piloto de animação** antes do Portão 1 em jogo de ação (~12 quadros), porque imagem estática não prova que o controle obedece.
- **Link jogável de teste** definido na decisão técnica e entregue em todo checkpoint.
- **Novos módulos:** `MODO_JOGO_COMPLETO`, `ESCOPO_E_ORCAMENTO` (frase do jogo, pergunta do protótipo, lista de cortes, critério de descarte, orçamento por fase, tags de marco; números são proposta sem fonte) e `LANCAMENTO_E_RETENCAO`.
- **Templates:** novo `BIBLIA_VISUAL.md`; `ESTADO_ATUAL` com **commit-base** (um arquivo não contém o hash do commit que o grava), estágios mapeados aos portões e limite de ~40 linhas; `DECISOES` com DEC-001 (autorização de push na branch de trabalho, proposta); `TESTES` com coluna de notas esclarecida; abertura de sessão mais barata (ESTADO obrigatório, resto sob demanda).
- **Consistência:** agentes em paralelo padrão 2–3 (a 4.0 dizia 3–4 antes de ajustar aos planos iniciais); clareza "~30 s o objetivo, ~3 min os controles"; `GAME_FEEL` sem conflito com a regra de não desenhar por código; execução no modelo escolhido pelo dono tratada como exceção explícita; `FONTES` com URLs.
- **Não comprovado:** nenhum jogo rodou ainda com a V4.x. Claims sobre leitura de AGENTS.md pelo Claude Code seguem de fonte secundária. Tetos de orçamento não têm fonte.
- Commit/PR: PR #2 (commit de merge 4c0fc93).

## [4.0] — 2026-11-13 (publicada na `main` via PR #1, commit de merge e1c77f7)

**Motivo:** revisão crítica da V3.1 (duas rodadas de análise do Fable + conferência do Claude), pesquisa de repositórios e práticas públicas (ver `modulos/FONTES.md`) e pedidos do dono. A V3.1 tinha 33 KB, era repetitiva, centrada no Codex, com ordem que gastava arte antes de provar diversão, regra de Canvas inconsistente com Phaser, e sem as peças do fluxo atual.

- **Núcleo curto** `PROMPT_MESTRE.md` (nome estável, versão só no cabeçalho) + **módulos sob demanda** em `modulos/`. Entrada única: sempre a seção 1.
- **Pacote de Aprovação Visual (Portão V):** antes de gerar os assets finais, o mínimo de imagens-conceito (tela inicial com animação leve planejada, personagem, rival, cenário/mapa, HUD), uma por vez, aprovadas pelo dono. Produção completa de sprites só após os Portões V e 1. Tela inicial animada é parte do vertical slice.
- **Regra de sprites confirmada pelo dono e endurecida:** proibido desenhar personagens/cenários por código, **inclusive como placeholder**; placeholder = imagem-conceito aprovada estática. Engines que usam Canvas/WebGL só como renderizador (Phaser, PixiJS, Godot web) são permitidas; animar imagens aprovadas é permitido.
- **Contrato de Evidência** único (EXECUTADO / EXECUTADO (EMULADO) / SÓ LIDO / NÃO VERIFICADO), aplicado ao relatório de entrega; a nota da IA sobre o próprio trabalho é hipótese.
- **Nova ordem com portões:** conceito → decisão técnica → Portão V → Portão 1 (prova do core loop) → GDD → produção de assets → Portão 2 (vertical slice) → QA/playtest → Portão 3 (concluído).
- **Qualidade operável:** Portões V e 1 = 3 perguntas sim/não ao dono; Portões 2 e 3 = scorecard de 8 dimensões com nota do dono, âncoras (6/8/10), média ≥ 8 e nenhum < 6; jogadores entram como achados observados; modo "SÓ DONO". Limiares são ponto de partida.
- **Smoke test** em navegador headless para jogos web (rótulo EMULADO) e números iniciais de desempenho (≥ 55 FPS, carga ≤ 5 s).
- **Comunicação Claude↔Codex:** `AGENTS.md` canônico e autossuficiente + `CLAUDE.md` fino (`@AGENTS.md`); ordem de serviço; fila `docs/TAREFAS.md`; escritor único dos arquivos compartilhados; branches por IA (ou o nome imposto pela ferramenta); integrador padrão = dono.
- **Templates novos** em `MODELO_PROJETO/docs`: `TAREFAS`, `GDD`, `MANIFESTO_ASSETS`, `TESTES`, `handoff/T-000-exemplo`.
- **Níveis de modelo** (criativo × execução) e **paralelismo** (ajustado aos planos iniciais do dono: 2–3 agentes por padrão, teto de custo, integrador único). Codex: o dono usa o modelo mais forte do plano.
- **Assets:** nomes estáveis, proveniência por asset, estimativa de custo antes de gerar em lote, lotes reprovados registrados.
- Módulos novos: pacote de aprovação visual, playtest e qualidade, comunicação, arte/pixel art mobile, áudio, game feel (pontos de partida), vídeo/trailer, fontes. Comercial e skills externas movidos do texto antigo; skills externas atualizadas (79 skills, mapa para Phaser).
- Neutro quanto ao agente ("prompt de execução para o agente de código"). Corrigidos "V3.0" no README, `ESTADO_ATUAL.md` do modelo e exemplo do REGISTRO.
- Compatibilidade: V3.1 e V3.0 **preservadas** na raiz como histórico.
- **Não comprovado:** nenhum jogo rodou ainda com a V4.0.
- Commit/PR: PR #1 (commit de merge e1c77f7).

## [3.1] — 2026-11-10

- Adicionada como referência técnica pública, opcional e não automática, a biblioteca Awesome GameDev Agent Skills.
- Regra de consulta seletiva das skills; leitura pela web não equivale a instalação.
- Reforçadas verificações de documentação oficial, licenças, permissões e execução de ferramentas externas.

## [3.0] — 2026-11-10

- Publicado o Prompt Mestre Universal V3.0 como referência canônica.
- Fluxo Modo A (descobrir e preparar) e Modo B (executar).
- Protocolo de continuidade ChatGPT ↔ Claude ↔ Codex.
- Adicionados `AGENTS.md`, `CLAUDE.md` e `MODELO_PROJETO/`.
- Separação: metodologia aqui; código e estado de cada jogo em seu repositório.

## Como registrar futuras atualizações

Para cada versão, anote data, mudança, justificativa, impacto/compatibilidade, arquivos e commit/PR. Não atualize a referência canônica com sugestão não validada. Com outro agente trabalhando, proponha por branch e PR.
