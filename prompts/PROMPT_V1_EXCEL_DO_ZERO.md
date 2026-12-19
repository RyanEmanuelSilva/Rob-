# V1 — "Excel do Zero": prompts para o Claude Code

> Nome de trabalho, marca provisória. Nada vai ao ar sem aprovação do Ryan.

Cole no Claude Code o **prompt mestre** (seção 1) para gerar o vídeo do zero.
Para ajustes, use os **comandos curtos** (seção 2).
A seção 3 traz prompts para IA de vídeo, para quando houver crédito e você quiser uma pessoa real filmada.

---

## 1. Prompt mestre (copie e cole inteiro)

```
Crie um anúncio vertical 1080x1920, 30 fps, ~31 s, para pais, do curso "Excel do Zero"
(nome provisório). Estilo: comercial cinematográfico 3D realista, noturno, sem desenhos
infantis e sem emojis. Renderize com three.js em Chromium headless (Playwright), quadro a
quadro e de forma determinística, e monte com ffmpeg. Use só recursos gratuitos com licença
comercial: HDRI CC0 (@pmndrs/assets, "night"), texturas procedurais e música/efeitos
sintetizados por você. Narração: ElevenLabs, voz feminina natural (Sarah), modelo
eleven_multilingual_v2, com timestamps para sincronizar legendas e animações.

PLANO-SEQUÊNCIA (de fora para dentro):
0–3,4 s  EXTERIOR À NOITE: fachada de tijolos, janela grande iluminada por dentro, arandela
         quente, arbustos. A câmera avança devagar até a janela. Dentro se vê uma pessoa de
         costas numa mesa com abajur. Título: "Do primeiro clique ao projeto final".
3,4–8,7  A câmera atravessa a janela e passa por trás da pessoa (sentada, de costas, moletom,
         cadeira de escritório, sem rosto e sem idade). A mão abre a tampa do notebook,
         a tela acende e ilumina o quarto. Gráfico na tela: trilha de 10 círculos numerados
         acendendo um a um ("Primeiro clique" → "Projeto final"), com "tic" a cada passo.
8,7–13,3 Por cima do ombro: na tela, o cursor vai até "Planilha nova", clique duplo, a
         planilha abre e começa a digitação (sons de tecla). Título: "Começa antes do Excel".
13,3–14,5 A câmera passa pelo ombro e MERGULHA na tela (flash suave + impacto grave).
14,5–19  DENTRO DA TELA: mundo escuro verde, a grade da planilha vira chão. Células sobem
         em 3D (Item/Valor), a barra fx digita =SOMA(B2:B6), a coluna acende, "Total 93,40"
         sobe; depois =MÉDIA → "Média 18,68"; barras 3D do gráfico crescem com valores.
19–22,4  Dois painéis entram: "Na escola: Notas do bimestre" e "No trabalho: Orçamento do mês".
22,4–26,8 Painel "Projeto final: Gastos da semana" se monta (tabela, total, média, gráfico)
         e ganha selo de concluído.
26,8–31,3 A câmera sai da tela de volta ao quarto e o fundo desfoca. Cartão final: logo
         provisória "Excel do Zero", "10 módulos, na ordem certa. Do primeiro clique ao
         projeto final." e botão "Saiba mais" pulsando.

NARRAÇÃO (uma linha por cena):
1 "Do primeiro clique ao projeto final."
2 "Dez módulos, na ordem certa, para seu filho aprender Excel do zero."
3 "Começa antes do Excel, com os primeiros passos no computador."
4 "Depois vêm células, tabelas, fórmulas como SOMA e MÉDIA, e gráficos."
5 "Uma ferramenta usada na escola e no trabalho."
6 "E no fim, um projeto prático, feito do começo ao fim."
7 "Veja como funciona. Toque em Saiba mais."

VISUAL E PÓS: tone mapping ACES, oclusão de ambiente (GTAO), profundidade de campo com foco
na tela, bloom leve, grão de filme, vinheta, sombras em teal e leve balanço de câmera na mão.
Luz prática do abajur (quente), luz da tela (fria) e luar azul pela janela.

TEXTOS: título animado palavra por palavra, palavras-chave em verde-menta sublinhadas.
Legendas brancas em caixa escura, no máximo 2 linhas, cortadas por frase. Deixe livres
~250 px no topo e 340 px embaixo. "Exemplo ilustrativo" em toda tela de planilha.

ÁUDIO: trilha original (ambiente noturno + piano → riser e impacto no mergulho → pulso com
batida dentro da tela → acorde final), música abaixada sob a voz (sidechain), mix em
-14 LUFS / -1,5 dBTP.

REGRAS (obrigatórias): fala com os pais; sem atributo pessoal da criança, sem idade, sem
antes/depois, sem resultado garantido, sem bônus/certificado/promoção, sem depoimento ou
números de resultado, sem preço (só se o Ryan aprovar R$ 29,90), não mostrar o curso como
pronto, nada de música de terceiros. Marque texto novo com [APROVAR].

ENTREGA: gere quadros de teste (contact sheet) antes do render final e revise
enquadramento, brilho e legibilidade. Depois renderize em paralelo, junte com a trilha e
comprima para ≤ 30 MB (H.264, ~7 Mbps). Salve como V1_excel_do_zero_PRO.mp4.
```

