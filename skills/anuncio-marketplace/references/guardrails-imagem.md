# Guardrails de imagem

O que entra no bloco GLOBAL STYLE e no fim do prompt para a geração não sair genérica. Escolher o que serve ao produto; nada aqui é padrão universal de estética.

## 1. Anti-Canva

"Cara de Canva" é slide que parece template: caixa atrás do texto, faixa branca, banner, etiqueta, ícone de banco, produto recortado e colado. O anúncio tem que parecer peça de marca.

Duas saídas, escolher uma por anúncio:

**A. Fotográfico limpo** (bom para utilidade doméstica e cenas reais). O texto é composto direto sobre área limpa da foto.

```
Each image is ONE unified photograph: every element shares the same light source, shadow direction and depth of field. NOT a composite, NOT a product pasted over a background.
Text is typeset DIRECTLY onto clean negative space of the photo (wall, seamless background, blurred counter). NO text boxes, NO white bands, NO banners, NO pills, NO cards, NO shadows behind text. Generous margins, about 7% of the frame.
```

**B. Sistema gráfico de marca** (bom para bebê e brinquedo). Fundo, blobs, ícones e pills existem, mas são definidos com precisão e repetidos iguais em todos os frames: hex de cada cor, um único estilo de ícone, um único formato de pill, blobs sutis e contidos.

O que denuncia template nas duas saídas: fontes misturadas sem critério, sombras atrás de texto, gradientes berrantes, ícones de estilos diferentes, elementos decorativos sem função, excesso de selos.

## 2. Tipografia

Sempre dar família (ou "look"), peso, caixa, tracking e cores em hex. Sem isso o gerador inventa.

| Tom | Headline | Uso |
|---|---|---|
| Amigável e infantil | Rounded heavy sans (Nunito Black, Baloo, Fredoka), sentence case, tracking apertado | Bebê, brinquedo |
| Limpa e moderna | Plus Jakarta Sans ExtraBold, Inter Tight Bold, sentence case, tracking -2% | Utilidade doméstica, casa |
| Forte e técnica | Anton, Bebas Neue, UPPERCASE, tracking -1% | Ferramenta, tático |
| Elegante | Playfair Display, DM Serif Display, peso 600-700 | Beleza, decoração |

- **Headline em duas cores:** uma cor base e UMA palavra destacada na cor de acento. Indicar a palavra.
- **Texto de apoio:** sans simples, peso 400-500, cerca de 45% do tamanho da headline, cor escura da paleta (não preto puro).
- **Script manuscrita:** só para uma a três palavras de acento, nunca sozinha.
- Cores do texto saem da paleta do produto, com contraste real sobre o fundo.

## 3. Luz

Uma fonte única, com direção e temperatura, igual em todos os frames.

```
Soft natural daylight from the left, 5000K, single source, physically coherent soft shadows. NOT harsh, NOT neon, NOT oversaturated.
```

Estúdio: "soft studio softbox from the upper left, 5000-5500K, gentle contact shadow". Manhã de cozinha: "soft window light from the left, 5000K morning light".

## 4. Pessoas

- Definir **idade aproximada, gênero, roupa e ação** de cada pessoa. Sem gênero definido, o modelo decide pela cor do produto.
- Em anúncio com variação azul e rosa, distribuir de propósito (ex.: menino nos frames do produto azul, menina em um frame) para não excluir metade do público.
- Dizer onde estão as mãos e o que seguram. "All faces and hands fully visible" quando a cena permite.
- "Keep each person's identity consistent wherever the same person appears."
- Brasileiros reais: tons de pele e cabelos variados, roupa simples sem estampa nem marca.
- Expressão natural. Evitar sorriso de banco de imagem.
- Bebê e criança sempre com adulto ou em cena claramente segura (deitado em lençol, sentado em cadeirão).
- Mão de adulto demonstrando o uso (encaixando, abrindo, lavando) ajuda quem vê a imaginar o uso e costuma ser mais estável que corpo inteiro.

Negativas úteis no fim do prompt:

```
missing or extra limbs, duplicate fingers, warped hands, plastic skin, uncanny smiles
```

## 5. Contexto brasileiro

"Brazilian home" não basta. Descrever o que se vê.

- **Cozinha / café da manhã:** light oak or white laminate table, garrafa térmica de café, xícaras, manteigueira, mamão fatiado, pão de forma, azulejo neutro, janela com luz da manhã.
- **Sala de classe média:** piso de porcelanato claro ou madeira clara, tapete bege, sofá de linho neutro, plantas, parede branca, janela de correr. Sem design americano dramático.
- **Quarto de bebê:** berço branco ou madeira clara, lençol branco liso, parede clara, um quadro simples, luz de janela.
- **Banheiro / penteadeira:** bancada clara, espelho, cuba branca, torneira cromada, poucos itens.
- **Restaurante casual:** mesa de madeira, prato de arroz, feijão e frango grelhado desfocado, janela ensolarada com plantas tropicais.
- **Rua de bairro:** casas térreas e sobrados com muro baixo, portões de metal, calçada de concreto com meio-fio, fios elétricos nos postes, árvores tropicais.
- **Rural / agro:** estrada de terra clara, cerca de madeira, pasto, galpão ao longe, luz dourada.

Detalhes de cena ficam levemente desfocados e nunca competem com o produto.

## 6. Anti-vícios

**Negação inline** funciona melhor que lista no fim. Colar a negativa no atributo que o modelo tende a errar:

```
semi-translucent, slightly milky clear polypropylene exactly as in Image 1. NOT crystal-clear acrylic, NOT glass.
```

Usar sempre que o atributo tem vizinho perigoso (fosco x brilhante, translúcido x cristal, plástico x metal) ou quando o modelo já errou para aquele lado.

**Bloco final, sempre:**

```
PROHIBITED (all frames): AI-generated aesthetic, collage or pasted-product look, garbled or invented text, extra words, watermarks, floating shadows, inconsistent light direction, HDR look, plastic skin, missing or extra limbs, duplicate fingers.
```

Acrescentar ao bloco o que for específico do anúncio: elementos de template (se a saída for fotográfica), logo fora dos frames combinados, embalagem ou saco que não deve aparecer.

**Efeitos que só se bloqueiam quando não foram pedidos:** névoa, bokeh, motion blur, lens flare, vinheta, grão. Em slide informativo, bloquear todos. Em lifestyle com clima, manter os que o Ângulo pede.

## 7. Texto impresso do produto

Logos, selos e textos da embalagem vêm da referência. Pedir "printed text identical to the reference; no redrawn, invented or translated text". É o ponto mais frágil do gerador: texto lateral miúdo que quase ninguém lê não justifica regerar.

Produto com personagem licenciado: o gerador pode bloquear a reconstrução da arte. Uso descritivo do nome no texto passa; pedir para "reproduzir fielmente" a arte do personagem acende o filtro.
