ï»¿# reel-ciencia-3d ê¢â¬â reels de ciêÂªncia "E seê¢â¬Â¦?" feitos sêÂ³ com cêÂ³digo

[![CiêÂªncia em cêÂ³digo ê¢â¬â reels E seê¢â¬Â¦? em 3D](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O reel-ciencia-3d êÂ© um kit com uma skill para o Claude Code: transforma uma pergunta como "E se a Terra nêÂ£o tivesse inclinaêÂ§êÂ£o?" num vêÂ­deo vertical de cerca de 60 segundos para Reels, Shorts e TikTok. Serve para professor, divulgador e criador que quer vêÂ­deo de ciêÂªncia sem errar nêÂºmero. Tudo êÂ© feito com cêÂ³digo (HyperFrames para o vêÂ­deo, Three.js para o 3D), cada nêÂºmero aparece com a fonte, a voz êÂ© gerada no seu computador e o reel volta ao comeêÂ§o sem emenda. VocêÂª precisa de Node.js, ffmpeg e do Claude Code.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## Como êÂ©

Uma pergunta "E seê¢â¬Â¦?" vira um reel vertical de ~60 s: mundo 3D (Three.js) dentro do HyperFrames, cada nêÂºmero com a fonte na tela, voz gerada no seu computador presa êÂ  palavra, mêÂºsica feita em cêÂ³digo e o êÂºltimo quadro igual ao primeiro (o reel volta ao comeêÂ§o sem emenda). Nenhuma imagem ou vêÂ­deo desenhado por IA. Render grêÂ¡tis, no seu computador.

**Por que cêÂ³digo e nêÂ£o IA de vêÂ­deo:** ciêÂªncia pede nêÂºmero exato. Um modelo de vêÂ­deo erra rêÂ³tulo, muda o grêÂ¡fico de uma cena para a outra e cada conserto custa crêÂ©dito. Com cêÂ³digo, o nêÂºmero na tela êÂ© o que vocêÂª digitou, o visual êÂ© o mesmo em todo reel, e um erro se conserta numa linha, com render de novo de graêÂ§a.

## O que vem no kit

| Pasta | O quêÂª |
|---|---|
| `SKILL.md` | A skill para Claude Code / Codex: o processo de 14 passos e as peêÂ§as do motor |
| `STYLE.md` | O visual ARCKHÉ dos reels (cores, fontes, lugar de cada coisa, movimento, som, proibidos) |
| `prompts/` | O cartêÂ£o de pedido (cole e troque a pergunta) e 8 decisêÂµes curtas |
| `checklists/` | Fatos êÂ· julgar os quadros (3 perguntas) êÂ· antes de publicar |
| `motor/` | `base.js` (duas aparêÂªncias, cêÂ©u, globo com continentes reais, rêÂ³tulos, legenda, cartêÂµes), `reel.css`, fontes, three.js, contornos Natural Earth |
| `ferramentas/` | `voz.py` (voz local + tempo de cada palavra), `montar.py` (relêÂ³gio do reel e legenda), `mezcla.py` (mêÂºsica em cêÂ³digo + mistura), `preparar.py`, `checar-leitura.mjs` (tempo de leitura de cada texto; o mesmo do video-codigo) |
| `exemplos/` | 3 reels completos, cada um com `fatos.md`, `roteiro.json`, `index.html`, `js/mundo.js`, voz e som prontos (renderize com `npx hyperframes render`; versêÂ£o leve dos MP4 em `guia/assets/`) |

## Os 3 exemplos

| Reel | Aparelho | O que tem de diferente |
|---|---|---|
| **E se a Terra nêÂ£o tivesse inclinaêÂ§êÂ£o?** (`exemplos/terra-sem-inclinacao`) | inclinaêÂ§êÂ£o 23,4êÂ° ê¢â â 0êÂ° + dia do ano | Porto Alegre, Manaus e a EstaêÂ§êÂ£o AntêÂ¡rtica Comandante Ferraz; globo com os continentes reais; o Sol rolando no horizonte do polo |
| **E se o Sol sumisse agora?** (`exemplos/sol-sumisse`) | cronêÂ´metro "tempo sem Sol" + temperatura | os 8 min 20 s da luz, a Terra saindo da êÂ³rbita em linha reta, a vida nas fontes hidrotermais |
| **E se a Lua sumisse?** (`exemplos/lua-sumisse`) | "sem Lua hêÂ¡" + altura da marêÂ© | marêÂ©s de SêÂ£o LuêÂ­s, corais que desovam pela Lua, o eixo da Terra |

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  = vocêÂª (o diretor) êÂ· ê°Å¸Â¤â = Claude Code êÂ· ê¢Å¡â¢ê¯Â¸Â = script

1. ê°Å¸Â§Â  Escolha a pergunta e a êÂºnica resposta que o reel tem que provar.
2. ê°Å¸Â¤â **Fatos primeiro:** `exemplos/<id>/fatos.md`, fonte por nêÂºmero. Sem fonte, fica de fora.
3. ê°Å¸Â¤âê¢â âê°Å¸Â§Â  Roteiro de 8ê¢â¬â10 batidas em escala crescente (`roteiro.json`). VocêÂª aprova.
4. ê¢Å¡â¢ê¯Â¸Â Voz: `python3 ferramentas/voz.py --projeto exemplos/<id> exemplos/<id>/roteiro.json`
5. ê¢Å¡â¢ê¯Â¸Â RelêÂ³gio e legenda: `python3 ferramentas/montar.py --projeto exemplos/<id>`
6. ê¢Å¡â¢ê¯Â¸Â MêÂºsica e mistura: `python3 ferramentas/mezcla.py --projeto exemplos/<id> --id <rid> --musica tranquila` (`<rid>` = o `"id"` do roteiro.json)
7. ê°Å¸Â¤â PêÂ¡gina e mundo 3D (`index.html`, `js/mundo.js`) a partir de um exemplo, copiados antes do passo 4: `mkdir -p exemplos/<id>/js && cp exemplos/terra-sem-inclinacao/{index.html,hyperframes.json,package.json,roteiro.json} exemplos/<id>/ && cp exemplos/terra-sem-inclinacao/js/mundo.js exemplos/<id>/js/` (nêÂ£o copie o `js/tempos.js`: ele êÂ© gerado pelo `montar.py`).
8. ê¢Å¡â¢ê¯Â¸Â `python3 ferramentas/preparar.py --projeto exemplos/<id>`
9. ê¢Å¡â¢ê¯Â¸Â `npx hyperframes check` ê¢â â 0 erros.
10. ê¢Å¡â¢ê¯Â¸Â **Tempo de leitura:** `node ferramentas/checar-leitura.mjs --project exemplos/<id> --step 0.1` (ou `preparar.py --leitura`) ê¢â â 0 = todo cartêÂ£o, fonte e dado fica na tela o tempo de ser lido (1 s + 0,3 s por palavra, mêÂ­nimo 1,5 s). Contador que muda a cada quadro (o aparelho) conta como uma peêÂ§a sêÂ³; data/mêÂªs que muda: marque o bloco com `data-leitura="contador"`. A legenda `#leg` fica de fora (êÂ© presa êÂ  voz). RêÂ³tulos 3D desenhados no WebGL nêÂ£o sêÂ£o lidos ê¢â¬â exponha `window.TEXTOS(t)` se quiser conferi-los. Precisa do Playwright: `bash ~/projetos/video-codigo/scripts/preparar-entorno.sh` (instala em `~/.cache`, sem sudo) ou `VIDEO_NODE_MODULES=/pasta/node_modules`.
11. ê°Å¸Â¤â Uma imagem parada por cena: `npx hyperframes snapshot --at <tempos> --no-end -o stills`
12. ê°Å¸Â§Â  Julgue com as 3 perguntas (`checklists/julgar-quadros.md`); peêÂ§a **uma mudanêÂ§a por vez**.
13. ê¢Å¡â¢ê¯Â¸Â Render: `npx hyperframes render --output renders/<id>.mp4` (~5 min para 65 s).
14. ê°Å¸Â¤â+ê°Å¸Â§Â  Julgue o MP4 de verdade e passe o `checklists/antes-de-publicar.md`.

## Instalar

```bash
git clone https://github.com/linnoff88-dev/reel-ciencia-3d && cd reel-ciencia-3d
bash instalar.sh            # liga a skill no Claude Code/Codex e testa o HyperFrames
```

Precisa de: Node.js 22+, ffmpeg, Python 3 com numpy (`python3 -m pip install numpy`), Claude Code (ou Codex). O HyperFrames baixa sozinho na primeira vez (`npx hyperframes doctor` diz o que falta).
Voz local (opcional): o `voz.py` usa o Chatterbox (gera a fala a partir de ~15 s da sua voz) e o Whisper (marca o tempo de cada palavra), do [ARCKHÉvox](https://github.com/linnoff88-dev/ARCKHÉvox). VariêÂ¡veis: `ARCKHÉVOX_DIR` (pasta do ARCKHÉvox), `CHATTERBOX_PYTHON` (o Python do ambiente do Chatterbox), `VC_VOZ=/caminho/sua-voz.wav`.
Sem voz local: `python3 ferramentas/montar.py --projeto exemplos/<id> --sem-voz` estima o tempo de cada palavra pelo texto, e `mezcla.py --duracao <fim>` faz sêÂ³ a mêÂºsica; o reel sai com legenda e mêÂºsica.

Para renderizar um exemplo pronto:
```bash
cd exemplos/terra-sem-inclinacao
npx hyperframes check
npx hyperframes render --output renders/teste.mp4
```

## Custos
Render: R$ 0 (no seu computador). Voz e mêÂºsica: R$ 0 (locais). Claude: o seu plano.

## LicenêÂ§as
CêÂ³digo do kit: MIT. three.js: MIT (`motor/lib/LICENSE-three.js.txt`). Contornos dos continentes: Natural Earth (domêÂ­nio pêÂºblico). Fontes Sora, Inter, JetBrains Mono, Montserrat: SIL OFL (`motor/fontes/OFL.txt`). HyperFrames (Apache 2.0) e GSAP sêÂ£o baixados pelas ferramentas.

Feito pelo ARCKHÉ ê¢â¬â conteêÂºdo aberto e gratuito em [ARCKHÉ AI](https://ARCKHÉ AI).

## Self-learning
Quando algo der errado ao usar o kit, anote a liêÂ§êÂ£o como uma linha no topo de `FALHAS.md`.

## Lessons
- AparêÂªncia E SE escura demais: usar luz prêÂ³pria (`emissive`) nos materiais; preto nêÂ£o êÂ© "planta têÂ©cnica".
- Em 9:16 a largura visêÂ­vel êÂ© pequena: globo de raio 3 com fov 36 pede cêÂ¢mera a 17ê¢â¬â20 unidades.
- TêÂ­tulo no quadro 0: `data-de="0"`; nêÂºmero puro em `data-ate` êÂ© tempo, nêÂ£o nome de frase.

---

Projeto  - ARCKHÉe