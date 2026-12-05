# MÓDULO — Lições aprendidas (erros que não se repetem)

Pedido do dono (01/12/2026): *"com tudo que a gente vem aprendendo na criação de jogos, os erros, cria um protocolo para que, quando eu for construir outro game, ou enquanto a gente está construindo esse mesmo, nós não cometamos os mesmos erros."*

**Contexto deste processo (dono, 01/12/2026):** este é o nosso processo, feito para o jeito do dono criar: **pelo celular Android, sem computador**. Por isso:
- ele testa pelo link jogável no navegador do celular;
- recebe prompts prontos e arquivos no chat para gerar imagens no ChatGPT do celular;
- grava vozes no MiniMax;
- não roda nada localmente: os agentes em nuvem constroem, testam e publicam.

As regras universais continuam valendo. Quando o dono tiver computador, a parte que depende do celular será revista (ex.: Claude no Chrome operando o ChatGPT, extensões, ferramentas locais). O protocolo melhora a cada jogo: cada erro corrigido vira lição.

**Como usar**
- **Antes de começar** uma fase, sala, cena ou lote de arte: leia as seções que tocam a tarefa.
- **Antes de entregar** qualquer etapa ao dono: passe o **Checklist de entrega** (§12). Item que falhar volta para o construtor, não para o dono.
- **Toda reclamação nova do dono vira lição:** primeiro no `docs/LICOES_DO_DONO.md` do jogo (numerada, com data e frase do dono). Se valer para outros jogos, entra aqui por PR (§13).
- Cada lição tem a **origem** entre colchetes: o jogo e o que deu errado. Os exemplos são do PROTOCOLO ZERO (PZ, Godot 4.3, web/Android, nov–dez/2026), salvo indicação.

---

## 1. Antes de produzir: pensar primeiro

1. **Analisar se a ideia faz sentido antes de produzir.** Arma, golpe, poder e roupa têm que combinar com quem o personagem é e com a história. [PZ: chefe idoso com martelete pneumático foi absurdo; virou luta no braço.]
2. **Cânone primeiro.** Antes de qualquer arte, ter a ficha oficial de cada personagem: cabelo, roupa, arma, cores, altura e uma referência de corpo inteiro (frente/lado/costas). Toda imagem nova é conferida contra ela. [PZ: espada larga oficial × katana fina em várias cenas.]
3. **Decisão nova do dono revisa tudo o que ela toca.** Quando o dono muda algo (ex.: "a faca agora é uma espada larga"), liste todos os lugares afetados (sprites, cenas, textos, botões, alcance do golpe, efeitos) e corrija todos, não só o primeiro. [PZ: a troca faca → espada exigiu sprites, rastro, alcance, ícone do botão, cutscenes e textos.]
4. **Não pedir ao dono o que já está documentado** nem imagens que já existem: procurar antes no repositório e no acervo.

## 2. Escala e cenário (o erro mais repetido)

5. **Escala MEDIDA, nunca no olho.** Toda sala, cena e captura: medir a altura do protagonista em px e comparar com objetos conhecidos. Tabela de referência (humano 1,85 m): carro ≈ 0,8×, porta ≈ 1,1×, contêiner ≈ 1,4×, pneu ≈ 0,35×. Fundo ampliado (carro maior que o herói) se corrige no zoom/recorte **antes** de entregar. [PZ: erro de escala repetido; o dono reclamou duas vezes.]
6. **Chefes no máximo ~1,3× o protagonista**, salvo pedido do dono, e o mesmo vale nas cutscenes. [PZ: sentinela e robôs gigantes reprovados.]
7. **Ninguém flutua.** Plataforma só onde há objeto pintado com topo plano visível. Linha do chão no meio da faixa de chão visível da pintura. Conferir o pé de cada personagem e de cada objeto interativo em captura. [PZ: painel da porta solto no ar, na frente da cama.]
8. **Objeto interativo pertence ao cenário.** Painel, alavanca e armário ficam presos (parede, suporte, cabo até o que eles controlam), ao lado do que acionam, sem duplicar um que já está pintado no fundo. Ao usar, o alvo reage (luz muda, porta abre).
9. **Cenário sem vazio e sem "papel colado":** profundidade, volume, nada aparecendo do nada.
10. **Fundos sem espelhamento/caleidoscópio** e no mesmo acabamento entre salas vizinhas. Não misturar sala pintada com sala em pixel art ampliada. [PZ: teto espelhado na mina; duas salas em pixel art no meio de salas pintadas.]

