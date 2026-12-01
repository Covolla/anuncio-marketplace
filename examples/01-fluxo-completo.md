# Exemplo 1: fluxo completo (produto fictício)

Um passo a passo de ponta a ponta com um produto inventado, para mostrar o que a skill pede e o que entrega em cada etapa. O produto, as medidas e os selos são fictícios.

**Produto:** porta-temperos giratório com 12 potes de vidro, base de bambu, tampas de inox com dosador. Cor única.

---

## Etapa 1: Ângulo

**O que o usuário manda**

> Quero montar o anúncio do porta-temperos giratório. Mandei 4 fotos: produto montado de frente, de cima, um pote solto aberto e a caixa. Os concorrentes que vi têm só foto de catálogo e um ou outro texto. Medidas: 22 cm de diâmetro, 28 cm de altura. Potes de 100 ml.

**O que a skill devolve (resumo)**

Cenário B, com concorrente: a convenção da categoria é foto de catálogo com o produto cheio de temperos coloridos; o gap é que ninguém mostra o giro resolvendo o "pote do fundo que ninguém alcança" nem a medida contra um armário real.

- **Posicionamento:** todos os temperos à mão em um giro, ocupando o espaço de uma panela.
- **Quem compra:** quem cozinha todo dia e perde tempo procurando tempero no armário.
- **Herói:** o giro de 360 graus. Coadjuvantes: dosador na tampa e vidro que mostra o que tem dentro.
- **Autoridade:** produto (vidro, inox, bambu).
- **Direção visual:** fotográfico limpo, cozinha brasileira clara, luz de manhã pela janela, headline Plus Jakarta Sans ExtraBold em verde escuro tirado do bambu.

| # | Função | Visual | Copy |
|---|---|---|---|
| 1 | Capa | Produto montado de frente, fundo branco | sem texto |
| 2 | Herói | Mão girando a base na bancada | "Todos os temperos em um giro" |
| 3 | Medidas | Cotas sobre o produto, ao lado de uma panela | "Ocupa o espaço de uma panela" |
| 4 | Antes e depois | Armário bagunçado x bancada organizada | "Chega de procurar tempero" |
| 5 | Dosador | Macro da tampa com as duas aberturas | "Polvilha ou colhe na medida" |
| 6 | Material | Pote aberto, vidro e inox em detalhe | "Vidro, inox e bambu" |
| 7 | Modos de uso | Grade com 4 ambientes | "Na bancada, no armário, na mesa" |
| 8 | Kit | 12 potes enfileirados + base | "12 potes de 100 ml" |
| 9 | Lifestyle | Pessoa cozinhando, produto em uso | "Cozinhar fica mais leve" |

**Falta para o prompt:** confirmar se os potes são vedados (para não prometer hermético), se as etiquetas vêm junto e qual foto vai como referência dos potes soltos.

## Etapa 2: Prompt

Depois de o mapa ser validado e os insumos confirmados (potes não herméticos, sem etiquetas), a skill devolve a ordem de anexo, o prompt único e onde conferir primeiro.

**Ordem de anexo:** 1 produto montado de frente, 2 produto visto de cima, 3 pote solto aberto, 4 caixa. Ligar o thinking mode.

