# Functional-Light JavaScript
# Apêndice A: Transduzindo

Transdução é uma técnica mais avançada do que as que cobrimos neste livro. Ela amplia muitos dos conceitos do [Capítulo 9](ch9.md) sobre operações em lista.

Eu não chamaria este tópico de estritamente "Functional-Light", mas sim de um bônus em cima. Apresentei como apêndice porque é bem possível que você precise pular a discussão por agora e voltar a ela quando estiver razoavelmente confortável com — e tenha certeza de que praticou! — os conceitos principais do livro.

Para ser honesto, mesmo depois de ensinar transdução várias vezes e de escrever este capítulo, ainda estou tentando fazer minha cabeça entender essa técnica por completo. Então não se sinta mal se ela te embaralhar. Marque este apêndice e volte quando estiver pronto.

Transdução significa transformar com redução.

Sei que isso pode soar como um amontoado de palavras que confunde mais do que esclarece. Mas vamos ver o quanto isso pode ser poderoso. Na verdade, acho que é uma das melhores ilustrações do que você pode fazer quando entende os princípios do Functional-Light Programming.

Como no resto deste livro, minha abordagem é primeiro explicar *por quê*, depois *como* e, por fim, resumir tudo num *o quê* simplificado e repetível. Muitas vezes é o contrário de como muita gente ensina, mas acho que você vai aprender o tópico com mais profundidade assim.

## Por quê, primeiro