---

## 2. Comandos curtos para ajustes

- `No V1 PRO, deixe a câmera do exterior 2 segundos mais longa antes de entrar na janela.`
- `No V1 PRO, troque o gancho por: "Seu filho quer começar no Excel? O curso começa antes dele." [APROVAR]`
- `No V1 PRO, a pessoa deve usar moletom [cor] e cabelo [comprido/curto]. Re-renderize só as cenas 1 a 3.`
- `No V1 PRO, aumente a velocidade do mergulho na tela e coloque um efeito de zoom com desfoque radial.`
- `No V1 PRO, troque os dados da planilha por "Notas do bimestre" no projeto final.`
- `No V1 PRO, adicione na cena final "A partir de R$ 29,90". [APROVAR PREÇO]`
- `No V1 PRO, use a cor da marca #XXXXXX no lugar do verde e a logo que vou anexar.`
- `Gere uma versão de 15 s do V1 PRO: só o gancho, o mergulho na tela, o projeto final e o CTA.`
- `Exporte o V1 PRO também em 1080x1080 (feed) e 1920x1080 (YouTube).`
- `Troque a narração do V1 PRO por este áudio gravado pela equipe: <arquivo>.`

---

## 3. Opcional: pessoa real com IA de vídeo (quando houver crédito)

Use em Runway, Kling, Veo ou similar. Gere em 9:16, 5–8 s, e mande os clipes para o
Claude Code combinar com as cenas de tela em 3D.

**Cena A — exterior**
```
Cinematic night exterior of a cozy brick house, slow dolly-in toward a large warm-lit window.
Inside, a person seen from behind sits at a wooden desk with a small black desk lamp,
a closed laptop and a plant. Cool blue moonlight on the facade, warm wall sconce,
shallow depth of field, 35mm, photorealistic, subtle film grain. No text. Vertical 9:16.
```

**Cena B — notebook abrindo**
```
Over-the-shoulder shot from behind a person in a dark grey hoodie sitting at a desk at
night. Their hand opens a silver laptop, the screen lights up and softly illuminates the
room. Warm desk lamp on the left, cool screen glow, face not visible, slow push-in,
photorealistic, shallow depth of field. No logos, no text on screen. Vertical 9:16.
```

**Cena C — digitando**
```
Close over-the-shoulder shot of hands typing on a silver laptop keyboard at night,
spreadsheet-like grid glowing on the screen (blurred, unreadable), slow push toward the
screen until it fills the frame. Photorealistic, cinematic lighting. Vertical 9:16.
```

Cuidados: não mostrar o rosto nem sugerir idade, nenhuma logo da Microsoft na tela, e
conferir os termos de uso comercial da ferramenta usada.
