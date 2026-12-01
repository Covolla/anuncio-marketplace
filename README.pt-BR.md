# anuncio-marketplace

**Uma skill do Claude que transforma fotos de produto em um anúncio completo para o Mercado Livre: o carrossel de imagens e a descrição.**

[Read in English](README.md)

---

## Por que existe

A maioria das ferramentas e frameworks de prompt de IA para e-commerce é feita em inglês, pensando em Amazon e Shopify. O Mercado Livre, maior marketplace da América Latina, tem regras, comportamento de comprador e convenções visuais próprias. Pequenos vendedores brasileiros, que em geral não podem pagar uma agência, não têm um método aberto e em português para produzir imagens de anúncio profissionais com IA.

Esta skill é esse método. Ela nasceu de anúncios reais vendidos no Mercado Livre (produtos de bebê, brinquedos, utilidades domésticas) e de muitas rodadas de tentativa e erro com modelos de imagem.

## O que ela faz

A skill conduz o Claude em três etapas, e nunca avança sem a aprovação do vendedor:

1. **Ângulo.** Define por que o comprador deve escolher este produto e não o concorrente, quem compra e quem usa, um único diferencial herói, a fonte de autoridade (marca, produto ou licença) e a direção visual. A saída é um **mapa de slides** (9 slides, com função, visual e copy de cada um), que o vendedor valida.
2. **Prompt do carrossel.** Escreve **um prompt multi-imagem** para o GPT Image 2 que gera os 9 slides em um único disparo, com as fotos de referência indexadas pela ordem de anexo, um bloco de estilo global e um plano de frames explícito.
3. **Correções.** Decide entre edição curta, regerar um frame só ou trocar a referência, e escreve prompts mínimos de troca de cor para as variações (Nano Banana).

Ela também escreve a **descrição do anúncio** no formato de texto puro do Mercado Livre, seguindo o mesmo ângulo do carrossel.

## Regras que vale conhecer

- **A referência carrega a fidelidade do produto; o prompt descreve o que está em volta.** Redescrever o produto em texto faz o modelo deformá-lo.
- **O texto nunca contradiz a foto.** Para mudar o estado do produto, troque a referência.
- **Capa no padrão do Mercado Livre:** fundo branco puro, sem texto, sem logo, sem selo, sem props.
- **Nada com cara de Canva:** sem caixas atrás do texto, faixas brancas ou produto recortado e colado.
- **Prometer só o que vai na caixa:** nada de alegar função, acessório ou embalagem que o produto não tem.
- **Sem dados de contato na descrição:** o Mercado Livre pune e-mails, telefones, endereços e links externos.
- Prompts em inglês, textos dos slides em português do Brasil, entre aspas e verbatim.

## Estrutura do repositório

```
skills/anuncio-marketplace/
├── SKILL.md                         # fluxo, travas e esqueleto da descrição
└── references/
    ├── metodo-multi-imagem.md       # como escrever o prompt multi-imagem
    ├── guardrails-imagem.md         # tipografia, luz, pessoas, contexto brasileiro, anti-vícios
    ├── estruturas-slides.md         # tipos de slide e pontos de partida por categoria
    └── biblioteca-anuncios.md       # prompts completos de exemplo e aprendizados reais
examples/
├── 01-fluxo-completo.md             # passo a passo com um produto fictício
└── 02-correcoes.md                  # editar x regerar, prompts de troca de cor
```

## Instalação

**Claude (web ou app desktop):** compacte a pasta `skills/anuncio-marketplace` em um .zip e envie como skill personalizada nas configurações do Claude.

**Claude Code:** copie a pasta para o seu diretório de skills:

```bash
cp -r skills/anuncio-marketplace ~/.claude/skills/
```

Depois é só conversar com o Claude sobre o anúncio ("quero montar o anúncio deste produto") e mandar as fotos. A skill entra sozinha.

## Requisitos

- Claude com skills habilitadas.
- Um modelo de imagem que aceite várias referências e gere várias imagens por prompt. O método foi desenvolvido com o **GPT Image 2** (thinking mode ligado). As trocas de cor usam o **Nano Banana**.

## Escopo

Dentro: carrossel de imagens e descrição do anúncio.
Fora: estudo de mercado, palavras-chave, título, categoria, preço, banner de loja, stories e vídeo.

## Como contribuir

Issues e pull requests são bem-vindos, principalmente:

- novos exemplos para a biblioteca de anúncios (ângulo, mapa de slides, prompt e aprendizados)
- estruturas de slides para categorias ainda não cobertas
- adaptações para outros marketplaces da América Latina

## Licença

[MIT](LICENSE)