Vamos começar ampliando um [cenário que vimos lá no Capítulo 3](ch3.md/#user-content-shortlongenough), testando palavras para ver se são curtas o suficiente e/ou longas o suficiente:

```js
function isLongEnough(str) {
    return str.length >= 5;
}

function isShortEnough(str) {
    return str.length <= 10;
}
```

No [Capítulo 3, usamos essas funções predicado](ch3.md/#user-content-shortlongenough) para testar uma única palavra. Depois, no Capítulo 9, aprendemos a repetir esses testes [usando operações em lista como `filter(..)`](ch9.md/#filtragem). Por exemplo:

```js
var words = [ "You", "have", "written", "something", "very",
    "interesting" ];

words
.filter( isLongEnough )
.filter( isShortEnough );
// ["written","something"]
```

Pode não ser óbvio, mas esse padrão de operações em lista separadas e adjacentes tem características nada ideais. Quando lidamos com um único array de poucos valores, tudo bem. Mas se houvesse muitos valores no array, cada `filter(..)` processando a lista separadamente poderia ficar mais lento do que gostaríamos.

Um problema de performance parecido surge quando nossos arrays são assíncronos/preguiçosos (também conhecidos como Observables), processando valores ao longo do tempo em resposta a eventos (veja o [Capítulo 10](ch10.md)). Nesse cenário, só um valor desce pelo fluxo de eventos por vez, então processar esse valor discreto com duas chamadas separadas de `filter(..)` não é lá grande coisa.

Mas o que não é óbvio é que cada método `filter(..)` produz um observable separado. O custo de bombear um valor de um observable para outro pode realmente se acumular. Isso é especialmente verdadeiro porque, nesses casos, não é incomum que milhares ou milhões de valores sejam processados; até custos de overhead pequenos assim se somam rápido.

A outra desvantagem é a legibilidade, especialmente quando precisamos repetir a mesma série de operações em várias listas (ou Observables). Por exemplo:

```js
zip(
    list1.filter( isLongEnough ).filter( isShortEnough ),
    list2.filter( isLongEnough ).filter( isShortEnough ),
    list3.filter( isLongEnough ).filter( isShortEnough )
)
```

Repetitivo, né?

Não seria melhor (tanto para legibilidade quanto para performance) se pudéssemos combinar o predicado `isLongEnough(..)` com o `isShortEnough(..)`? Você poderia fazer isso manualmente:

```js
function isCorrectLength(str) {
    return isLongEnough( str ) && isShortEnough( str );
}
```

Mas esse não é o jeito FP!

No [Capítulo 9, falamos sobre fusão](ch9.md/#fusão) — compor funções de mapeamento adjacentes. Lembre-se:

```js
words
.map(
    pipe( removeInvalidChars, upper, elide )
);
```

Infelizmente, combinar funções predicado adjacentes não funciona tão facilmente quanto combinar funções de mapeamento adjacentes. Para entender por quê, pense na "forma" da função predicado — um jeito meio acadêmico de descrever a assinatura das entradas e da saída. Ela recebe um único valor e retorna `true` ou `false`.

Se você tentasse `isShortEnough(isLongEnough(str))`, não funcionaria direito. `isLongEnough(..)` retornaria `true`/`false`, não o valor string que `isShortEnough(..)` espera. Droga.

Uma frustração parecida existe ao tentar compor duas funções redutoras adjacentes. A "forma" de um redutor é uma função que recebe dois valores como entrada e retorna um único valor combinado. A saída de um redutor como valor único não serve para a entrada de outro redutor que espera duas entradas.

Além disso, o helper `reduce(..)` recebe uma `initialValue` opcional. Às vezes ela pode ser omitida, mas às vezes precisa ser passada. Isso complica ainda mais a composição, porque uma redução pode precisar de uma `initialValue` e a outra pode parecer precisar de uma `initialValue` diferente. Como faríamos isso se só chamamos um único `reduce(..)` com algum tipo de redutor composto?

Considere uma cadeia como esta:

```js
words
.map( strUppercase )
.filter( isLongEnough )
.filter( isShortEnough )
.reduce( strConcat, "" );
// "WRITTENSOMETHING"
```

Você consegue imaginar uma composição que inclua todos estes passos: `map(strUppercase)`, `filter(isLongEnough)`, `filter(isShortEnough)`, `reduce(strConcat)`? A forma de cada operador é diferente, então eles não se compõem diretamente. Precisamos dobrar um pouco as formas deles para que se encaixem.

Tomara que essas observações tenham ilustrado por que uma composição simples no estilo de fusão não dá conta do recado. Precisamos de uma técnica mais poderosa, e a transdução é essa ferramenta.

## Como, agora

Vamos falar sobre como podemos derivar uma composição de mapeadores, predicados e/ou redutores.

Não se assuste: você não vai ter que passar por todos esses passos mentais que vamos explorar na sua própria programação. Depois que entender e souber reconhecer o problema que a transdução resolve, você vai poder simplesmente partir direto para o uso de um utilitário `transduce(..)` de uma biblioteca de FP e seguir com o resto da sua aplicação!

Vamos lá.

### Expressando map/filter como reduce

O primeiro truque que precisamos fazer é expressar nossas chamadas `filter(..)` e `map(..)` como chamadas `reduce(..)`. Lembre [como fizemos isso no Capítulo 9](ch9.md/#mapeamento-como-redução):

```js
function strUppercase(str) { return str.toUpperCase(); }
function strConcat(str1,str2) { return str1 + str2; }

function strUppercaseReducer(list,str) {
    list.push( strUppercase( str ) );
    return list;
}

function isLongEnoughReducer(list,str) {
    if (isLongEnough( str )) list.push( str );
    return list;
}

function isShortEnoughReducer(list,str) {
    if (isShortEnough( str )) list.push( str );
    return list;
}

words
.reduce( strUppercaseReducer, [] )
.reduce( isLongEnoughReducer, [] )
.reduce( isShortEnoughReducer, [] )
.reduce( strConcat, "" );
// "WRITTENSOMETHING"
```

É uma melhora decente. Agora temos quatro chamadas `reduce(..)` adjacentes em vez de uma mistura de três métodos diferentes, todos com formas diferentes. Ainda assim não podemos simplesmente `compose(..)` esses quatro redutores, porque eles aceitam dois argumentos em vez de um.

<a name="cheating"></a>

No [Capítulo 9, meio que trapaceamos](ch9.md/#user-content-reducecheating) e usamos `list.push(..)` para mutar como efeito colateral, em vez de criar um array novo inteiro para concatenar. Vamos recuar e ser um pouco mais formais por ora:

```js
function strUppercaseReducer(list,str) {
    return [ ...list, strUppercase( str ) ];
}

function isLongEnoughReducer(list,str) {
    if (isLongEnough( str )) return [ ...list, str ];
    return list;
}

function isShortEnoughReducer(list,str) {
    if (isShortEnough( str )) return [ ...list, str ];
    return list;
}
```

Mais adiante, vamos voltar a se criar um novo array (por exemplo, `[...list,str]`) para concatenar é necessário aqui ou não.

### Parametrizando os redutores

Os dois redutores de filtro são quase idênticos, só usam uma função predicado diferente. Vamos parametrizar isso para ter um utilitário que define qualquer redutor de filtro:

```js
function filterReducer(predicateFn) {
    return function reducer(list,val){
        if (predicateFn( val )) return [ ...list, val ];
        return list;
    };
}

var isLongEnoughReducer = filterReducer( isLongEnough );
var isShortEnoughReducer = filterReducer( isShortEnough );
```

Vamos fazer a mesma parametrização do `mapperFn(..)` num utilitário que produz qualquer redutor de mapeamento:

```js
function mapReducer(mapperFn) {
    return function reducer(list,val){
        return [ ...list, mapperFn( val ) ];
    };
}

var strToUppercaseReducer = mapReducer( strUppercase );
```

Nossa cadeia continua igual:

```js
words
.reduce( strUppercaseReducer, [] )
.reduce( isLongEnoughReducer, [] )
.reduce( isShortEnoughReducer, [] )
.reduce( strConcat, "" );
```

### Extraindo a lógica de combinação comum

Olhe bem de perto para as funções `mapReducer(..)` e `filterReducer(..)` acima. Você percebe a funcionalidade comum compartilhada por cada uma?

Esta parte:

```js
return [ ...list, .. ];

// or
return list;
```

Vamos definir um helper para essa lógica comum. Mas como vamos chamá-lo?

```js
function WHATSITCALLED(list,val) {
    return [ ...list, val ];
}
```

Se você examinar o que a função `WHATSITCALLED(..)` faz, ela recebe dois valores (um array e outro valor) e os "combina" criando um novo array e concatenando o valor ao final dele. De forma bem pouco criativa, poderíamos chamar isso de `listCombine(..)`:

```js
function listCombine(list,val) {
    return [ ...list, val ];
}
```

Agora vamos redefinir nossos helpers de redutor para usar `listCombine(..)`:

```js
function mapReducer(mapperFn) {
    return function reducer(list,val){
        return listCombine( list, mapperFn( val ) );
    };
}

function filterReducer(predicateFn) {
    return function reducer(list,val){
        if (predicateFn( val )) return listCombine( list, val );
        return list;
    };
}
```

Nossa cadeia continua igual (então não vamos repetir).

### Parametrizando a combinação

Nosso utilitário simples `listCombine(..)` é só uma das formas possíveis de combinar dois valores. Vamos parametrizar o uso dele para deixar os redutores mais generalizados:

```js
function mapReducer(mapperFn,combinerFn) {
    return function reducer(list,val){
        return combinerFn( list, mapperFn( val ) );
    };
}

function filterReducer(predicateFn,combinerFn) {
    return function reducer(list,val){
        if (predicateFn( val )) return combinerFn( list, val );
        return list;
    };
}
```

Para usar essa forma dos nossos helpers:

```js
var strToUppercaseReducer = mapReducer( strUppercase, listCombine );
var isLongEnoughReducer = filterReducer( isLongEnough, listCombine );
var isShortEnoughReducer = filterReducer( isShortEnough, listCombine );
```

Definir esses utilitários com dois argumentos em vez de um é menos conveniente para composição, então vamos usar nossa abordagem com `curry(..)`:

```js
var curriedMapReducer =
    curry( function mapReducer(mapperFn,combinerFn){
        return function reducer(list,val){
            return combinerFn( list, mapperFn( val ) );
        };
    } );

var curriedFilterReducer =
    curry( function filterReducer(predicateFn,combinerFn){
        return function reducer(list,val){
            if (predicateFn( val )) return combinerFn( list, val );
            return list;
        };
    } );

var strToUppercaseReducer =
    curriedMapReducer( strUppercase )( listCombine );
var isLongEnoughReducer =
    curriedFilterReducer( isLongEnough )( listCombine );
var isShortEnoughReducer =
    curriedFilterReducer( isShortEnough )( listCombine );
```

Parece um pouco mais verboso e provavelmente não parece muito útil.

Mas isso é de fato necessário para chegar ao próximo passo da nossa derivação. Lembre: nosso objetivo final aqui é conseguir `compose(..)` esses redutores. Estamos quase lá.

### Compondo as currificadas

Este passo é o mais difícil de visualizar de todos. Então leia devagar e preste bastante atenção aqui.

Vamos considerar as funções currificadas de antes, mas sem a função `listCombine(..)` ter sido passada para cada uma:

```js
var x = curriedMapReducer( strUppercase );
var y = curriedFilterReducer( isLongEnough );
var z = curriedFilterReducer( isShortEnough );
```

Pense na forma dessas três funções intermediárias, `x(..)`, `y(..)` e `z(..)`. Cada uma espera uma única função de combinação e produz um redutor com ela.

Lembre: se quiséssemos os redutores independentes de todas elas, poderíamos fazer:

```js
var upperReducer = x( listCombine );
var longEnoughReducer = y( listCombine );
var shortEnoughReducer = z( listCombine );
```

Mas o que você teria de volta se chamasse `y(z)` em vez de `y(listCombine)`? Basicamente, o que acontece ao passar `z` como o `combinerFn(..)` para a chamada `y(..)`? A função redutora retornada internamente fica mais ou menos assim:

```js
function reducer(list,val) {
    if (isLongEnough( val )) return z( list, val );
    return list;
}
```

Viu a chamada `z(..)` lá dentro? Isso deve parecer errado para você, porque a função `z(..)` deveria receber só um argumento (um `combinerFn(..)`), e não dois (`list` e `val`). As formas não batem. Assim não vai funcionar.

Vamos, em vez disso, olhar a composição `y(z(listCombine))`. Vamos decompô-la em dois passos separados:

```js
var shortEnoughReducer = z( listCombine );
var longAndShortEnoughReducer = y( shortEnoughReducer );
```

Criamos `shortEnoughReducer(..)` e depois passamos *ele* como o `combinerFn(..)` para `y(..)`, em vez de chamar `y(listCombine)`; essa nova chamada produz `longAndShortEnoughReducer(..)`. Releia isso algumas vezes até clicar.

Agora considere: como `shortEnoughReducer(..)` e `longAndShortEnoughReducer(..)` ficam internamente? Você consegue vê-las na sua mente?

```js
// shortEnoughReducer, from calling z(..):
function reducer(list,val) {
    if (isShortEnough( val )) return listCombine( list, val );
    return list;
}

// longAndShortEnoughReducer, from calling y(..):
function reducer(list,val) {
    if (isLongEnough( val )) return shortEnoughReducer( list, val );
    return list;
}
```

Você vê como `shortEnoughReducer(..)` tomou o lugar de `listCombine(..)` dentro de `longAndShortEnoughReducer(..)`? Por que isso funciona?

Porque **a forma de um `reducer(..)` e a forma de `listCombine(..)` são iguais.** Em outras palavras, um redutor pode ser usado como função de combinação para outro redutor; é assim que eles se compõem! A função `listCombine(..)` cria o primeiro redutor, e então *esse redutor* pode ser usado como função de combinação para criar o próximo redutor, e assim por diante.

Vamos testar nosso `longAndShortEnoughReducer(..)` com alguns valores diferentes:

```js
longAndShortEnoughReducer( [], "nope" );
// []

longAndShortEnoughReducer( [], "hello" );
// ["hello"]

longAndShortEnoughReducer( [], "hello world" );
// []
```

O utilitário `longAndShortEnoughReducer(..)` está filtrando tanto os valores que não são longos o suficiente quanto os que não são curtos o suficiente, e faz as duas filtragens no mesmo passo. É um redutor composto!

Pare mais um instante para absorver isso. Até hoje fico meio impressionado.

Agora, para trazer `x(..)` (o produtor do redutor de maiúsculas) para a composição:

```js
var longAndShortEnoughReducer = y( z( listCombine) );
var upperLongAndShortEnoughReducer = x( longAndShortEnoughReducer );
```

Como o nome `upperLongAndShortEnoughReducer(..)` sugere, ele faz os três passos de uma vez — um mapeamento e dois filtros! Ele fica mais ou menos assim internamente:

```js
// upperLongAndShortEnoughReducer:
function reducer(list,val) {
    return longAndShortEnoughReducer( list, strUppercase( val ) );
}
```

Uma string `val` é passada, convertida para maiúsculas por `strUppercase(..)` e então repassada para `longAndShortEnoughReducer(..)`. *Essa* função só adiciona condicionalmente essa string em maiúsculas à `list` se ela for longa o suficiente e curta o suficiente. Caso contrário, `list` permanece inalterada.

Meu cérebro levou semanas para entender plenamente as implicações desse malabarismo. Então não se preocupe se precisar parar aqui e reler algumas (dúzias de!) vezes para pegar. Sem pressa.

Agora vamos verificar:

```js
upperLongAndShortEnoughReducer( [], "nope" );
// []

upperLongAndShortEnoughReducer( [], "hello" );
// ["HELLO"]

upperLongAndShortEnoughReducer( [], "hello world" );
// []
```

Esse redutor é a composição do mapeamento e dos dois filtros! Incrível!

Vamos recapitular onde estamos até agora:

```js
var x = curriedMapReducer( strUppercase );
var y = curriedFilterReducer( isLongEnough );
var z = curriedFilterReducer( isShortEnough );

var upperLongAndShortEnoughReducer = x( y( z( listCombine ) ) );

words.reduce( upperLongAndShortEnoughReducer, [] );
// ["WRITTEN","SOMETHING"]
```

Bem legal. Mas vamos deixar ainda melhor.

`x(y(z( .. )))` é uma composição. Vamos pular os nomes intermediários de variável `x` / `y` / `z` e simplesmente expressar essa composição diretamente:

```js
var composition = compose(
    curriedMapReducer( strUppercase ),
    curriedFilterReducer( isLongEnough ),
    curriedFilterReducer( isShortEnough )
);

var upperLongAndShortEnoughReducer = composition( listCombine );

words.reduce( upperLongAndShortEnoughReducer, [] );
// ["WRITTEN","SOMETHING"]
```

Pense no fluxo dos "dados" nessa função composta:

1. `listCombine(..)` entra como a função de combinação para criar o redutor de filtro para `isShortEnough(..)`.
2. *Essa* função redutora resultante então entra como a função de combinação para criar o redutor de filtro para `isLongEnough(..)`.
3. Por fim, *essa* função redutora resultante entra como a função de combinação para criar o redutor de mapeamento para `strUppercase(..)`.

No trecho anterior, `composition(..)` é uma função composta que espera uma função de combinação para criar um redutor; `composition(..)` aqui tem um nome especial: transdutor. Fornecer a função de combinação a um transdutor produz o redutor composto:

```js
var transducer = compose(
    curriedMapReducer( strUppercase ),
    curriedFilterReducer( isLongEnough ),
    curriedFilterReducer( isShortEnough )
);

words
.reduce( transducer( listCombine ), [] );
// ["WRITTEN","SOMETHING"]
```

**NOTA:** Vale fazer uma observação sobre a ordem do `compose(..)` nos dois trechos anteriores, que pode confundir. Lembre que na nossa cadeia original de exemplo, fazemos `map(strUppercase)` e depois `filter(isLongEnough)` e, por fim, `filter(isShortEnough)`; essas operações de fato acontecem nessa ordem. Mas no [Capítulo 4](ch4.md/#user-content-generalcompose), aprendemos que `compose(..)` costuma ter o efeito de executar suas funções na ordem inversa da listagem. Então por que não precisamos inverter a ordem *aqui* para chegar ao mesmo resultado desejado? A abstração do `combinerFn(..)` de cada redutor inverte a ordem efetiva das operações por baixo dos panos. Então, contra-intuitivamente, ao compor um transdutor, você na verdade quer listá-los na ordem desejada de execução!

#### Combinação de lista: pura vs. impura

Como um aparte rápido, vamos revisitar nossa implementação da função de combinação `listCombine(..)`:

```js
function listCombine(list,val) {
    return [ ...list, val ];
}
```

Apesar de essa abordagem ser pura, ela tem consequências negativas para a performance: a cada passo da redução, criamos um array novo inteiro para anexar o valor, efetivamente jogando fora o array anterior. É muito array sendo criado e descartado, o que é ruim não só para a CPU mas também para a rotatividade de memória do GC.

Em contraste, olhe de novo para a versão de melhor performance, mas impura:

```js
function listCombine(list,val) {
    list.push( val );
    return list;
}
```

Pensando em `listCombine(..)` isoladamente, não há dúvida de que ela é impura, e isso geralmente é algo que gostaríamos de evitar. Porém, existe um contexto maior que devemos considerar.

`listCombine(..)` não é uma função com a qual interagimos de forma alguma. Não a usamos diretamente em lugar nenhum do programa; em vez disso, deixamos o processo de transdução usá-la.

Lá no [Capítulo 5](ch5.md), afirmamos que nosso objetivo com a redução de efeitos colaterais e a definição de funções puras era apenas expor funções puras ao nível da API das funções que usaremos por todo o programa. Observamos que, por baixo dos panos, dentro de uma função pura, ela pode trapacear em nome da performance o quanto quiser, contanto que não viole o contrato externo de pureza.

`listCombine(..)` é mais um detalhe interno de implementação da transdução — na verdade, muitas vezes será fornecida pela própria biblioteca de transdução para você! — do que um método de alto nível com o qual você interagiria normalmente pelo programa.

Resumindo: acho perfeitamente aceitável, e até recomendável, usar a versão impura e otimizada para performance de `listCombine(..)`. Só documente que ela é impura com um comentário no código!

### Combinação alternativa

Até agora, é isto que derivamos com a transdução:

```js
words
.reduce( transducer( listCombine ), [] )
.reduce( strConcat, "" );
// WRITTENSOMETHING
```

Nada mal, mas temos um último truque na manga com a transdução. E, sinceramente, acho que é essa parte que faz todo o esforço mental que você gastou até aqui valer a pena.

Será que conseguimos, de algum jeito, "compor" essas duas chamadas `reduce(..)` para chegar a um único `reduce(..)`? Infelizmente, não dá para simplesmente adicionar `strConcat(..)` na chamada `compose(..)`; como é um redutor e não uma função que espera uma combinação, a forma dela não serve para a composição.

Mas vamos olhar essas duas funções lado a lado:

```js
function strConcat(str1,str2) { return str1 + str2; }

function listCombine(list,val) { list.push( val ); return list; }
```

Se você semicerrar os olhos, quase consegue ver como essas duas funções são intercambiáveis. Elas operam com tipos de dados diferentes, mas conceitualmente fazem a mesma coisa: combinam dois valores em um.

Em outras palavras, `strConcat(..)` é uma função de combinação!

Isso significa que podemos usar *ela* em vez de `listCombine(..)` se nosso objetivo final for obter uma concatenação de strings em vez de uma lista:

```js
words.reduce( transducer( strConcat ), "" );
// WRITTENSOMETHING
```

Boom! Essa é a transdução para você. Não vou de fato dropar o microfone aqui, só vou colocá-lo delicadamente no chão...

## O quê, por fim

Respire fundo. Foi muita coisa para digerir.

Limpando um pouco a cabeça por um minuto, vamos voltar nossa atenção para simplesmente usar a transdução nas nossas aplicações, sem passar por todos aqueles malabarismos mentais para derivar como ela funciona.

Lembre dos helpers que definimos antes; vamos renomeá-los para ficar mais claro:

```js
var transduceMap =
    curry( function mapReducer(mapperFn,combinerFn){
        return function reducer(list,v){
            return combinerFn( list, mapperFn( v ) );
        };
    } );

var transduceFilter =
    curry( function filterReducer(predicateFn,combinerFn){
        return function reducer(list,v){
            if (predicateFn( v )) return combinerFn( list, v );
            return list;
        };
    } );
```

Lembre também que os usamos assim:

```js
var transducer = compose(
    transduceMap( strUppercase ),
    transduceFilter( isLongEnough ),
    transduceFilter( isShortEnough )
);
```

`transducer(..)` ainda precisa de uma função de combinação (como `listCombine(..)` ou `strConcat(..)`) passada para ela para produzir uma função redutora de transdução, que pode então ser usada (junto com um valor inicial) em `reduce(..)`.

Mas, para expressar todos esses passos de transdução de forma mais declarativa, vamos criar um utilitário `transduce(..)` que faz esses passos para nós:

```js
function transduce(transducer,combinerFn,initialValue,list) {
    var reducer = transducer( combinerFn );
    return list.reduce( reducer, initialValue );
}
```

Eis nosso exemplo recorrente, arrumado:

```js
var transducer = compose(
    transduceMap( strUppercase ),
    transduceFilter( isLongEnough ),
    transduceFilter( isShortEnough )
);

transduce( transducer, listCombine, [], words );
// ["WRITTEN","SOMETHING"]

transduce( transducer, strConcat, "", words );
// WRITTENSOMETHING
```

Nada mal, hein!? Viu as funções `listCombine(..)` e `strConcat(..)` usadas de forma intercambiável como funções de combinação?

### Transducers.js

Por fim, vamos ilustrar nosso exemplo recorrente usando a [biblioteca `transducers-js`](https://github.com/cognitect-labs/transducers-js):

```js
var transformer = transducers.comp(
    transducers.map( strUppercase ),
    transducers.filter( isLongEnough ),
    transducers.filter( isShortEnough )
);

transducers.transduce( transformer, listCombine, [], words );
// ["WRITTEN","SOMETHING"]

transducers.transduce( transformer, strConcat, "", words );
// WRITTENSOMETHING
```

Parece quase idêntico ao de cima.

**NOTA:** O trecho anterior usa `transformers.comp(..)` porque a biblioteca fornece essa função, mas, neste caso, nosso [`compose(..)` do Capítulo 4](ch4.md/#user-content-generalcompose) produziria o mesmo resultado. Em outras palavras, a composição em si não é uma operação sensível à transdução.

A função composta nesse trecho se chama `transformer` em vez de `transducer`. Isso porque, se chamarmos `transformer( listCombine )` (ou `transformer( strConcat )`), não teremos uma função redutora de transdução direta como antes.

`transducers.map(..)` e `transducers.filter(..)` são helpers especiais que adaptam funções predicado ou mapeadoras comuns em funções que produzem um objeto de transformação especial (com a função transdutora embrulhada por baixo); a biblioteca usa esses objetos de transformação para fazer a transdução. As capacidades extras dessa abstração de objeto de transformação estão além do que vamos explorar, então consulte a documentação da biblioteca para mais informações.

Como chamar `transformer(..)` produz um objeto de transformação e não uma função redutora binária típica de transdução, a biblioteca também fornece `toFn(..)` para adaptar o objeto de transformação para ser utilizável pelo `reduce(..)` nativo de arrays:

```js
words.reduce(
    transducers.toFn( transformer, strConcat ),
    ""
);
// WRITTENSOMETHING
```

`into(..)` é outro helper fornecido que automaticamente seleciona uma função de combinação padrão com base no tipo do valor vazio/inicial especificado:

```js
transducers.into( [], transformer, words );
// ["WRITTEN","SOMETHING"]

transducers.into( "", transformer, words );
// WRITTENSOMETHING
```

Ao especificar um array vazio `[]`, o `transduce(..)` chamado por baixo dos panos usa uma implementação padrão de uma função como nosso helper `listCombine(..)`. Mas, ao especificar uma string vazia `""`, algo como nosso `strConcat(..)` é usado. Legal!

Como você pode ver, a biblioteca `transducers-js` deixa a transdução bem direta. Podemos aproveitar com muita eficácia o poder dessa técnica sem entrar nos detalhes de definir todos aqueles utilitários intermediários que produzem transdutores.

## Resumo

Fazer transdução significa transformar com uma redução. Mais especificamente, um transdutor é um redutor que pode ser composto.

Usamos transdução para compor operações adjacentes de `map(..)`, `filter(..)` e `reduce(..)` juntas. Conseguimos isso primeiro expressando `map(..)`s e `filter(..)`s como `reduce(..)`s e então abstraindo a operação de combinação comum para criar funções unárias que produzem redutores e são facilmente compostas.

A transdução melhora principalmente a performance, o que é especialmente óbvio se for usada num observable.

Mas, de modo mais amplo, a transdução é como expressamos uma composição mais declarativa de funções que de outra forma não seriam diretamente componíveis. O resultado, se usada apropriadamente como todas as outras técnicas deste livro, é um código mais claro e legível! Uma única chamada `reduce(..)` com um transdutor é mais fácil de raciocinar do que rastrear várias chamadas `reduce(..)`.