## 3. Imagens geradas por IA

11. **Conferir TODA imagem antes de integrar**: arma, roupa, rosto, cabelo, NEX/mascote, escala, estilo, quantidade de armas (nunca duas espadas), direção (sprites virados para o mesmo lado). Imagem errada do dono → pedir correção **antes** de construir, para não gastar tokens à toa. [PZ: cenas do PixelLab com espada fina passaram e o dono pegou.]
12. **Ordem das ferramentas:** primeiro o que o Claude gera e confere sozinho (PixelLab, Fenaky/Muse, composição por script). O ChatGPT do dono só entra quando é preciso: em geral, o protagonista em pose nova, porque é onde as outras ferramentas erram.
13. **Edição localizada > imagem nova.** Para trocar um detalhe (ex.: a lâmina) numa cena pronta, recortar a região, editar só ela e recolar. A cena e o rosto ficam intactos. Original vira `SUPERADA_*`.
14. **Muse/Fenaky:** bom para objetos, fundos, câmeras, contêineres, cenas sem o protagonista e para repintar pixel art como pintura mantendo a composição. Ruim para folhas de golpe do protagonista (duas espadas, poses repetidas). Pode recusar referências sensíveis (personagem amarrado); use a folha neutra do personagem.
15. **Prompt para o dono gerar no ChatGPT:**
    - um prompt por vez;
    - contexto da cena em português;
    - prompt completo, pronto para colar, com formato e uso das referências;
    - lista exata dos arquivos a anexar, **enviados no chat logo abaixo do prompt**.
    O ChatGPT **não lê** imagens do GitHub nem pastas do Google Drive (testado, falhou). Não inclua a bainha nas referências quando quiser a arma desembainhada. [PZ: espada desenhada com bainha.]
16. **Folha de sprites recebida:** cortar a grade, normalizar a escala pela altura da cabeça/corpo, alinhar os pés, remover fundo sem halo, não cortar a arma. Quadro "estranho" (ex.: de costas) pode servir: de costas no meio de um giro é o meio do giro. Versão com design diferente da oficial: guardar como `ALT_..._nao_usar`.
17. **Estética única:** efeitos, luzes, feixes, poderes e objetos no mesmo acabamento do jogo. Tecnologia coerente com a época da história (cyberpunk atual ≠ fantasia/antigo). Efeito de código em pixel grosso sobre cenário pintado destoa.
74. **Varredura de coerência é etapa obrigatória, não reação ao dono.** A cada lote de imagens ou cutscenes, e antes de cada link de teste, olhar em folha (miniaturas lado a lado) e conferir:
    - quem está em cada veículo (quem pilota; nunca cabine vazia nem pessoa a mais);
    - se o fundo combina com o lugar da fase (sem marco ou torre de outra facção);
    - se o mesmo objeto (nave, torre, arma) tem o mesmo desenho em todas as cenas;
    - roupa e arma da época, escala da arma, mascote com seus traços fixos.
    Achou: corrige já com edição localizada (original vira `SUPERADA_*`) e avisa o dono numa linha. Não espera o dono achar. [PZ: cabine da nave vazia ou com um homem a mais pilotando, torre de outro bloco ao fundo do voo; o dono achou tudo jogando e disse que isso "tomou muito tempo nosso".]
75. **Conferir antes de reportar incoerência.** Comparar com TODAS as cenas do mesmo objeto e separar erro de enquadramento (de frente só aparece o cabo da espada; close mostra o cabelo maior). Falso positivo também custa tempo do dono. [PZ: de 5 "incoerências" listadas, só 1 era real.]

## 4. Personagens, arma e equipamento

