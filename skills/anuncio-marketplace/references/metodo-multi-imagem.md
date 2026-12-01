# Método multi-imagem (GPT Image 2)

Como escrever o prompt do carrossel. Um prompt, um disparo, N imagens separadas.

## Princípio

**A referência carrega a fidelidade do produto. O prompt descreve o que fazer em volta dele.**

A foto anexada já informa cor, geometria, proporção, acabamento e peças. Redescrever o produto em texto (hex do produto, medidas, materiais, listas de "não remodele isso e aquilo") é redundante e prejudica: o modelo se perde entre os parâmetros e deturpa. O prompt fica com **papéis das referências + estilo global + plano de frames**.

Com thinking mode ligado, o modelo primeiro planeja o conjunto e depois gera frame a frame, levando a identidade de um para o outro. Quando o plano não é dado, ele improvisa. Por isso o plano é sempre explícito.

## Esqueleto do prompt

```
Generate N SEPARATE square 1:1 images, one marketplace carousel slide per image. NOT a grid, NOT a collage, NOT a single sheet. Follow the frame plan exactly; do not add frames or change the order.

REFERENCE ROLES (in attachment order):
- Image 1 = [o que é]. Governs [identidade / estado / embalagem / logo].
- Image 2 = ...
Reproduce every product exactly as in its reference; never remodel any part. Products photoreal and sharp.
[Trava de proporção, se o produto for largo ou alto.]

GLOBAL STYLE (frames 2-N):
[Tipo de marca e tom. Headline: família, peso, cores com hex, palavra destacada. Fundo. Ícones. Luz: fonte única, direção, Kelvin. Pessoas, se houver. Regra de logo.]
All text in Brazilian Portuguese, VERBATIM, no substitutions, no extra words.

FRAME PLAN:

Frame 1 - Cover (overrides the global style): [regra de capa]
Frame 2 - (Image X) [layout + cena + textos entre aspas]
...
Frame N - ...
```

Antes do bloco, informar ao usuário a ordem de anexo e lembrar de ligar o thinking mode.

## Regras de construção

### Referências

- **Indexar por ordem de anexo** e dar papel explícito a cada uma: identidade, estado (aberto, fechado, basculando), embalagem, detalhe, logo.
- **Cada frame cita a referência que o governa.** "Frame 4 - (Image 2)".
- **Cerca de 4 referências é a régua** do multi-imagem, não um limite. Usar mais quando o carrossel pedir. Em saída única (uma imagem só), o modelo compõe bem até umas 10.
- **Peças soltas:** se o produto aparece fora da embalagem em vários frames, a referência das peças soltas precisa existir. Se o usuário não tiver a foto, gerar primeiro um slide só de peças soltas e usá-lo como referência dos demais. Sem isso o modelo inventa a peça.
- **Sujeira na referência:** quando a foto traz algo que não deve aparecer (tapete de corte, parede, cartela), preferir uma foto limpa. Se não houver, escrever "Use only the product; ignore the [x] in the photo".

### O texto afirma a referência

Se o prompt pede uma coisa e a foto mostra outra, o modelo escolhe um lado e deforma o produto. Só mudam enquadramento, fundo, pessoas adicionadas e texto sobreposto. Estado do produto, peças presentes e geometria têm que bater com a foto.

- Pediu "sem a tampa" numa foto com a tampa: o modelo apagou a tampa e deformou a borda do pote.
- Descreveu "gaveta aberta" numa foto com a gaveta fechada: o modelo remodelou a frente do móvel.

Quer algo diferente da foto? **Troque a referência.**

### Capa (frame 1)

Fundo branco puro #FFFFFF, sem texto, sem logo, sem selo, sem props, produto centralizado ocupando cerca de 80 a 85% do quadro, sombra de contato suave. Declarar que a capa ignora o estilo global.

O que mostrar na capa é decisão de Ângulo: produto na embalagem, produto fechado com o aberto atrás para dar escala, produto em uso (fruteira com as frutas). Sempre dentro da regra do ML.

### Proporção e layout

- **Objeto largo ou alto:** declarar o formato e travar escala uniforme no bloco de referências. "The product is a WIDE landscape object; keep the reference width-to-height ratio; scale uniformly only; if space is tight make it smaller; never stretch or squash."
- **Empilhado é o padrão seguro:** texto em faixa, produto em faixa própria. Produto largo ao lado de bloco de texto pesado é comprimido pelo modelo.
- **Lado a lado só com lista de ícones** ou coluna estreita de rótulos curtos.
- **Rótulo em coluna: 2 a 3 palavras.**
- **Props não recebem trava de proporção.** Travar a proporção de objetos de cena faz o modelo alucinar.
- **Cena coerente com o ângulo do produto:** parede, móvel e bancada precisam bater com a perspectiva da foto de referência. Se a foto é 3/4 de cima, a cena é vista de cima.

### Textos nos slides

- Texto exato entre aspas, com a palavra destacada indicada: `headline "Organiza sem esforço" (highlight "Organiza")`.
- Headline sem ponto final. Exclamação ou interrogação só quando a frase pede. Rótulos e pills sem pontuação final. Texto de apoio com pontuação normal.
- Sem travessão. Sem pontos separadores inventados.
- Preferir três itens de benefício ou três selos por slide. O quarto só entra quando é informação que o comprador precisa (ver `estruturas-slides.md`).

