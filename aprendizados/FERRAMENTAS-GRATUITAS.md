# Ferramentas e repositórios gratuitos para criar jogos (pesquisa de 21/12/2026)

Regra: primeiro as ferramentas que já usamos (PixelLab, ElevenLabs, Higgsfield, FENAKY, ChatGPT). Só quando elas não dão conta, usar as gratuitas abaixo. Conferir a licença de cada coisa antes de pôr no jogo à venda.

## Arte e sprites (parecidos com o PixelLab)
| Ferramenta | Para quê | Grátis? | Observação |
|---|---|---|---|
| Retro Diffusion | gerar pixel art de jogo (16 a 512 px) | tem uso grátis limitado | o mais "pixel de verdade" depois do PixelLab |
| Ludo.ai | sprites em vários estilos + detector de grade de pixel | 40 créditos a cada 30 dias, uso comercial liberado | bom pra limpar imagem do ChatGPT e virar pixel nativo |
| Sprite Fusion / Mixels.ai | pixel art em tamanho exato (16/32/64) e conversão de foto | plano grátis | bom pra ícones e itens pequenos |
| Scenario | geração com estilo treinado | 50 créditos por dia | no grátis é só uso pessoal (não vender) |
| Piskel, Lospec Pixel Editor, LibreSprite | editar pixel à mão, no navegador | grátis | pra retocar o que a IA errou |
| OpenGameArt, itch.io (assets grátis), Kenney | pacotes prontos (som, sprite, UI) | grátis (ver licença CC0/CC-BY) | Kenney é CC0, o mais seguro |

## Voz (quando o ElevenLabs não tiver vaga de voz)
| Ferramenta | Observação |
|---|---|
| Chatterbox (Resemble AI, licença MIT) | clona voz com 5 s de áudio, tem português e controle de emoção; roda no computador (quando o André tiver PC) |
| F5-TTS pt-br (Hugging Face) | modelo brasileiro; licença **não comercial**, só pra teste |
| Kokoro, CosyVoice 2 | vozes abertas, boas pra narração simples |
| MiniMax Audio | tem testes grátis no site; o André já usa pro narrador |
Regra que vale sempre: voz aprovada de personagem não muda. Ferramenta nova só pra personagem novo, e com amostra aprovada pelo André.

## Sensação de jogo, mecânica e fluidez (repositórios)
| Repositório | O que ensina |
|---|---|
| github.com/deepnight/gamefeel | protótipo da palestra "Game feel": liga e desliga cada efeito (tremor, pausa no impacto, partícula) pra ver a diferença |
| github.com/gamedev-skills/awesome-gamedev-agent-skills (skill `game-feel`, Apache-2.0) | receita de "suco": tremor de tela, hit-stop, easing, esticar e achatar, recuo |
| github.com/FronkonGames/Awesome-Gamedev | lista grande de arte, design, áudio, marketing e testes |
| github.com/Correia-jpv/fucking-magictools | ferramentas grátis e abertas por categoria |
| Palestras "Juice it or lose it" e "Game Maker's Toolkit: Secrets of Game Feel" | base de feedback de ação (ver no YouTube) |

## Como usamos no Boteco e no Fiado
- Gestos de balcão (virar a garrafa, pinça da coxinha) seguem a ideia de "feedback em camadas": som + líquido + espuma + texto grande do resultado.
- A barrinha de XP enchendo no desfecho é a mesma ideia: toda recompensa precisa ser vista e ouvida.
- Próximo passo sugerido: testar a skill `game-feel` (precisa de autorização para instalar) no ARASHI VANGUARD e no Diabito.