18. **Equipamento conforme o cânone em qualquer entrada** (início, CONTINUAR, atalho de fase): o personagem tem exatamente o que teria naquele ponto da história.
19. **Item da história tem que ser obtido de verdade.** Se alguém diz "fica com o fuzil", o jogador pegou o fuzil antes. [PZ: armário que só abria com o robô desligado; o fuzil nunca era pego.]
20. **Personagem desligado/ausente não fala.** Se precisa falar, primeiro uma cena mostrando que ele acordou ou chegou. [PZ: o robô falava com o HUD em OFF; virou cena curta e engraçada dele acordando.]
21. **Arma guardada aparece guardada** (nas costas, na cintura) e some quando está na mão. Sacar e guardar têm animação; sacar nunca atrasa o primeiro golpe (cancelável).
22. **Todo personagem que fala tem retrato**, e cada retrato é de quem fala. [PZ: o operador de rádio usava o rosto do traidor.]
72. **Objeto de cenário inteiro.** Nada aparece cortado ou com outro objeto atravessado na frente; conferir a ordem de desenho em captura. [PZ: empilhadeira com caixas sobrepostas parecia cortada ao meio.]

## 5. História e narrativa

23. **Toda transição tem emenda:** narrador curto (voz gravada pelo dono) dizendo para onde e por quê. Nenhum salto de lugar sem contexto.
24. **Personagem novo é apresentado antes de importar.** [PZ: um aliado aparecia numa cena sem nunca ter sido mostrado entre os resgatados.]
25. **Motivo claro para cada ida.** A fala diz o quê e por quê (quem está lá, o que se ganha), não "isso aponta o próximo passo".
26. **Imagem e jogo contam a mesma coisa.** Se o minigame termina com a nave pousada, a cena seguinte não mostra a nave ainda chegando. Cenário da cutscene = lugar onde a ação acabou de acontecer. [PZ: luta no dreno, cena de desfecho ao ar livre.]
27. **Toda escolha tem os dois desfechos prontos** (cena, falas, consequência coerente e visível depois). O desfecho violento não mostra golpe nem sangue. O ramo que o robô de teste não percorre também é testado.
28. **Transições com inimigos entre chefes**, nunca de um chefe direto para outro.
29. **Tutorial dentro da história**, falado por um personagem, avançando só quando o jogador faz a ação, com o botão real destacado. Dá para pular, e não se repete depois de concluído. Todos os comandos ficam também numa página "Golpes/Como jogar" no menu de pausa.
30. **Cutscene sem fala sumindo:** conferir que o número de falas bate com o de quadros/tempos. [PZ: a última fala de um desfecho nunca aparecia por um "n": 7 com 8 falas.]
31. **Cena longa = vários enquadramentos** (zoom, plano geral, close). Nada de 13 falas sobre uma imagem parada.
65. **Fala = ação.** Se um personagem diz que vai fazer algo por um tempo (mexer num painel, hackear uma porta), ele fica lá fazendo até terminar; o "seguir o herói" fica suspenso. [PZ: o velho dizia que ia mexer no painel, mas seguia o Silas e "digitava no ar".]

## 6. Combate e chefes

32. **Combate fluido estilo jogo de luta (KOF):** antecipação, quadro de impacto, hitstop curto, recuperação curta, cancelamento entre golpes do combo.
33. **Hitbox = arte.** O alcance do golpe é medido na ponta da arma no quadro de impacto. O rastro (smear) segue a ponta da arma quadro a quadro. Conferir em captura congelada no quadro de impacto.
34. **Todo chefe tem uma brecha própria e aprendível** (janela diferente para cada um, ensinada por uma dica curta e às vezes aprendida perdendo). Nada de chefe que só apanha nem de "cansar" genérico. Medir com robô: vencer usando a brecha tem que ser bem mais rápido que só bater.
35. **Sem dano por contato** (salvo decisão explícita do dono para um chefe). Aviso legível antes de cada ataque. Tiro/laser não bloqueável, corpo a corpo bloqueável.
36. **Inimigo comum não pode ser chato:** nada de voador que marca e atira sem parar. Ondas espaçadas, nunca dois nascendo no mesmo ponto.
37. **Efeitos dos chefes realistas e na cor própria** de cada um, fiéis às folhas de poderes.
66. **Nenhum golpe prende o jogador.** Agarrão, empurrão e knockback têm fim garantido (tempo máximo); o chefe não escorrega para fora da arena nem fica por cima do jogador. Um teste automático força o golpe e confere que o jogador volta a se mover. [PZ: a broca da Perfuratriz escorregava para a frente e travava o Silas.]
67. **Aviso de impacto no acabamento do jogo.** Nada de círculo ou anel desenhado no chão. Natural (pedra, entulho) = sombra que cresce + poeira caindo; tecnológico (míssil, drone) = feixe de mira fino + linha de luz que pisca mais rápido. [PZ: anéis laranja "arcaicos" no chão.]
68. **Animação sem cara de boneco.** Quadros suficientes por ação, antecipação, peso, transição suave entre estados, pés que não escorregam. Parte rígida girando não conta como animação. Conferir em sequência de quadros ou vídeo, nunca num print parado. [PZ: Baltazar na mina e no Refúgio.]

