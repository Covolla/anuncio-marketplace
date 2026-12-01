# Exemplo 2: correções depois da geração

Como a skill decide entre editar e regerar, com os prompts curtos que ela devolve.

## Ajuste pontual em um slide bom

O slide 5 saiu bom, mas o rótulo "Colher" está apontando para a abertura errada. É o primeiro ajuste nesse slide, então vale uma edição.

Anexar o slide e a foto real do pote:

```
Image 1 = the slide to edit. Image 2 = the exact jar lid.
Edit ONLY the two labels: "Polvilha" points to the small holes, "Colher" points to the large opening.
```

Dizer só o que muda. Listar tudo o que deve ser mantido faz o modelo mexer justamente nisso.

## Segundo ajuste no mesmo slide

Se o mesmo slide precisar de outra correção, não editar de novo: cada edição em sequência perde qualidade e granula o texto. Regerar só aquele frame com o mesmo bloco de referências e de estilo do prompt original, o trecho do frame corrigido e um slide já aprovado como referência extra de estilo.

## Troca de cor para outra variação

Exemplo com uma garrafinha gerada na cor protagonista (laranja) que ganha a variação verde. Para a variação, trocar a cor do produto nos slides prontos com o Nano Banana, sem anexar referência e sem pedir para manter o resto:

```
Change the bottle color to #7FB3A5. Change the text color #D98A5F to #4F8A7B.
```

Os hex saem de amostragem de pixels das fotos reais do produto, não de estimativa a olho.

## O modelo insiste em mudar o produto

Se depois de duas tentativas o produto continua deformado (ex.: a gaveta fechada da foto insiste em sair aberta), o problema é a referência. Trocar a foto por uma que mostre o estado pedido, em vez de reforçar a descrição em texto.