```
Generate 9 SEPARATE square 1:1 images, one marketplace carousel slide per image. NOT a grid, NOT a collage, NOT a single sheet. Follow the frame plan exactly; do not add frames or change the order.

REFERENCE ROLES (in attachment order):
- Image 1 = the assembled spice carousel, front view. Governs product identity in every frame.
- Image 2 = the same product seen from above. Governs every top-down frame.
- Image 3 = one jar alone, lid open. Governs every frame where a jar appears loose or in macro.
- Image 4 = the retail box. Appears ONLY in frame 8.
Reproduce every product exactly as in its reference; never remodel any part. Products photoreal and sharp. Jars are empty unless a frame says otherwise.

GLOBAL STYLE (frames 2-9):
Clean modern Brazilian home brand. Each image is ONE unified photograph: every element shares the same light source, shadow direction and depth of field. NOT a composite. Text typeset DIRECTLY onto clean negative space. NO text boxes, NO white bands, NO banners, NO cards. Headline in Plus Jakarta Sans ExtraBold, sentence case, tracking -2%, deep green #2F4A3A with ONE highlighted word in warm bamboo #B8834A. Supporting text in the same family, weight 500, #3D3A36. Soft window light from the left, 5000K morning light. Brazilian kitchen: white laminate counter, neutral tiles, garrafa térmica and a fruit bowl softly out of focus. All text in Brazilian Portuguese, VERBATIM, no substitutions, no extra words.

FRAME PLAN:

Frame 1 - Cover (overrides the global style): Image 1 only, centered, filling about 85% of the frame, pure white #FFFFFF, soft contact shadow. NO text, NO logo, NO badges, NO props.

Frame 2 - (Image 1) Adult hand turning the base on the counter, subtle curved motion arrow around the base. Headline "Todos os temperos em um giro" (highlight "giro"). Below: "Giro de 360 graus para alcançar qualquer pote".

Frame 3 - (Image 1) Product beside a medium cooking pot of similar footprint. Thin dark vector dimension lines: diameter "22 cm", height "28 cm". Headline "Ocupa o espaço de uma panela" (highlight "panela").

Frame 4 - Split in two halves, same cabinet. Left: messy cabinet with loose plastic spice bags. Right: the same counter with Image 1, tidy. Headline "Chega de procurar tempero" (highlight "procurar").

Frame 5 - (Image 3) Macro of the open lid showing the two openings. Short labels with thin straight leader lines: "Polvilha" to the small holes, "Colher" to the large opening. Headline "Polvilha ou colhe na medida" (highlight "medida").

Frame 6 - (Image 3) Jar alone on bamboo surface. Three icon labels: "Vidro", "Inox", "Bambu". Headline "Vidro, inox e bambu" (highlight "bambu").

Frame 7 - (Image 1) Grid of 4 scenes, same product in each: kitchen counter, inside an open cabinet, dining table, pantry shelf. Headline "Na bancada, no armário, na mesa" (highlight "mesa"). Small caption "Sugestões de uso. Confira as medidas".

Frame 8 - (Image 2 + Image 4) The 12 jars lined up in two rows in front of the base, box behind them. Headline "12 potes de 100 ml" (highlight "12 potes").

Frame 9 - (Image 1) Brazilian woman about 35, plain white t-shirt, cooking at the stove; her hand takes a jar from the carousel. Face and hands fully visible. Headline "Cozinhar fica mais leve" (highlight "leve").

PROHIBITED (all frames): AI-generated aesthetic, collage or pasted-product look, garbled or invented text, extra words, watermarks, floating shadows, inconsistent light direction, HDR look, plastic skin, missing or extra limbs, duplicate fingers, spice labels on the jars.
```

**Onde conferir primeiro:** frame 4 (o modelo tende a misturar as duas metades), frame 5 (rótulos trocados entre as aberturas) e frame 8 (quantidade de potes).

## Etapa 3: Legenda

```
PORTA-TEMPEROS GIRATÓRIO 12 POTES DE VIDRO - BASE DE BAMBU

Sabe aquele tempero que fica no fundo do armário e você só lembra que tem quando compra outro? Com o porta-temperos giratório, todos os seus temperos ficam à vista e à mão em um giro, ocupando o espaço de uma panela na bancada.

O QUE É
Base giratória de bambu com 12 potes de vidro de 100 ml e tampas de inox com dosador.

DIFERENCIAIS
- Giro de 360 graus: alcança qualquer pote sem tirar os outros do lugar
- Tampa com duas aberturas: polvilhar ou colher
- Vidro transparente: você vê o que tem e quanto falta

ESPECIFICAÇÕES
- Diâmetro: 22 cm
- Altura: 28 cm
- Potes: 12 unidades de 100 ml
- Material: vidro, inox e bambu

CONTEÚDO DA EMBALAGEM
- 1 base giratória
- 12 potes com tampa

CUIDADOS
- Lavar os potes e tampas com água e detergente neutro
- Limpar a base de bambu com pano úmido e secar em seguida
```

**Para confirmar antes de publicar:** a garantia não estava na ficha enviada, então o bloco GARANTIA ficou de fora; os potes não são vedados, por isso a legenda não fala em conservar por mais tempo.