## 7. Furtividade (quando houver)

38. Esconderijos de verdade: o herói fica atrás do contêiner, e o guarda passa na frente.
39. Câmeras e guardas têm ciclo previsível (giram de volta, desligam) que dá para aprender.
40. A regra é única e coerente: **descoberto = reinicia a seção com os inimigos de volta**. Trecho de luta obrigatória dentro da fase furtiva tem que ser avisado e não pode ficar sob câmera ativa. [PZ: ser visto recarregava a sala sem inimigos e liberava a saída.]
41. Cones de visão legíveis no celular (volumétricos, não triângulo chapado).

## 8. Minigames

42. Explicação antes (por que estamos aqui: "o espaço aéreo detecta objeto desconhecido") e menu "Como jogar".
43. Botão de tiro, nada de tiro automático, se o dono pedir controle. Ondas menores e espaçadas. Anti-trava (dica após erros).
44. Fim do minigame coerente com a cena seguinte (ver lição 26).
69. **Erro tem consequência clara.** Em minigame de pilotagem: bater em obstáculo = explode e recomeça; tiro tira casco numa barra visível, com alarme de casco crítico. [PZ: pedido do dono na fase da nave.]

## 9. Celular (Android/navegador)

45. Pré-carregar texturas, músicas e sons **antes** da fase, nunca no meio da luta.
46. Poucos desenhos por quadro, atlas, webp. Medir as chamadas de desenho por cena. Dívida acima do limite fica registrada em `DIVIDAS.md`.
47. Controles de toque pequenos e com acabamento, dois por canto inferior, centro limpo. O ícone do botão muda com a arma equipada.
48. Música abaixa sob a narração. Nada de som estridente.
49. Vídeo no jogo web pesa (Godot web: só Ogg Theora). Vídeo só nos momentos-chave; o resto é imagem + câmera + voz.
50. **Agente em nuvem não sente o jogo no aparelho.** Toda entrega diz o que só o dono pode confirmar (sensação, som, FPS reais).
70. **Nenhum placeholder chega ao dono.** Textura faltando (quadrado azul, preto ou xadrez) é falha. Um teste automático falha se algum placeholder for desenhado, e a conferência é feita no build exportado (web), não só no editor. [PZ: os tanques e o núcleo da Perfuratriz V3 apareceram como retângulos azuis no celular.]
71. **Abertura do estúdio na web:** "toque para começar" antes do vídeo do logo (o navegador só libera som e tela cheia depois de um toque). Vídeo do logo renderizado por script a partir da arte oficial (IA de vídeo deforma letras). Godot web só toca Ogg Theora; manter 16:9 sem esticar em tela larga. Usar ® só com registro concedido; sem registro, ™.
73. **Nada genérico: interface, menus, ícones, controles de toque, tilesets e assets nascem com a cara do jogo.** Antes de desenhar por código ou usar pacote pronto, criar a peça na estética do jogo (materiais, cores, acento, época) com a ferramenta de imagem disponível: PixelLab, ChatGPT (prompt do dono), FENAKY, Higgsfield. Kit de interface pintado (botões em 3 estados, painel, controle deslizante, divisória) aplicado em 9-slice; toque em Start com animação no estilo do jogo. Desenho por código só como reserva. [PZ: o dono achou o menu e os botões "genéricos" e pediu cara de jogo profissional em todas as telas.]

## 10. Agentes, Git e máquina

