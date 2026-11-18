# reel-ciencia-3d â€” reels de ciÃªncia "E seâ€¦?" feitos sÃ³ com cÃ³digo

[![CiÃªncia em cÃ³digo â€” reels E seâ€¦? em 3D](guia/assets/banner.jpg)](https://inematds.github.io/reel-ciencia-3d/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O reel-ciencia-3d Ã© um kit com uma skill para o Claude Code: transforma uma pergunta como "E se a Terra nÃ£o tivesse inclinaÃ§Ã£o?" num vÃ­deo vertical de cerca de 60 segundos para Reels, Shorts e TikTok. Serve para professor, divulgador e criador que quer vÃ­deo de ciÃªncia sem errar nÃºmero. Tudo Ã© feito com cÃ³digo (HyperFrames para o vÃ­deo, Three.js para o 3D), cada nÃºmero aparece com a fonte, a voz Ã© gerada no seu computador e o reel volta ao comeÃ§o sem emenda. VocÃª precisa de Node.js, ffmpeg e do Claude Code.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/reel-ciencia-3d/guia/**

## Como Ã©

Uma pergunta "E seâ€¦?" vira um reel vertical de ~60 s: mundo 3D (Three.js) dentro do HyperFrames, cada nÃºmero com a fonte na tela, voz gerada no seu computador presa Ã  palavra, mÃºsica feita em cÃ³digo e o Ãºltimo quadro igual ao primeiro (o reel volta ao comeÃ§o sem emenda). Nenhuma imagem ou vÃ­deo desenhado por IA. Render grÃ¡tis, no seu computador.

**Por que cÃ³digo e nÃ£o IA de vÃ­deo:** ciÃªncia pede nÃºmero exato. Um modelo de vÃ­deo erra rÃ³tulo, muda o grÃ¡fico de uma cena para a outra e cada conserto custa crÃ©dito. Com cÃ³digo, o nÃºmero na tela Ã© o que vocÃª digitou, o visual Ã© o mesmo em todo reel, e um erro se conserta numa linha, com render de novo de graÃ§a.

## O que vem no kit

| Pasta | O quÃª |
|---|---|
| `SKILL.md` | A skill para Claude Code / Codex: o processo de 14 passos e as peÃ§as do motor |
| `STYLE.md` | O visual INEMA dos reels (cores, fontes, lugar de cada coisa, movimento, som, proibidos) |
| `prompts/` | O cartÃ£o de pedido (cole e troque a pergunta) e 8 decisÃµes curtas |
| `checklists/` | Fatos Â· julgar os quadros (3 perguntas) Â· antes de publicar |
| `motor/` | `base.js` (duas aparÃªncias, cÃ©u, globo com continentes reais, rÃ³tulos, legenda, cartÃµes), `reel.css`, fontes, three.js, contornos Natural Earth |
| `ferramentas/` | `voz.py` (voz local + tempo de cada palavra), `montar.py` (relÃ³gio do reel e legenda), `mezcla.py` (mÃºsica em cÃ³digo + mistura), `preparar.py`, `checar-leitura.mjs` (tempo de leitura de cada texto; o mesmo do video-codigo) |
| `exemplos/` | 3 reels completos, cada um com `fatos.md`, `roteiro.json`, `index.html`, `js/mundo.js`, voz e som prontos (renderize com `npx hyperframes render`; versÃ£o leve dos MP4 em `guia/assets/`) |

## Os 3 exemplos

| Reel | Aparelho | O que tem de diferente |
|---|---|---|
| **E se a Terra nÃ£o tivesse inclinaÃ§Ã£o?** (`exemplos/terra-sem-inclinacao`) | inclinaÃ§Ã£o 23,4Â° â†’ 0Â° + dia do ano | Porto Alegre, Manaus e a EstaÃ§Ã£o AntÃ¡rtica Comandante Ferraz; globo com os continentes reais; o Sol rolando no horizonte do polo |
| **E se o Sol sumisse agora?** (`exemplos/sol-sumisse`) | cronÃ´metro "tempo sem Sol" + temperatura | os 8 min 20 s da luz, a Terra saindo da Ã³rbita em linha reta, a vida nas fontes hidrotermais |
| **E se a Lua sumisse?** (`exemplos/lua-sumisse`) | "sem Lua hÃ¡" + altura da marÃ© | marÃ©s de SÃ£o LuÃ­s, corais que desovam pela Lua, o eixo da Terra |

## O processo, do inÃ­cio ao fim

ðŸ§  = vocÃª (o diretor) Â· ðŸ¤– = Claude Code Â· âš™ï¸ = script

1. ðŸ§  Escolha a pergunta e a Ãºnica resposta que o reel tem que provar.
2. ðŸ¤– **Fatos primeiro:** `exemplos/<id>/fatos.md`, fonte por nÃºmero. Sem fonte, fica de fora.
3. ðŸ¤–â†’ðŸ§  Roteiro de 8â€“10 batidas em escala crescente (`roteiro.json`). VocÃª aprova.
4. âš™ï¸ Voz: `python3 ferramentas/voz.py --projeto exemplos/<id> exemplos/<id>/roteiro.json`
5. âš™ï¸ RelÃ³gio e legenda: `python3 ferramentas/montar.py --projeto exemplos/<id>`
6. âš™ï¸ MÃºsica e mistura: `python3 ferramentas/mezcla.py --projeto exemplos/<id> --id <rid> --musica tranquila` (`<rid>` = o `"id"` do roteiro.json)
7. ðŸ¤– PÃ¡gina e mundo 3D (`index.html`, `js/mundo.js`) a partir de um exemplo, copiados antes do passo 4: `mkdir -p exemplos/<id>/js && cp exemplos/terra-sem-inclinacao/{index.html,hyperframes.json,package.json,roteiro.json} exemplos/<id>/ && cp exemplos/terra-sem-inclinacao/js/mundo.js exemplos/<id>/js/` (nÃ£o copie o `js/tempos.js`: ele Ã© gerado pelo `montar.py`).
8. âš™ï¸ `python3 ferramentas/preparar.py --projeto exemplos/<id>`
9. âš™ï¸ `npx hyperframes check` â†’ 0 erros.
10. âš™ï¸ **Tempo de leitura:** `node ferramentas/checar-leitura.mjs --project exemplos/<id> --step 0.1` (ou `preparar.py --leitura`) â†’ 0 = todo cartÃ£o, fonte e dado fica na tela o tempo de ser lido (1 s + 0,3 s por palavra, mÃ­nimo 1,5 s). Contador que muda a cada quadro (o aparelho) conta como uma peÃ§a sÃ³; data/mÃªs que muda: marque o bloco com `data-leitura="contador"`. A legenda `#leg` fica de fora (Ã© presa Ã  voz). RÃ³tulos 3D desenhados no WebGL nÃ£o sÃ£o lidos â€” exponha `window.TEXTOS(t)` se quiser conferi-los. Precisa do Playwright: `bash ~/projetos/video-codigo/scripts/preparar-entorno.sh` (instala em `~/.cache`, sem sudo) ou `VIDEO_NODE_MODULES=/pasta/node_modules`.
11. ðŸ¤– Uma imagem parada por cena: `npx hyperframes snapshot --at <tempos> --no-end -o stills`
12. ðŸ§  Julgue com as 3 perguntas (`checklists/julgar-quadros.md`); peÃ§a **uma mudanÃ§a por vez**.
13. âš™ï¸ Render: `npx hyperframes render --output renders/<id>.mp4` (~5 min para 65 s).
14. ðŸ¤–+ðŸ§  Julgue o MP4 de verdade e passe o `checklists/antes-de-publicar.md`.

## Instalar

```bash
git clone https://github.com/inematds/reel-ciencia-3d && cd reel-ciencia-3d
bash instalar.sh            # liga a skill no Claude Code/Codex e testa o HyperFrames
```

Precisa de: Node.js 22+, ffmpeg, Python 3 com numpy (`python3 -m pip install numpy`), Claude Code (ou Codex). O HyperFrames baixa sozinho na primeira vez (`npx hyperframes doctor` diz o que falta).
Voz local (opcional): o `voz.py` usa o Chatterbox (gera a fala a partir de ~15 s da sua voz) e o Whisper (marca o tempo de cada palavra), do [inemavox](https://github.com/inematds/inemavox). VariÃ¡veis: `INEMAVOX_DIR` (pasta do inemavox), `CHATTERBOX_PYTHON` (o Python do ambiente do Chatterbox), `VC_VOZ=/caminho/sua-voz.wav`.
Sem voz local: `python3 ferramentas/montar.py --projeto exemplos/<id> --sem-voz` estima o tempo de cada palavra pelo texto, e `mezcla.py --duracao <fim>` faz sÃ³ a mÃºsica; o reel sai com legenda e mÃºsica.

Para renderizar um exemplo pronto:
```bash
cd exemplos/terra-sem-inclinacao
npx hyperframes check
npx hyperframes render --output renders/teste.mp4
```

## Custos
Render: R$ 0 (no seu computador). Voz e mÃºsica: R$ 0 (locais). Claude: o seu plano.

## LicenÃ§as
CÃ³digo do kit: MIT. three.js: MIT (`motor/lib/LICENSE-three.js.txt`). Contornos dos continentes: Natural Earth (domÃ­nio pÃºblico). Fontes Sora, Inter, JetBrains Mono, Montserrat: SIL OFL (`motor/fontes/OFL.txt`). HyperFrames (Apache 2.0) e GSAP sÃ£o baixados pelas ferramentas.

Feito pelo INEMA â€” conteÃºdo aberto e gratuito em [inema.club](https://inema.club).

## Self-learning
Quando algo der errado ao usar o kit, anote a liÃ§Ã£o como uma linha no topo de `FALHAS.md`.

## Lessons
- AparÃªncia E SE escura demais: usar luz prÃ³pria (`emissive`) nos materiais; preto nÃ£o Ã© "planta tÃ©cnica".
- Em 9:16 a largura visÃ­vel Ã© pequena: globo de raio 3 com fov 36 pede cÃ¢mera a 17â€“20 unidades.
- TÃ­tulo no quadro 0: `data-de="0"`; nÃºmero puro em `data-ate` Ã© tempo, nÃ£o nome de frase.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe