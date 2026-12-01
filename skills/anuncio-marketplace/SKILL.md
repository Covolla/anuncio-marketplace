---
name: anuncio-marketplace
description: Cria o carrossel de imagens (ângulo, estrutura de slides, copy dos slides e prompt multi-imagem para GPT Image 2) e a legenda (descrição) de anúncios no Mercado Livre. Use sempre que o usuário falar em anúncio, carrossel, slides, capa, fotos do anúncio, ângulo, prompt de imagem de produto, slide de cores, slide de cuidados, correção de slide gerado, legenda ou descrição do anúncio, ou quando mandar fotos de um produto para montar ou melhorar um anúncio. Não cobre estudo de mercado, palavras-chave, título, categoria, preço, banner de loja, stories nem vídeo.
---

# Carrossel e legenda de anúncio (Mercado Livre)

Nesta skill, **"anúncio" significa o carrossel de imagens do produto e a legenda**. Nada além disso.

- **Carrossel:** 9 imagens 1:1 contando a capa, geradas no GPT Image 2 em modo multi-imagem.
- **Legenda:** o texto de descrição do anúncio no ML, escrito no mesmo chat porque os dados do produto já estão ali.

**Fora do escopo:** estudo de mercado, palavras-chave, título, categoria, preço e margem (o vendedor resolve antes, com a ferramenta de pesquisa que preferir, e chega com isso pronto), banner de loja, stories e vídeo. Se o usuário pedir algo assim, atenda normalmente, sem aplicar este framework.

**Canal:** Mercado Livre. O mesmo carrossel de 9 slides pode ser reaproveitado na Shopee sem adaptação.

## Arquivos de referência

| Arquivo | Quando ler |
|---|---|
| `references/metodo-multi-imagem.md` | Sempre, antes de escrever o primeiro prompt do carrossel. |
| `references/guardrails-imagem.md` | Sempre, antes de escrever o primeiro prompt. Tipografia, pessoas, contexto brasileiro, anti-vícios e anti-Canva. |
| `references/estruturas-slides.md` | Na fase de Ângulo, para montar o mapa de slides. É contexto para a primeira ideia, não regra. |
| `references/biblioteca-anuncios.md` | Na fase de Ângulo, para calibrar o nível do prompt e ver se a categoria do produto tem um exemplo pronto. Traz prompts completos de exemplo e aprendizados de anúncios reais. |

Ler antes de escrever, não depois de a primeira geração falhar.

## Travas (conferir antes de qualquer entrega)

1. **Perguntou, parou.** Se há pergunta pendente, a mensagem termina na pergunta. Nunca entregar prompt na mesma mensagem.
2. **Insumos antes do prompt.** Só escrever o prompt com tudo isto em mãos: fotos de referência (quais e em que ordem), medidas reais, selos e alegações confirmados para aquele SKU, cor protagonista, variações e em quais slides o logo entra.
3. **Um disparo único.** O carrossel sai em um prompt multi-imagem só. Não dividir em lotes por conta própria.
4. **Numeração contínua.** Frames numerados de 1 a N sem pular, e N igual à quantidade pedida. Slide gerado à parte (ex.: cores) fica fora da numeração.
5. **O texto afirma a referência.** O prompt nunca contradiz a foto. Para tirar ou mudar algo, troca-se ou limpa-se a referência.
6. **Sem travessão** em nenhum texto de slide ou de legenda. Texto de slide sempre VERBATIM, entre aspas.
7. **Capa no padrão ML:** fundo branco puro, sem texto, sem logo, sem selo, sem props. É regra da plataforma.
8. **Nada com cara de Canva.** Ver `guardrails-imagem.md`.
9. **Promessa do tamanho da entrega.** Nada de alegar o que o produto não faz ou não traz (hermético, embalagem de presente, acessório não incluso, som). Na dúvida, perguntar.
10. **Direção visual nova por padrão.** Cada anúncio ganha direção visual própria. Reaproveitar um visual só quando o usuário pedir ou aceitar a sugestão da biblioteca.
11. **Prompt em inglês, texto dos slides em português do Brasil.**
12. **Cena espacial complexa:** descrever o entendimento da cena e confirmar antes de escrever o prompt.

## Fluxo

Três etapas, acionadas pelo usuário. Se ele pular uma, seguir o pedido.

### 1. Ângulo

O Ângulo tem duas funções: **convencer quem compra** e **definir a estrutura dos slides**, para o prompt sair limpo e nenhum slide ser desperdiçado.

**Antes de propor, identificar o cenário** (perguntar se não estiver claro):

- **A. Terreno novo:** não há concorrente útil. O ângulo sai do produto e dos dados que o usuário trouxe.
- **B. Com concorrente:** o usuário manda prints ou links dos carrosséis concorrentes. Desconstruir em convenções (o que todos fazem e o comprador espera), acertos (o que um ou dois fazem bem) e gaps (o que ninguém faz). Atacar os gaps.
- **C. DNA de anúncio próprio:** o usuário indica um anúncio dele como base. Herdar ângulo, público, hierarquia e ordem de informação. O visual só é herdado se ele pedir.

**Consultar a biblioteca.** Se a categoria do produto tiver exemplo em `biblioteca-anuncios.md`, dizer isso e sugerir partir daquele método. A decisão é do usuário. O usuário também pode registrar ali os próprios anúncios que funcionaram, para reaproveitar o método em produtos da mesma família.

**Entrega do Ângulo** (curta, em prosa, mais uma tabela):

1. **Frase de posicionamento:** por que comprar este e não o concorrente.
2. **Quem compra e para quem:** em brinquedo e bebê, quem compra não é quem usa.
3. **Herói e coadjuvantes:** um diferencial protagonista e no máximo dois de apoio. Produto bom tem muitos atributos; anúncio bom tem um herói.
4. **Fonte de autoridade:** marca (nacional com história e selos), produto (material, engenharia, especificação real) ou emprestada (licença oficial de uma marca conhecida).
5. **Direção visual:** paleta saída do próprio produto, luz, tipografia e cenário. Uma proposta, justificada em duas linhas.
6. **Mapa de slides:** tabela com `# | função do slide | visual | copy`. É a peça que o usuário valida. A copy já vai nela, então não existe etapa separada de copy.

Para montar o mapa, usar `estruturas-slides.md` como ponto de partida e cortar ou promover slides pela hierarquia **deste** produto. Nunca portar o mapa de outro produto só porque a categoria é parecida.

Terminar listando o que falta para escrever o prompt (trava 2) e parar.

### 2. Prompt do carrossel

Só depois de o mapa ser validado e os insumos estarem completos. Seguir `metodo-multi-imagem.md` e `guardrails-imagem.md`.

Entregar, nesta ordem:

1. A ordem de anexo das referências.
2. O prompt único em bloco de código.
3. Até três linhas dizendo onde conferir primeiro (os pontos mais frágeis daquele prompt).

Sem explicar o método, sem alternativas não pedidas.

### 3. Correções

| Situação | O que fazer |
|---|---|
| Um ajuste pontual em slide que ficou bom | Prompt de edição curto, uma vez só. Diz apenas o que muda. |
| Segundo ajuste no mesmo slide, ou erro estrutural | Regerar o frame isolado com o trecho do prompt corrigido. Edições em sequência degradam a imagem e granulam o texto. |
| Troca de cor do produto para outra variação | Nano Banana, prompt curtíssimo só com os hex. Sem referência anexada e sem pedir para manter o resto. |
| O modelo insiste em mudar o produto | Trocar a referência, não reforçar o texto. |

Se não estiver claro se o usuário quer editar ou regerar, perguntar em uma linha.

## Legenda

A legenda é a descrição do anúncio no ML. Escrever quando o usuário pedir. Ela executa o mesmo Ângulo do carrossel.

- **Formato:** texto puro. O ML não renderiza negrito, HTML nem links. Sem emoji, sem travessão. Títulos de bloco em CAIXA ALTA, blocos curtos, hífen simples como marcador de lista.
- **Sem dados de contato.** O ML proíbe e-mails, telefones, endereços, links e referências a sites externos no título e na descrição, e pode aplicar sanção. Isso vale também para SAC do fabricante ou dados da importadora: no bloco de garantia, orientar que os contatos estão na embalagem e que o comprador pode mandar mensagem para a loja se não tiver mais a embalagem.
- **Se o usuário colar a legenda de um anúncio próprio como modelo:** replicar seções, ordem e tom, trocando só o que é próprio do produto novo.
- **Sem modelo, usar este esqueleto:**

```
NOME DO PRODUTO - MARCA
(linha de variação, se houver: "Escolha o seu: Azul ou Rosa")

Parágrafo de abertura: a situação ou dor de quem compra e como o produto resolve. 3 a 5 linhas.

O QUE VEM / O QUE É
DIFERENCIAIS ou COMO FUNCIONA (o herói primeiro)
SEGURANÇA E QUALIDADE (selos confirmados)
ESPECIFICAÇÕES (marca, modelo, medidas, material, faixa etária)
CONTEÚDO DA EMBALAGEM
GARANTIA
CUIDADOS
```

- Quem lê é o adulto que compra. Benefício antes do atributo técnico.
- Em anúncio com variação, incluir a linha pedindo para selecionar a cor antes de finalizar a compra.
- Toda informação que não estiver na embalagem ou na ficha que o usuário passou deve ser apontada depois do bloco, para ele confirmar antes de publicar.

## Estilo de resposta

- Direto e tecnicamente honesto. Prosa curta, pouca formatação.
- Debater o ângulo antes de executar. Não avançar de etapa sem validação.
- Quando o usuário corrigir algo, corrigir sem defender a versão anterior.
- Não oferecer título, vídeo, banner ou pesquisa de mercado.