51. **Construtor ≠ revisor.** Um agente revisor independente percorrendo o jogo inteiro acha o que os testes não acham (34 itens numa passada no PZ).
52. **Nunca `git stash` com worktrees:** o stash é compartilhado entre todos os worktrees. Um worktree por agente, branch própria; só o coordenador junta na branch de desenvolvimento, depois de olhar as capturas.
53. **Nunca `pkill -f <engine>`** com vários agentes: mata os testes dos outros. Matar só os próprios PIDs.
54. **Máquina pequena (2 CPUs):** um processo da engine por vez por agente, com `nice`. Processos em segundo plano podem ser mortos (rc 143/144): rodar de novo em sequência.
55. **Testes regravam capturas** (`revisao/*`): descartar essas mudanças antes do merge (`git checkout -- revisao`), salvo quando são o objetivo.
56. **O robô de teste esconde bugs do jogador real.** Atalhos do teste (`auto_interact`, teleporte, matar inimigo à força) mascaram travas. Cada mecânica nova ganha um teste que usa os mesmos comandos do jogador. [PZ: armário que o jogador não abria passava no teste da história.]
57. **Godot:** worktree novo precisa de dois passes de `--import`, e `class_name` novo exige reimport. O hitstop zera `Engine.time_scale`, então teste que muda a escala reaplica a cada quadro.
58. **Limite de uso da conta:** agente que parar por limite é retomado (mensagem ao mesmo agente) depois do reset, não recriado. O trabalho salvo continua.
59. **Rodapé de commit e sessão** conforme o pedido da sessão. Commits pequenos, um por tarefa.

## 11. Comunicação com o dono

60. **Não gastar o tempo do dono:** erro visível nas próprias capturas é corrigido antes de entregar.
61. Respostas curtas, em PT-BR, sem jargão. Dizer o que foi testado e o que **não** foi.
62. Falas novas sempre como **PROPOSTA** até o dono aprovar. Decisão tomada pelo coordenador no lugar do dono é dita na entrega ("decidi X porque Y; se preferir outro jeito, me diga").
63. Pedido do dono é direção, não trilho: se o caminho não funciona, buscar outro e avisar.
64. Avisar quando um conector/ferramenta ajudaria (com o cartão de conectar no chat) e quando créditos de ferramenta paga estiverem acabando.

## 12. Checklist de entrega (copiar na tarefa)

```
[ ] Escala medida em captura (herói × objetos conhecidos; chefe ≤ 1,3×)
[ ] Ninguém e nada flutuando; objetos interativos presos e reagindo
[ ] Toda imagem com o herói conferida (arma oficial, roupa, rosto, direção, 1 arma só)
[ ] Estética única (efeitos e objetos no acabamento do jogo; tecnologia da época)
[ ] Nada genérico: menus, botões, ícones, controles e tilesets com a cara do jogo (arte própria, não placa de código nem pacote pronto)
[ ] Emenda de narrador em cada transição; motivo claro; personagem apresentado antes
[ ] Varredura de coerência feita em folha (veículo com quem pilota, fundo do lugar certo, mesmo objeto igual em todas as cenas); achados corrigidos e avisados
[ ] Imagem e jogo contam a mesma coisa (cena seguinte coerente com o fim da anterior)
[ ] Escolhas com os dois desfechos testados; desfecho violento sem sangue
[ ] Todo falante com retrato próprio; falas = quadros
[ ] Ninguém fala desligado/ausente; itens da história obtidos de verdade
[ ] Chefe com brecha própria (medida); sem dano por contato; inimigos não chatos
[ ] Hitbox e rastro batem com a arma no quadro de impacto
[ ] Nenhum golpe prende o jogador (teste que força o golpe)
[ ] Fala = ação (quem diz que faz algo, faz na tela até acabar)
[ ] Avisos de impacto e animações no acabamento do jogo (animação conferida em sequência)
[ ] Celular: pré-carregamento, draw calls medidas, controles limpos
[ ] Nenhum placeholder no build exportado (checagem automática)
[ ] Testes rodados de verdade (incluindo um sem atalhos do robô) + capturas OLHADAS
[ ] Relatório diz o que NÃO foi testado (aparelho, som, sensação)
```

## 13. Como manter este módulo

- O jogo mantém seu `docs/LICOES_DO_DONO.md` (modelo em `MODELO_PROJETO/docs/LICOES_DO_DONO.md`): toda reclamação do dono vira item numerado, com data e frase dele.
- Ao fim de cada marco, o coordenador sobe para cá, por PR, as lições transferíveis a outros jogos, com origem e evidência (seção 0 do `PROMPT_MESTRE.md`).
- Lição que deixou de valer não é apagada: é marcada **SUPERADA** com o motivo.
