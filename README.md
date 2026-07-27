# Editor de vídeo automático (skill pro Claude Code)

O Claude assiste seu bruto, corta, legenda e devolve um vertical pronto pra postar.

É o processo que eu uso na minha operação de conteúdo. Tem duas partes: a **skill**, que ensina
o Claude a cortar direito, e o **legendador**, que queima a legenda na tela.

## Instalar

**1. Baixe o repositório** (botão verde `Code` e depois `Download ZIP`), ou clone:

```bash
git clone https://github.com/bernardreacher/editor-de-video-claude.git
cd editor-de-video-claude
```

**2. Instale as skills:**

```bash
mkdir -p ~/.claude/skills
cp -r skills/editor-de-video ~/.claude/skills/
cp -r skills/gerente-de-operacao ~/.claude/skills/
```

São duas: o **editor de vídeo**, que corta e legenda, e o **gerente de operação**, que orquestra
vários agentes, decide o que roda hoje e corrige a instrução do agente que errou.

**3. Instale as ferramentas:**

```bash
brew install ffmpeg whisper-cpp node
pipx install auto-editor
```

Baixe também um modelo do whisper. O `small` já resolve bem português:

```bash
curl -L -o ggml-small.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.bin
```

**4. Prepare o legendador:**

```bash
cd legendador
npm install
```

**5. Abra o Claude Code e peça:** *"edita esse vídeo"*, apontando o arquivo.

## Como o legendador funciona

Depois que o Claude cortar, você tem um vídeo limpo. Pra queimar a legenda:

```bash
cd legendador
cp /caminho/do/seu/video.mp4 public/clip.mp4

ffmpeg -i public/clip.mp4 -ar 16000 -ac 1 audio.wav
whisper-cli -m ggml-small.bin -f audio.wav -l pt -ml 1 -sow -osrt -of clip_words

node convert.mjs
npx remotion render src/index.ts CaptionedVideo saida.mp4
```

As flags `-ml 1 -sow` são o que faz o whisper devolver **uma palavra por linha** com o tempo
exato de cada uma. Sem elas a legenda não sincroniza.

### Customizar

| O que | Onde |
|---|---|
| Fonte da legenda | coloque um `.ttf` em `legendador/public/legenda.ttf` |
| Palavras que saem maiores | `EMPHASIS_WORDS` em `src/CaptionedVideo/Page.tsx` |
| Erros recorrentes do whisper | `CORRECOES` em `convert.mjs` |
| Imagem no split do hook | coloque `legendador/public/split-image.jpg` |

Nenhuma fonte vem no repositório porque fonte tem licença própria. Sem `legenda.ttf`,
ele cai no fallback do sistema e continua funcionando.

## Por que isso funciona

Quase todo mundo tenta cortar vídeo lendo a transcrição. Não funciona: a transcrição não mostra
erro de fala, enquadramento ruim nem queda de energia.

Essa skill obriga duas coisas. Primeira: assistir antes de cortar. Segunda, e é a que mais muda
resultado, **todo corte encosta numa pausa real de silêncio**. Cortar no meio da fala contínua
sempre deixa fragmento de palavra, e é isso que faz um corte soar amador.

## O que ela faz e o que não faz

Faz: corte de silêncio, corte semântico, legenda sincronizada, tamanho variado em número,
zoom no dado, card de imagem no canto.

Não faz: trilha, efeito sonoro, correção de cor, motion graphics. Isso ainda é trabalho humano.

## Licença

MIT. Usa, modifica e vende o serviço que quiser fazer com isso.