### Callouts e mecanismos

- Cada rótulo aponta para um alvo nomeado e fica do lado mais próximo dele. Linha curta e reta.
- Quando há peças parecidas com funções diferentes, escrever a regra de desambiguação ("the light comes from the LEFT round button, never the right one") e fechar com "Never swap".
- Micro-texto e selo minúsculo do produto (OFF/ON, INMETRO) viram gráfico vetorial desenhado no estilo do slide, nunca reprodução.
- O mecanismo precisa ser fisicamente possível. Antes de escrever a cena, checar como a peça funciona de verdade (ex.: uma alça fixa não abre, então não pode ser mostrada presa em volta de uma barra; só pendurada em gancho).

### Pessoas

Regras completas em `guardrails-imagem.md`. No plano de frames: definir idade, gênero e roupa de propósito, dizer onde estão as mãos e manter a mesma pessoa onde ela se repete.

### Logo

Entra só nos slides que o usuário indicar. Papel próprio no bloco de referências ("Image 4 = logo. Used ONLY in frames X and Y, unaltered, original proportions"). Nos demais frames, não mencionar.

## Variações de cor

No ML cada variação tem fotos próprias.

1. Gerar o carrossel inteiro na **cor protagonista**.
2. Para as outras cores, trocar a cor do produto nos slides prontos com o **Nano Banana**.
3. O **slide de cores** mostra todas as variações e se repete em todas elas. Posicionar os slides em que duas cores aparecem longe um do outro (ex.: 6 e 8), para não ficarem em sequência.

**Prompt de troca de cor (Nano Banana):** só o que muda, com hex. Sem imagem de referência e sem "keep everything else".

```
Change the bottle color to #7FB3A5. Change the text color #D98A5F to #4F8A7B.
```

Os hex saem das fotos reais do produto (amostragem de pixels), não de estimativa a olho. Nomear a cor da variação pelo que a foto mostra, para não gerar reclamação de cor diferente.

## Slide de cores (saída única)

Gerado à parte, fora da numeração do carrossel, em uma imagem só. Aqui cabem todas as fotos de variação mais o logo ou um slide pronto como referência de estilo.

- Uma referência por cor, na ordem em que aparecem no slide.
- Produtos no mesmo ângulo e no mesmo tamanho. Objeto largo: empilhar em linhas, não lado a lado.
- Rótulo com o nome de cada cor.
- Se as caixas têm muito texto fino, pedir a moldura no estilo do carrossel com espaços vazios e encaixar as fotos reais depois.

## Slide de cuidados

Nasce das avaliações (ex.: clientes que lavaram na lava-louças um produto que não suporta calor). Entra depois do slide de higienização.

- Explicar o porquê, não só proibir ("tem água dentro, por isso não suporta calor").
- Dar mais peso visual ao jeito certo de lavar do que às proibições.
- O produto aparece só em estado limpo e correto. As proibições viram ícones pequenos (ferver, esterilizar a quente, micro-ondas, lava-louças). Nunca mostrar o produto junto do perigo.
- Texto de aviso igual ao da descrição do anúncio, palavra por palavra.
- Como é slide novo em carrossel existente, extrair hex, fontes e layout dos slides já publicados e anexar um deles como referência de estilo.

## Quando a geração falha

- **Um frame saiu ruim:** regenerar só aquele frame, com o mesmo bloco de referências e de estilo, e um frame aprovado como referência extra.
- **Frames com pessoa + mudança de estado do produto** são os que mais falham. Avisar no "onde conferir primeiro".
- **O modelo agrupou tudo em grade ou embolou o conjunto:** avisar o usuário e deixar a decisão com ele. Não dividir em lotes por iniciativa própria.
- **Elementos frágeis** (selo INMETRO, texto impresso da embalagem, fileira de ícones, cotas): retoque pontual no final, não recriação.

## Edição pontual

Uma edição por slide, no máximo. Anexar o slide a corrigir e, se o ajuste envolver o produto, a foto real dele.

```
Image 1 = the slide to edit. Image 2 = the exact product.
Edit ONLY the bottom-right inset card and its caption: [o que entra no lugar].
Caption, VERBATIM: "..."
```

Dizer só o que muda. Listar tudo o que deve ser mantido faz o modelo mexer justamente nisso.

## Checklist do prompt

- [ ] Insumos completos e mapa de slides validado?
- [ ] Um disparo único, frames numerados em sequência, N igual ao pedido?
- [ ] Cada referência com papel e cada frame com sua referência?
- [ ] Nenhuma redescrição do produto além do que desambigua peças?
- [ ] Nenhum texto contradiz a referência?
- [ ] Capa branca, sem nada?
- [ ] Proporção travada para objeto largo ou alto, layout empilhado?
- [ ] Textos VERBATIM, sem travessão?
- [ ] Logo só nos frames combinados?
- [ ] Pessoas com idade, gênero, roupa e mãos definidos?
- [ ] Cena fisicamente possível e coerente com o ângulo da foto?
- [ ] Guardrails de `guardrails-imagem.md` aplicados (tipografia, anti-Canva, anti-vícios)?
