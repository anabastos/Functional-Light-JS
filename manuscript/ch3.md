# Functional-Light JavaScript
# Capítulo 3: Lidando com Entradas de Funções

O [Capítulo 2](ch2.md) explorou a natureza central das `function`s em JS e montou a base do que faz uma `function` ser uma *função* de FP. Mas, para aproveitar todo o poder da FP, também precisamos de padrões e práticas para manipular funções, deslocando e ajustando suas interações -- para dobrá-las à nossa vontade.

Especificamente, nossa atenção neste capítulo estará nas entradas de parâmetros das funções. À medida que você junta funções de todos os formatos diferentes nos seus programas, vai logo esbarrar em incompatibilidades de quantidade/ordem/tipo de entradas, além da necessidade de especificar algumas entradas em momentos diferentes das outras.

Na verdade, por questão de estilo e legibilidade, às vezes você vai querer definir funções de um jeito que esconde as entradas por completo!

Esse tipo de técnica é absolutamente essencial para fazer as funções serem de fato *fun*cio*nal*.

## Todos por Um

Imagine que você está passando uma função para um utilitário, e o utilitário vai mandar vários argumentos para essa função. Mas talvez você queira que a função receba um único argumento.

Podemos criar um helper simples que embrulha a chamada da função para garantir que só um argumento passe. Como isso efetivamente força a função a ser tratada como unária, vamos batizá-la assim:

<a name="unary"></a>

```js
function unary(fn) {
    return function onlyOneArg(arg){
        return fn( arg );
    };
}
```

Muitos funcionalistas costumam preferir a sintaxe mais curta de arrow function `=>` para esse tipo de código (veja [Capítulo 2, "Funções sem `function`"](ch2.md/#funções-sem-function)), tipo:

```js
var unary =
    fn =>
        arg =>
            fn( arg );
```

**Nota:** Sem dúvida é mais enxuto, até esparso. Mas, pessoalmente, acho que o que se ganha em simetria com a notação matemática se perde bem mais em legibilidade geral, com todas as funções sendo anônimas, e por esconder as fronteiras de escopo, tornando a decifração do closure um pouco mais críptica.

Um exemplo muito citado para usar `unary(..)` é com o utilitário `map(..)` (veja [Capítulo 9, "Map"](ch9.md/#mapeamento)) e `parseInt(..)`. O `map(..)` chama uma função mapeadora para cada item de uma lista e, a cada vez que invoca a mapeadora, passa três argumentos: `value`, `idx`, `arr`.

Normalmente isso não é grande coisa, a menos que você esteja tentando usar como mapeadora algo que se comporte errado se receber argumentos demais. Considere:

```js
["1","2","3"].map( parseInt );
// [1,NaN,NaN]
```

Para a assinatura `parseInt(str,radix)`, fica claro que, quando o `map(..)` passa o `index` na segunda posição de argumento, ele é interpretado pelo `parseInt(..)` como a `radix`, o que não queremos.

O `unary(..)` cria uma função que ignora tudo menos o primeiro argumento recebido, o que significa que o `index` passado nunca chega ao `parseInt(..)` e nunca é confundido com a `radix`:

<a name="mapunary"></a>

```js
["1","2","3"].map( unary( parseInt ) );
// [1,2,3]
```

### Um a Um

Falando de funções com um único argumento, outro utilitário base comum no cinto de ferramentas da FP é uma função que recebe um argumento e não faz nada além de devolver o valor intacto:

```js
function identity(v) {
    return v;
}

// or the ES6 => arrow form
var identity =
    v =>
        v;
```

Esse utilitário parece tão simples que mal dá pra acreditar que serve pra algo. Mas até funções simples podem ser úteis no mundo da FP. Como dizem no teatro: não existem papéis pequenos, só atores pequenos.

Por exemplo, imagine que você quer dividir uma string usando uma expressão regular, mas o array resultante pode vir com alguns valores vazios. Para descartar esses, podemos usar a operação de array `filter(..)` do JS (veja [Capítulo 9, "Filter"](ch9.md/#filtragem)) com `identity(..)` como predicado:

```js
var words = "   Now is the time for all...  ".split( /\s|\b/ );
words;
// ["","Now","is","the","time","for","all","...",""]

words.filter( identity );
// ["Now","is","the","time","for","all","..."]
```

Como `identity(..)` simplesmente devolve o valor recebido, o JS converte cada valor em `true` ou `false`, e isso determina se cada valor fica ou sai do array final.

**Dica:** Outra função unária que pode servir de predicado no exemplo anterior é a `Boolean(..)` nativa do JS, que converte explicitamente um valor em `true` ou `false`.

Outro exemplo de uso de `identity(..)` é como função padrão no lugar de uma transformação:

```js
function output(msg,formatFn = identity) {
    msg = formatFn( msg );
    console.log( msg );
}

function upper(txt) {
    return txt.toUpperCase();
}

output( "Hello World", upper );     // HELLO WORLD
output( "Hello World" );            // Hello World
```

Você também pode ver `identity(..)` usada como função de transformação padrão em chamadas de `map(..)` ou como valor inicial num `reduce(..)` de uma lista de funções; os dois utilitários serão cobertos no [Capítulo 9](ch9.md).

### O Que Não Muda

Certas APIs não deixam você passar um valor direto para um método, mas exigem que você passe uma função, mesmo que essa função só devolva o valor, literalmente. Uma dessas APIs é o método `then(..)` das Promises do JS:

```js
// doesn't work:
p1.then( foo ).then( p2 ).then( bar );

// instead:
p1.then( foo ).then( function(){ return p2; } ).then( bar );
```

Muitos dizem que arrow functions `=>` do ES6 são a melhor "solução":

```js
p1.then( foo ).then( () => p2 ).then( bar );
```

Mas existe um utilitário de FP bem mais adequado para a tarefa:

```js
function constant(v) {
    return function value(){
        return v;
    };
}

// or the ES6 => form
var constant =
    v =>
        () =>
            v;
```

Com esse pequeno e arrumado utilitário de FP, resolvemos nosso incômodo com `then(..)` do jeito certo:

```js
p1.then( foo ).then( constant( p2 ) ).then( bar );
```

**Atenção:** Apesar de a versão arrow function `() => p2` ser mais curta que `constant(p2)`, eu encorajo você a resistir à tentação de usá-la. A arrow function está devolvendo um valor de fora dela mesma, o que é um pouco pior do ponto de vista da FP. Vamos cobrir as armadilhas desse tipo de coisa mais adiante no livro (veja o [Capítulo 5](ch5.md)).

## Adaptando Argumentos a Parâmetros

Existe uma variedade de padrões e truques que podemos usar para adaptar a assinatura de uma função ao tipo de argumento que queremos fornecer a ela.

Lembre da [assinatura de função do Capítulo 2](ch2.md/#user-content-funcparamdestr) que destaca o uso de desestruturação de parâmetro de array:

```js
function foo( [x,y,...args] = [] ) {
```

Esse padrão é útil quando um array vai ser passado, mas você quer tratar o conteúdo dele como parâmetros individuais. Então `foo(..)` é tecnicamente unária -- quando executada, só um argumento (um array) é passado para ela. Mas, dentro da função, você pode endereçar entradas diferentes (`x`, `y`, etc) individualmente.

Às vezes, porém, você não vai poder mudar a declaração da função para usar desestruturação de parâmetro de array. Por exemplo, imagine estas funções:

```js
function foo(x,y) {
    console.log( x + y );
}

function bar(fn) {
    fn( [ 3, 9 ] );
}

bar( foo );         // fails
```

Você percebe por que `bar(foo)` falha?

O array `[3,9]` é enviado como um único valor para `fn(..)`, mas `foo(..)` espera `x` e `y` separadamente. Se pudéssemos mudar a declaração de `foo(..)` para `function foo([x,y]) { ..`, ficaria tudo bem. Ou, se pudéssemos mudar o comportamento de `bar(..)` para fazer a chamada como `fn(...[3,9])`, os valores `3` e `9` seriam passados individualmente.

Vão existir ocasiões em que você tem duas funções incompatíveis desse jeito, e não vai poder mudar as declarações/definições delas. Então como usar as duas juntas?

Podemos definir um helper para adaptar uma função de modo que ela espalhe um único array recebido como seus argumentos individuais:

<a name="spreadargs"></a>

```js
function spreadArgs(fn) {
    return function spreadFn(argsArr){
        return fn( ...argsArr );
    };
}

// or the ES6 => arrow form
var spreadArgs =
    fn =>
        argsArr =>
            fn( ...argsArr );
```

**Nota:** Eu chamei esse helper de `spreadArgs(..)`, mas em bibliotecas como Ramda ele costuma se chamar `apply(..)`.

Agora podemos usar `spreadArgs(..)` para adaptar `foo(..)` para funcionar como a entrada adequada de `bar(..)`:

```js
bar( spreadArgs( foo ) );           // 12
```

Ainda não vai parecer claro por que essas ocasiões surgem, mas você vai vê-las com frequência. Essencialmente, `spreadArgs(..)` permite definir funções que dão `return` em múltiplos valores via um array, mas ainda assim ter esses múltiplos valores tratados de forma independente como entradas de outra função.

Já que estamos falando de um utilitário `spreadArgs(..)`, vamos também definir um utilitário para a ação oposta:

```js
function gatherArgs(fn) {
    return function gatheredFn(...argsArr){
        return fn( argsArr );
    };
}

// or the ES6 => arrow form
var gatherArgs =
    fn =>
        (...argsArr) =>
            fn( argsArr );
```

**Nota:** Na Ramda, esse utilitário é chamado de `unapply(..)`, já que é o oposto de `apply(..)`. Eu acho a terminologia "spread"/"gather" um pouco mais descritiva do que está acontecendo.

Podemos usar esse utilitário para juntar argumentos individuais num único array, talvez porque queremos adaptar uma função com desestruturação de parâmetro de array a outro utilitário que passa argumentos separadamente. Vamos [cobrir `reduce(..)` com mais detalhe no Capítulo 9](ch9.md/#redução); em resumo, ele chama repetidamente sua função redutora com dois parâmetros individuais, que agora podemos *juntar*:

```js
function combineFirstTwo([ v1, v2 ]) {
    return v1 + v2;
}

[1,2,3,4,5].reduce( gatherArgs( combineFirstTwo ) );
// 15
```

## Alguns Agora, Outros Depois

Se uma função recebe vários argumentos, você pode querer especificar alguns deles de antemão e deixar o resto para depois.

Considere esta função:

```js
function ajax(url,data,callback) {
    // ..
}
```

Vamos imaginar que você quer configurar várias chamadas de API em que as URLs são conhecidas de antemão, mas os dados e o callback que trata a resposta só serão conhecidos mais tarde.

Claro, você pode simplesmente adiar a chamada de `ajax(..)` até ter todas as peças, e nessa hora se referir a alguma constante global para a URL. Mas outra saída é criar uma referência de função que já tenha o argumento `url` predefinido.

O que vamos fazer é criar uma nova função que ainda chama `ajax(..)` por baixo dos panos, e que define manualmente o primeiro argumento com a URL da API que interessa, enquanto espera receber os outros dois argumentos depois:

```js
function getPerson(data,cb) {
    ajax( "http://some.api/person", data, cb );
}

function getOrder(data,cb) {
    ajax( "http://some.api/order", data, cb );
}
```

Especificar manualmente esses embrulhos de chamada de função certamente é possível, mas pode ficar bem chato, especialmente se também houver variações com argumentos diferentes predefinidos, tipo:

```js
function getCurrentUser(cb) {
    getPerson( { user: CURRENT_USER_ID }, cb );
}
```

Uma prática com que todo funcionalista se acostuma é procurar padrões onde fazemos as mesmas coisas repetidamente e tentar transformar essas ações em utilitários genéricos e reutilizáveis. Aliás, tenho certeza de que isso já é instinto para muitos de vocês leitores, então não é algo exclusivo de FP. Mas é indiscutivelmente importante para FP.

Para conceber um utilitário desses para predefinição de argumentos, vamos examinar conceitualmente o que está acontecendo, não só olhar as implementações manuais mostradas aqui.

Uma forma de articular o que acontece é que a função `getOrder(data,cb)` é uma *aplicação parcial* da função `ajax(url,data,cb)`. Esse termo vem da noção de que argumentos são *aplicados* a parâmetros no ponto de chamada da função. E, como dá pra ver, estamos aplicando só alguns dos argumentos de antemão -- especificamente, o argumento do parâmetro `url` -- deixando o resto para ser aplicado depois.

Para ser um tiquinho mais formal sobre esse padrão, a aplicação parcial é estritamente uma redução na aridade de uma função; lembre, isso é o número de entradas de parâmetros esperadas. Reduzimos a aridade da função original `ajax(..)` de 3 para 2 na função `getOrder(..)`.

Vamos definir um utilitário `partial(..)`:

```js
function partial(fn,...presetArgs) {
    return function partiallyApplied(...laterArgs){
        return fn( ...presetArgs, ...laterArgs );
    };
}

// or the ES6 => arrow form
var partial =
    (fn,...presetArgs) =>
        (...laterArgs) =>
            fn( ...presetArgs, ...laterArgs );
```

**Dica:** Não aceite esse trecho só pelo valor de face. Pare por alguns instantes para digerir o que está acontecendo nesse utilitário. Garanta que você realmente *entendeu*.

A função `partial(..)` recebe um `fn`, que é a função à qual estamos aplicando parcialmente. Depois, quaisquer argumentos seguintes recebidos são juntados no array `presetArgs` e guardados para depois.

Uma nova função interna (chamada `partiallyApplied(..)` só por clareza) é criada e recebe `return`; os próprios argumentos da função interna são juntados num array chamado `laterArgs`.

Percebeu as referências a `fn` e `presetArgs` dentro dessa função interna? Como isso funciona? Depois que `partial(..)` termina de rodar, como a função interna continua conseguindo acessar `fn` e `presetArgs`? Se você respondeu **closure**, está no caminho certo! A função interna `partiallyApplied(..)` fecha sobre as variáveis `fn` e `presetArgs`, para poder continuar acessando-as depois, não importa onde a função rode. É por isso que entender closure é crítico!

Quando a função `partiallyApplied(..)` é executada mais tarde em outro ponto do programa, ela usa o `fn` capturado pelo closure para executar a função original, primeiro fornecendo os argumentos de aplicação parcial (capturados) de `presetArgs`, e depois quaisquer argumentos adicionais de `laterArgs`.

Se alguma coisa disso ficou confusa, pare e volte a ler. Confie em mim, você vai ficar contente de ter feito isso conforme avançarmos no texto.

Agora vamos usar o utilitário `partial(..)` para criar aquelas funções parcialmente aplicadas de antes:

```js
var getPerson = partial( ajax, "http://some.api/person" );

var getOrder = partial( ajax, "http://some.api/order" );
```

Pare um momento para considerar a forma/interior de `getPerson(..)`. Vai ser mais ou menos assim:

```js
var getPerson = function partiallyApplied(...laterArgs) {
    return ajax( "http://some.api/person", ...laterArgs );
};
```

O mesmo vale para `getOrder(..)`. Mas e `getCurrentUser(..)`?

```js
// version 1
var getCurrentUser = partial(
    ajax,
    "http://some.api/person",
    { user: CURRENT_USER_ID }
);

// version 2
var getCurrentUser = partial( getPerson, { user: CURRENT_USER_ID } );
```

Podemos definir `getCurrentUser(..)` com os argumentos `url` e `data` especificados diretamente (versão 1), ou definir `getCurrentUser(..)` como uma aplicação parcial da aplicação parcial `getPerson(..)`, especificando só o argumento `data` adicional (versão 2).

A versão 2 é um pouco mais limpa de expressar porque reutiliza algo já definido. Por isso, acho que ela fica um pouco mais próxima do espírito da FP.

Só para garantir que entendemos como as duas versões funcionam por baixo dos panos, elas ficam mais ou menos assim, respectivamente:

```js
// version 1
var getCurrentUser = function partiallyApplied(...laterArgs) {
    return ajax(
        "http://some.api/person",
        { user: CURRENT_USER_ID },
        ...laterArgs
    );
};

// version 2
var getCurrentUser = function outerPartiallyApplied(...outerLaterArgs){
    var getPerson = function innerPartiallyApplied(...innerLaterArgs){
        return ajax( "http://some.api/person", ...innerLaterArgs );
    };

    return getPerson( { user: CURRENT_USER_ID }, ...outerLaterArgs );
}
```

De novo, pare e releia esses trechos para garantir que você entende o que está acontecendo ali.

**Nota:** A versão 2 tem uma camada extra de embrulho de função. Pode parecer estranho e desnecessário, mas esse é só um daqueles detalhes da FP com os quais você vai querer ficar bem confortável. Vamos embrulhar várias camadas de funções umas nas outras conforme avançarmos no texto. Lembre, isso é programação *fun*cio*nal*!

Vamos ver outro exemplo da utilidade da aplicação parcial. Considere uma função `add(..)` que recebe dois argumentos e soma os dois:

```js
function add(x,y) {
    return x + y;
}
```

Agora imagine que queremos pegar uma lista de números e somar um certo número a cada um deles. Vamos usar o utilitário `map(..)` (veja [Capítulo 9, "Map"](ch9.md/#mapeamento)) embutido nos arrays do JS:

```js
[1,2,3,4,5].map( function adder(val){
    return add( 3, val );
} );
// [4,5,6,7,8]
```

O motivo de não podermos passar `add(..)` direto para `map(..)` é que a assinatura de `add(..)` não bate com a função de mapeamento que `map(..)` espera. É aí que a aplicação parcial ajuda: podemos adaptar a assinatura de `add(..)` para algo que bata:

```js
[1,2,3,4,5].map( partial( add, 3 ) );
// [4,5,6,7,8]
```

A chamada `partial(add,3)` produz uma nova função unária que espera só mais um argumento.

O utilitário `map(..)` vai percorrer o array (`[1,2,3,4,5]`) e chamar repetidamente essa função unária, uma vez para cada um desses valores, respectivamente. Então as chamadas feitas serão efetivamente `add(3,1)`, `add(3,2)`, `add(3,3)`, `add(3,4)` e `add(3,5)`. O array desses resultados é `[4,5,6,7,8]`.

### `bind(..)`

Todas as funções de JavaScript têm um utilitário embutido chamado `bind(..)`. Ele tem duas capacidades: predefinir o contexto `this` e aplicar parcialmente argumentos.

Eu acho profundamente equivocado juntar essas duas capacidades num único utilitário. Às vezes você vai querer fixar de vez o contexto `this` e não aplicar parcialmente argumentos. Em outras, vai querer aplicar parcialmente argumentos sem se importar nem um pouco com a vinculação de `this`. Nunca precisei das duas ao mesmo tempo.

O último cenário (aplicação parcial sem definir o contexto `this`) é esquisito porque você tem que passar um marcador ignorável no argumento de vinculação de `this` (o primeiro), geralmente `null`.

Considere:

```js
var getPerson = ajax.bind( null, "http://some.api/person" );
```

Esse `null` me irrita profundamente. Apesar desse incômodo *desse* `this`, é levemente conveniente que o JS tenha um utilitário embutido para aplicação parcial. No entanto, a maioria dos programadores de FP prefere usar o utilitário dedicado `partial(..)` da biblioteca de FP que escolheu.

### Invertendo a Ordem dos Argumentos

Lembre que a assinatura da nossa função Ajax é: `ajax( url, data, cb )`. E se quiséssemos aplicar parcialmente o `cb`, mas esperar para especificar `data` e `url` depois? Poderíamos criar um utilitário que embrulha uma função para inverter a ordem dos argumentos dela:

```js
function reverseArgs(fn) {
    return function argsReversed(...args){
        return fn( ...args.reverse() );
    };
}

// or the ES6 => arrow form
var reverseArgs =
    fn =>
        (...args) =>
            fn( ...args.reverse() );
```

Agora podemos inverter a ordem dos argumentos de `ajax(..)`, para então aplicar parcialmente pela direita em vez de pela esquerda. Para restaurar a ordem esperada, depois invertemos a função parcialmente aplicada resultante:

```js
var cache = {};

var cacheResult = reverseArgs(
    partial( reverseArgs( ajax ), function onResult(obj){
        cache[obj.id] = obj;
    } )
);

// later:
cacheResult( "http://some.api/person", { user: CURRENT_USER_ID } );
```

Em vez de usar `reverseArgs(..)` manualmente (duas vezes!) para esse fim, podemos definir um `partialRight(..)` que aplica parcialmente os argumentos mais à direita. Por baixo dos panos, ele pode usar o mesmo truque da inversão dupla:

<a name="partialright"></a>

```js
function partialRight(fn,...presetArgs) {
    return reverseArgs(
        partial( reverseArgs( fn ), ...presetArgs.reverse() )
    );
}

var cacheResult = partialRight( ajax, function onResult(obj){
    cache[obj.id] = obj;
});

// later:
cacheResult( "http://some.api/person", { user: CURRENT_USER_ID } );
```

Outra implementação de `partialRight(..)` mais direta (e certamente com melhor desempenho) que não usa o truque da inversão dupla:

```js
function partialRight(fn,...presetArgs) {
    return function partiallyApplied(...laterArgs){
        return fn( ...laterArgs, ...presetArgs );
    };
}

// or the ES6 => arrow form
var partialRight =
    (fn,...presetArgs) =>
        (...laterArgs) =>
            fn( ...laterArgs, ...presetArgs );
```

Nenhuma dessas implementações de `partialRight(..)` garante que um parâmetro específico receba um valor parcialmente aplicado específico; ela só garante que o(s) valor(es) parcialmente aplicado(s) apareça(m) como o(s) argumento(s) mais à direita (isto é, por último) passado(s) para a função original.

Por exemplo:

```js
function foo(x,y,z,...rest) {
    console.log( x, y, z, rest );
}

var f = partialRight( foo, "z:last" );

f( 1, 2 );          // 1 2 "z:last" []

f( 1 );             // 1 "z:last" undefined []

f( 1, 2, 3 );       // 1 2 3 ["z:last"]

f( 1, 2, 3, 4 );    // 1 2 3 [4,"z:last"]
```

O valor `"z:last"` só é aplicado ao parâmetro `z` no caso em que `f(..)` é chamada com exatamente dois argumentos (batendo com os parâmetros `x` e `y`). Em todos os outros casos, o `"z:last"` vai ser só o argumento mais à direita, não importa quantos argumentos venham antes dele.

## Um de Cada Vez

Vamos examinar uma técnica parecida com a aplicação parcial, em que uma função que espera múltiplos argumentos é quebrada em funções encadeadas sucessivas, cada uma recebendo um único argumento (aridade: 1) e devolvendo outra função para aceitar o próximo argumento.

Essa técnica se chama currying.

Para ilustrar de início, vamos imaginar que já tivéssemos uma versão currificada de `ajax(..)` criada. É assim que usaríamos:

```js
curriedAjax( "http://some.api/person" )
    ( { user: CURRENT_USER_ID } )
        ( function foundUser(user){ /* .. */ } );
```

Os três conjuntos de `(..)`s indicam três chamadas de função encadeadas. Mas talvez separar cada uma das três chamadas ajude a ver melhor o que está acontecendo:

```js
var personFetcher = curriedAjax( "http://some.api/person" );

var getCurrentUser = personFetcher( { user: CURRENT_USER_ID } );

getCurrentUser( function foundUser(user){ /* .. */ } );
```

Em vez de receber todos os argumentos de uma vez (como `ajax(..)`), ou alguns de antemão e o resto depois (via `partial(..)`), essa função `curriedAjax(..)` recebe um argumento por vez, cada um numa chamada de função separada.

O currying é parecido com a aplicação parcial no sentido de que cada chamada currificada sucessiva aplica parcialmente mais um argumento à função original, até que todos os argumentos tenham sido passados.

A diferença principal é que `curriedAjax(..)` vai devolver uma função (que chamamos de `personFetcher(..)`) que espera **apenas o próximo argumento** `data`, e não uma que (como a `getPerson(..)` de antes) consiga receber todos os argumentos restantes.

Se uma função original esperasse cinco argumentos, a forma currificada dela receberia só o primeiro argumento e devolveria uma função para aceitar o segundo. Essa receberia só o segundo argumento e devolveria uma função para aceitar o terceiro. E assim por diante.

Então o currying desenrola uma única função de aridade mais alta numa série de funções unárias encadeadas.

Como poderíamos definir um utilitário para fazer esse currying? Considere:

<a name="curry"></a>

```js
function curry(fn,arity = fn.length) {
    return (function nextCurried(prevArgs){
        return function curried(nextArg){
            var args = [ ...prevArgs, nextArg ];

            if (args.length >= arity) {
                return fn( ...args );
            }
            else {
                return nextCurried( args );
            }
        };
    })( [] );
}

// or the ES6 => arrow form
var curry =
    (fn,arity = fn.length,nextCurried) =>
        (nextCurried = prevArgs =>
            nextArg => {
                var args = [ ...prevArgs, nextArg ];

                if (args.length >= arity) {
                    return fn( ...args );
                }
                else {
                    return nextCurried( args );
                }
            }
        )( [] );
```

A abordagem aqui é começar uma coleção de argumentos em `prevArgs` como um array `[]` vazio, e ir adicionando cada `nextArg` recebido a ela, chamando a concatenação de `args`. Enquanto `args.length` for menor que `arity` (o número de parâmetros declarados/esperados da função original `fn(..)`), crie e devolva outra função `curried(..)` para coletar o próximo argumento `nextArg`, passando a coleção corrente `args` adiante como o `prevArgs` dela. Quando tivermos `args` suficientes, execute a função original `fn(..)` com eles.

Por padrão, essa implementação conta com conseguir inspecionar a propriedade `length` da função a ser currificada para saber quantas iterações de currying vamos precisar até coletar todos os argumentos esperados.

**Nota:** Se você usar essa implementação de `curry(..)` com uma função que não tenha uma propriedade `length` correta, vai precisar passar a `arity` (o segundo parâmetro de `curry(..)`) para garantir que `curry(..)` funcione direito. O `length` fica incorreto se a assinatura de parâmetros da função incluir valores padrão de parâmetro, desestruturação de parâmetro, ou se ela for variádica com `...args` (veja o [Capítulo 2](ch2.md)).

É assim que usaríamos `curry(..)` no nosso exemplo anterior de `ajax(..)`:

```js
var curriedAjax = curry( ajax );

var personFetcher = curriedAjax( "http://some.api/person" );

var getCurrentUser = personFetcher( { user: CURRENT_USER_ID } );

getCurrentUser( function foundUser(user){ /* .. */ } );
```

Cada chamada aplica parcialmente mais um argumento à chamada original de `ajax(..)`, até que os três tenham sido fornecidos e `ajax(..)` seja de fato invocada.

Lembra do nosso exemplo da discussão sobre aplicação parcial, de somar `3` a cada valor de uma lista de números? Como o currying é parecido com a aplicação parcial, poderíamos fazer essa tarefa com currying quase do mesmo jeito:

```js
[1,2,3,4,5].map( curry( add )( 3 ) );
// [4,5,6,7,8]
```

A diferença entre os dois? `partial(add,3)` vs `curry(add)(3)`.

Por que você escolheria `curry(..)` em vez de `partial(..)`? Pode ser útil no caso em que você já sabe de antemão que `add(..)` é a função a ser adaptada, mas o valor `3` ainda não é conhecido:

```js
var adder = curry( add );

// later
[1,2,3,4,5].map( adder( 3 ) );
// [4,5,6,7,8]
```

Vamos ver outro exemplo com números, desta vez somando uma lista deles:

```js
function sum(...nums) {
    var total = 0;
    for (let num of nums) {
        total += num;
    }
    return total;
}

sum( 1, 2, 3, 4, 5 );                       // 15

// now with currying:
// (5 to indicate how many we should wait for)
var curriedSum = curry( sum, 5 );

curriedSum( 1 )( 2 )( 3 )( 4 )( 5 );        // 15
```

A vantagem do currying aqui é que cada chamada para passar um argumento produz outra função mais especializada, e podemos capturar e usar *essa* nova função mais tarde no programa. A aplicação parcial especifica todos os argumentos parcialmente aplicados de antemão, produzindo uma função que espera todos os argumentos restantes **na próxima chamada**.

Se você quisesse usar aplicação parcial para especificar um parâmetro (ou vários!) por vez, teria que ficar chamando `partial(..)` de novo em cada função parcialmente aplicada sucessiva. Em contrapartida, funções currificadas fazem isso automaticamente, tornando o trabalho com argumentos individuais, um de cada vez, mais ergonômico.

Tanto o currying quanto a aplicação parcial usam closure para lembrar os argumentos ao longo do tempo até que todos tenham sido recebidos, e então a função original pode ser invocada.

### Visualizando Funções Currificadas

Vamos examinar mais de perto o `curriedSum(..)` da seção anterior. Lembre do uso dele: `curriedSum(1)(2)(3)(4)(5)`; cinco chamadas de função subsequentes (encadeadas).

E se fôssemos definir manualmente um `curriedSum(..)` em vez de usar `curry(..)`? Como ficaria?

```js
function curriedSum(v1) {
    return function(v2){
        return function(v3){
            return function(v4){
                return function(v5){
                    return sum( v1, v2, v3, v4, v5 );
                };
            };
        };
    };
}
```

Sem dúvida bem mais feio. Mas essa é uma forma importante de visualizar o que acontece com uma função currificada. Cada chamada de função aninhada devolve outra função que vai aceitar o próximo argumento, e isso continua até termos especificado todos os argumentos esperados.

Quando tento decifrar funções currificadas, percebo que me ajuda demais conseguir desembrulhá-las mentalmente como uma série de funções aninhadas.

De fato, para reforçar esse ponto, vamos considerar o mesmo código, mas escrito com arrow functions do ES6:

```js
curriedSum =
    v1 =>
        v2 =>
            v3 =>
                v4 =>
                    v5 =>
                        sum( v1, v2, v3, v4, v5 );
```

E agora, tudo numa linha só:

```js
curriedSum = v1 => v2 => v3 => v4 => v5 => sum( v1, v2, v3, v4, v5 );
```

Dependendo do seu ponto de vista, essa forma de visualizar a função currificada pode ser mais ou menos útil para você. Para mim, é bem mais obscura.

Mas o motivo de eu mostrar desse jeito é que ela acaba ficando quase idêntica à notação matemática (e à sintaxe de Haskell) de uma função currificada! É uma das razões pelas quais quem gosta de notação matemática (e/ou Haskell) gosta da forma de arrow function do ES6.

### Por Que Currying e Aplicação Parcial?

Com qualquer um dos estilos -- currying (tipo `sum(1)(2)(3)`) ou aplicação parcial (tipo `partial(sum,1,2)(3)`) -- o ponto de chamada inegavelmente parece mais estranho que um mais comum, tipo `sum(1,2,3)`. Então **por que iríamos nessa direção** ao adotar FP? Existem várias camadas na resposta a essa pergunta.

A primeira e mais óbvia razão é que tanto o currying quanto a aplicação parcial permitem separar no tempo/espaço (ao longo da sua base de código) quando e onde argumentos separados são especificados, enquanto chamadas de função tradicionais exigem todos os argumentos presentes ao mesmo tempo. Se você tem um ponto no código onde alguns argumentos são conhecidos e outro ponto onde os outros argumentos são determinados, currying ou aplicação parcial são muito úteis.

Outra camada dessa resposta, especificamente para o currying, é que a composição de funções fica bem mais fácil quando há só um argumento. Então uma função que no fim das contas precisa de três argumentos, se currificada, vira uma função que precisa de apenas um, três vezes seguidas. Esse tipo de função unária vai ser bem mais fácil de trabalhar quando começarmos a compor. Vamos tratar desse tema mais adiante, no [Capítulo 4](ch4.md).

Mas a camada mais importante é a especialização de funções generalizadas, e como essa abstração melhora a legibilidade do código.

Considere nosso exemplo recorrente de `ajax(..)`:

```js
ajax(
    "http://some.api/person",
    { user: CURRENT_USER_ID },
    function foundUser(user){ /* .. */ }
);
```

O ponto de chamada inclui toda a informação necessária para passar à versão mais generalizada do utilitário (`ajax(..)`). A desvantagem potencial de legibilidade é que pode acontecer de a URL e os dados não serem informações relevantes naquele ponto do programa, mas mesmo assim essa informação estar poluindo o ponto de chamada.

Agora considere:

```js
var getCurrentUser = partial(
    ajax,
    "http://some.api/person",
    { user: CURRENT_USER_ID }
);

// later

getCurrentUser( function foundUser(user){ /* .. */ } );
```

Nessa versão, definimos de antemão uma função `getCurrentUser(..)` que já tem informações conhecidas, como URL e dados, predefinidas. Então o ponto de chamada de `getCurrentUser(..)` não fica poluído com informação que **naquele ponto do código** não é relevante.

Além disso, o nome semântico da função `getCurrentUser(..)` retrata com mais precisão o que está acontecendo do que só `ajax(..)` com uma URL e dados retrataria.

É disso que a abstração trata: separar dois conjuntos de detalhes -- neste caso, o *como* de obter um usuário atual e o *o quê* fazemos com esse usuário -- e inserir uma fronteira semântica entre eles, o que facilita raciocinar sobre cada parte de forma independente.

Quer você use currying, quer use aplicação parcial, criar funções especializadas a partir de generalizadas é uma técnica poderosa para abstração semântica e melhoria de legibilidade.

### Currying com Mais de Um Argumento?

A definição e a implementação de currying que apresentei até aqui são, eu acredito, o mais fiel ao espírito que provavelmente conseguimos chegar em JavaScript.

Especificamente, se olharmos rapidinho como o currying funciona em Haskell, podemos observar que múltiplos argumentos sempre entram numa função um de cada vez, um por chamada currificada -- fora tuplas (análogas a arrays, para os nossos propósitos) que transportam múltiplos valores num único argumento.

Por exemplo, em Haskell:

```haskell
foo 1 2 3
```

Isso chama a função `foo` e tem como resultado passar os três valores `1`, `2` e `3`. Mas funções são automaticamente currificadas em Haskell, o que significa que cada valor entra como uma chamada currificada separada. O equivalente em JS disso ficaria tipo `foo(1)(2)(3)`, que é o mesmo estilo do `curry(..)` que apresentei antes.

**Nota:** Em Haskell, `foo (1,2,3)` não está passando esses três valores de uma vez como três argumentos separados, mas sim uma tupla (mais ou menos como um array do JS) como um único argumento. Para funcionar, `foo` precisaria ser alterada para lidar com uma tupla naquela posição de argumento. Pelo que sei, não há como em Haskell passar os três argumentos separadamente com só uma chamada de função; cada argumento ganha a própria chamada currificada. Claro, a presença de múltiplas chamadas é transparente para o desenvolvedor Haskell, mas é muito mais sintaticamente óbvia para o desenvolvedor JS.

Por essas razões, acho que o `curry(..)` que demonstrei antes é uma adaptação fiel, ou o que eu talvez chamasse de "currying estrito". No entanto, é importante notar que existe uma definição mais frouxa usada na maioria das bibliotecas de FP populares de JavaScript.

Especificamente, utilitários de currying em JS geralmente permitem especificar múltiplos argumentos em cada chamada currificada. Revisitando nosso exemplo de `sum(..)` de antes, isso ficaria assim:

```js
var curriedSum = looseCurry( sum, 5 );

curriedSum( 1 )( 2, 3 )( 4, 5 );            // 15
```

Vemos uma pequena economia de sintaxe, com menos `( )`, e um benefício implícito de desempenho por agora termos três chamadas de função em vez de cinco. Mas, fora isso, usar `looseCurry(..)` é idêntico em resultado final à definição mais restrita de `curry(..)` de antes. Eu diria que o fator conveniência/desempenho é provavelmente o motivo de os frameworks permitirem múltiplos argumentos. Parece mais uma questão de gosto.

Podemos adaptar nossa implementação anterior de currying para essa definição mais frouxa e comum:

<a name="loosecurry"></a>

```js
function looseCurry(fn,arity = fn.length) {
    return (function nextCurried(prevArgs){
        return function curried(...nextArgs){
            var args = [ ...prevArgs, ...nextArgs ];

            if (args.length >= arity) {
                return fn( ...args );
            }
            else {
                return nextCurried( args );
            }
        };
    })( [] );
}
```

Agora cada chamada currificada aceita um ou mais argumentos (como `nextArgs`). Vamos deixar como exercício para o leitor interessado definir a versão `=>` do ES6 de `looseCurry(..)`, parecida com como fizemos com `curry(..)` antes.

### Sem Curry pra Mim, Por Favor

Também pode acontecer de você ter uma função currificada que gostaria essencialmente de descurrificar -- basicamente, transformar uma função tipo `f(1)(2)(3)` de volta numa função tipo `g(1,2,3)`.

O utilitário padrão para isso é, (não) surpreendentemente, costuma se chamar `uncurry(..)`. Aqui está uma implementação ingênua e simples:

```js
function uncurry(fn) {
    return function uncurried(...args){
        var ret = fn;

        for (let arg of args) {
            ret = ret( arg );
        }

        return ret;
    };
}

// or the ES6 => arrow form
var uncurry =
    fn =>
        (...args) => {
            var ret = fn;

            for (let arg of args) {
                ret = ret( arg );
            }

            return ret;
        };
```

**Atenção:** Não presuma que `uncurry(curry(f))` tem o mesmo comportamento que `f`. Em algumas bibliotecas, o descurrying resultaria numa função parecida com a original, mas não em todas; com certeza o nosso exemplo aqui não resulta. A função descurrificada age (quase) igual à função original se você passar a ela tantos argumentos quantos a função original esperava. Porém, se você passar menos argumentos, ainda recebe de volta uma função parcialmente currificada esperando mais argumentos; essa peculiaridade é ilustrada no trecho a seguir:

```js
function sum(...nums) {
    var sum = 0;
    for (let num of nums) {
        sum += num;
    }
    return sum;
}

var curriedSum = curry( sum, 5 );
var uncurriedSum = uncurry( curriedSum );

curriedSum( 1 )( 2 )( 3 )( 4 )( 5 );        // 15

uncurriedSum( 1, 2, 3, 4, 5 );              // 15
uncurriedSum( 1, 2, 3 )( 4 )( 5 );          // 15
```

Provavelmente o caso mais comum de uso de `uncurry(..)` não é com uma função currificada manualmente como acabamos de mostrar, mas com uma função que sai currificada como resultado de algum outro conjunto de operações. Vamos ilustrar esse cenário mais adiante neste capítulo, na [discussão "Sem Pontos"](#no-points).

## A Ordem Importa

No Capítulo 2, exploramos o [padrão de argumentos nomeados](ch2.md/#argumentos-nomeados). Uma vantagem principal dos argumentos nomeados é não precisar ficar equilibrando a ordem dos argumentos, o que melhora a legibilidade.

Vimos as vantagens de usar currying/aplicação parcial para fornecer argumentos individuais a uma função separadamente. Mas a desvantagem é que essas técnicas são tradicionalmente baseadas em argumentos posicionais; a ordem dos argumentos é, portanto, uma dor de cabeça inevitável.

Utilitários como `reverseArgs(..)` (e outros) são necessários para equilibrar argumentos e colocá-los na ordem certa. Às vezes temos sorte e definimos uma função com parâmetros na ordem em que depois queremos currificá-los, mas outras vezes essa ordem é incompatível e temos que fazer malabarismo para reordenar.

A frustração não é só que precisamos usar algum utilitário para equilibrar as propriedades, mas o fato de o uso do utilitário poluir um pouco nosso código com ruído extra. Esse tipo de coisa é como pequenos cortes de papel; um aqui ou ali não é fatal, mas a dor certamente se acumula.

Podemos melhorar o currying/aplicação parcial para livrá-lo dessas preocupações de ordem? Vamos aplicar os truques do estilo de argumentos nomeados e inventar alguns utilitários auxiliares para essa adaptação:

```js
function partialProps(fn,presetArgsObj) {
    return function partiallyApplied(laterArgsObj){
        return fn( Object.assign( {}, presetArgsObj, laterArgsObj ) );
    };
}

function curryProps(fn,arity = 1) {
    return (function nextCurried(prevArgsObj){
        return function curried(nextArgObj = {}){
            var [key] = Object.keys( nextArgObj );
            var allArgsObj = Object.assign(
                {}, prevArgsObj, { [key]: nextArgObj[key] }
            );

            if (Object.keys( allArgsObj ).length >= arity) {
                return fn( allArgsObj );
            }
            else {
                return nextCurried( allArgsObj );
            }
        };
    })( {} );
}
```

**Dica:** Nem precisamos de um `partialPropsRight(..)`, porque não precisamos nos importar com a ordem em que as propriedades são mapeadas; os mapeamentos por nome tornam essa preocupação de ordem irrelevante!

É assim que se usam esses helpers:

```js
function foo({ x, y, z } = {}) {
    console.log( `x:${x} y:${y} z:${z}` );
}

var f1 = curryProps( foo, 3 );
var f2 = partialProps( foo, { y: 2 } );

f1( {y: 2} )( {x: 1} )( {z: 3} );
// x:1 y:2 z:3

f2( { z: 3, x: 1 } );
// x:1 y:2 z:3
```

Mesmo com currying ou aplicação parcial, a ordem não importa mais! Agora podemos especificar quais argumentos queremos, na sequência que fizer sentido. Chega de `reverseArgs(..)` ou outras chatices. Legal!

**Dica:** Se esse estilo de argumentos de função parecer útil ou interessante para você, dá uma olhada na cobertura da minha [biblioteca FPO no Apêndice C](apC.md/#bônus-fpo).

### Espalhando Propriedades

Infelizmente, só podemos tirar proveito do currying com argumentos nomeados se tivermos controle sobre a assinatura de `foo(..)` e a definirmos para desestruturar o primeiro parâmetro. E se quiséssemos usar essa técnica com uma função que tem os parâmetros listados individualmente (sem desestruturação de parâmetro!), e não pudéssemos mudar essa assinatura de função? Por exemplo:

```js
function bar(x,y,z) {
    console.log( `x:${x} y:${y} z:${z}` );
}
```

Igualzinho ao utilitário `spreadArgs(..)` de antes, podemos definir um helper `spreadArgProps(..)` que tira os pares `key: value` de um argumento objeto e "espalha" os valores como argumentos individuais.

Existem algumas peculiaridades a considerar, porém. Com `spreadArgs(..)`, estávamos lidando com arrays, onde a ordenação é bem definida e óbvia. Já com objetos, a ordem das propriedades é menos clara e não necessariamente confiável. Dependendo de como um objeto foi criado e das propriedades definidas, não temos certeza absoluta de em que ordem as propriedades sairiam na enumeração.

Um utilitário desses precisa de um jeito de deixar você definir em que ordem a função em questão espera seus argumentos (por exemplo, a ordem de enumeração das propriedades). Podemos passar um array tipo `["x","y","z"]` para dizer ao utilitário que puxe as propriedades do argumento objeto exatamente nessa ordem.

Isso é razoável, mas também é lamentável que ele então nos *obrigue* a adicionar esse array de nomes de propriedade até para as funções mais simples. Existe algum tipo de truque que possamos usar para detectar em que ordem os parâmetros estão listados numa função, ao menos nos casos simples comuns? Felizmente, sim!

Funções de JavaScript têm um método `.toString()` que dá uma representação em string do código da função, incluindo a assinatura da declaração da função. Tirando a poeira das nossas habilidades de parsing com expressão regular, podemos analisar a representação em string da função e extrair os parâmetros nomeados individualmente. O código fica meio feio, mas é bom o bastante para fazer o serviço:

```js
function spreadArgProps(
    fn,
    propOrder =
        fn.toString()
        .replace( /^(?:(?:function.*\(([^]*?)\))|(?:([^\(\)]+?)\n
            \s*=>)|(?:\(([^]*?)\)\s*=>))[^]+$/, "$1$2$3" )
        .split( /\s*,\s*/ )
        .map( v => v.replace( /[=\s].*$/, "" ) )
) {
    return function spreadFn(argsObj){
        return fn( ...propOrder.map( k => argsObj[k] ) );
    };
}
```

**Nota:** A lógica de parsing de parâmetros desse utilitário está longe de ser à prova de balas; estamos usando expressões regulares para analisar código, o que já é uma premissa falha! Mas nosso único objetivo aqui é lidar com os casos comuns, e isso ele faz razoavelmente bem. Só precisamos de uma detecção padrão sensata da ordem de parâmetros para funções com parâmetros simples (incluindo as que têm valores padrão de parâmetro). Não precisamos, por exemplo, conseguir extrair um parâmetro desestruturado complexo, porque provavelmente não usaríamos esse utilitário com uma função dessas, de qualquer jeito. Então essa lógica resolve o serviço 80% das vezes; ela nos deixa sobrescrever o array `propOrder` para qualquer outra assinatura de função mais complexa que de outro modo não seria analisada corretamente. Esse é o tipo de equilíbrio pragmático que este livro busca encontrar onde for possível.

Vamos ilustrar usando nosso utilitário `spreadArgProps(..)`:

```js
function bar(x,y,z) {
    console.log( `x:${x} y:${y} z:${z}` );
}

var f3 = curryProps( spreadArgProps( bar ), 3 );
var f4 = partialProps( spreadArgProps( bar ), { y: 2 } );

f3( {y: 2} )( {x: 1} )( {z: 3} );
// x:1 y:2 z:3

f4( { z: 3, x: 1 } );
// x:1 y:2 z:3
```

Enquanto a ordem deixa de ser uma preocupação, o uso de funções definidas nesse estilo exige que você saiba qual é o nome exato de cada argumento. Você não pode mais só lembrar "ah, a função entra como primeiro argumento". Em vez disso, tem que lembrar "o parâmetro da função se chama 'fn'". Convenções podem criar consistência de nomes que diminui esse fardo, mas ainda é algo a considerar.

Pese esses trade-offs com cuidado.

## Sem Pontos

Um estilo de programação popular no mundo da FP busca reduzir parte da poluição visual removendo o mapeamento desnecessário de parâmetro-argumento. Esse estilo se chama formalmente programação tácita, ou, mais comumente, estilo point-free. O termo "ponto" aqui se refere à entrada de parâmetro de uma função.

**Atenção:** Pare um instante. Vamos tomar cuidado para não entender essa discussão como uma sugestão sem limites de que você deve se esforçar a qualquer custo para ser point-free no seu código de FP. Essa deve ser uma técnica para melhorar a legibilidade, quando usada com moderação. Mas, como na maioria das coisas em desenvolvimento de software, dá para abusar dela tranquilamente. Se seu código fica mais difícil de entender por causa dos pulos que você tem que dar para ser point-free, pare. Você não vai ganhar uma faixa azul só porque achou um jeito esperto, mas esotérico, de remover mais um "ponto" do seu código.

Vamos começar com um exemplo simples:

```js
function double(x) {
    return x * 2;
}

[1,2,3,4,5].map( function mapper(v){
    return double( v );
} );
// [2,4,6,8,10]
```

Dá para ver que `mapper(..)` e `double(..)` têm assinaturas iguais (ou compatíveis, de qualquer modo)? O parâmetro ("ponto") `v` pode mapear direto para o argumento correspondente na chamada de `double(..)`. Sendo assim, o embrulho de função `mapper(..)` é desnecessário. Vamos simplificar com estilo point-free:

```js
function double(x) {
    return x * 2;
}

[1,2,3,4,5].map( double );
// [2,4,6,8,10]
```

Vamos revisitar um exemplo de antes:

```js
["1","2","3"].map( function mapper(v){
    return parseInt( v );
} );
// [1,2,3]
```

Nesse exemplo, `mapper(..)` na verdade tem um papel importante, que é descartar o argumento `index` que `map(..)` passaria, porque `parseInt(..)` interpretaria esse valor incorretamente como `radix` para o parsing.

Se você lembrar do começo deste capítulo, esse foi um exemplo em que `unary(..)` nos salva:

```js
["1","2","3"].map( unary( parseInt ) );
// [1,2,3]
```

Point-free!

A coisa principal a procurar é se você tem uma função com parâmetro(s) que é/são passado(s) diretamente para uma chamada de função interna. Nos dois exemplos anteriores, `mapper(..)` tinha o parâmetro `v`, que era repassado a outra chamada de função. Conseguimos substituir aquela camada de abstração por uma expressão point-free usando `unary(..)`.

**Atenção:** Você talvez tenha ficado tentado, como eu fiquei, a tentar `map(partialRight(parseInt,10))` para aplicar parcialmente pela direita o valor `10` como `radix`. Porém, como vimos antes, `partialRight(..)` só garante que `10` será o último argumento passado, não que será especificamente o segundo argumento. Como o próprio `map(..)` passa três argumentos (`value`, `index`, `arr`) para sua função de mapeamento, o valor `10` seria só o quarto argumento para `parseInt(..)`; ela só presta atenção aos dois primeiros.

<a name="shortlongenough"></a>

Aqui está outro exemplo:

```js
// convenience to avoid any potential binding issue
// with trying to use `console.log` as a function
function output(txt) {
    console.log( txt );
}

function printIf( predicate, msg ) {
    if (predicate( msg )) {
        output( msg );
    }
}

function isShortEnough(str) {
    return str.length <= 5;
}

var msg1 = "Hello";
var msg2 = msg1 + " World";

printIf( isShortEnough, msg1 );         // Hello
printIf( isShortEnough, msg2 );
```

Agora digamos que você quer imprimir uma mensagem só se ela for longa o suficiente; em outras palavras, se for `!isShortEnough(..)`. Seu primeiro pensamento provavelmente é este:

```js
function isLongEnough(str) {
    return !isShortEnough( str );
}

printIf( isLongEnough, msg1 );
printIf( isLongEnough, msg2 );          // Hello World
```

Fácil o suficiente... mas agora tem "pontos"! Viu como o `str` é repassado? Sem reimplementar a checagem de `str.length`, dá para refatorar esse código para o estilo point-free?

Vamos definir um helper de negação `not(..)` (frequentemente chamado de `complement(..)` nas bibliotecas de FP):

```js
function not(predicate) {
    return function negated(...args){
        return !predicate( ...args );
    };
}

// or the ES6 => arrow form
var not =
    predicate =>
        (...args) =>
            !predicate( ...args );
```

A seguir, vamos usar `not(..)` para definir alternativamente `isLongEnough(..)` sem "pontos":

```js
var isLongEnough = not( isShortEnough );

printIf( isLongEnough, msg2 );          // Hello World
```

Bem legal, né? Mas *podemos* continuar. O `printIf(..)` poderia ser refatorado para ser ele mesmo point-free.

Podemos expressar a parte condicional `if` com um utilitário `when(..)`:

```js
function when(predicate,fn) {
    return function conditional(...args){
        if (predicate( ...args )) {
            return fn( ...args );
        }
    };
}

// or the ES6 => form
var when =
    (predicate,fn) =>
        (...args) =>
            predicate( ...args ) ? fn( ...args ) : undefined;
```

Vamos misturar `when(..)` com alguns outros utilitários auxiliares que já vimos antes neste capítulo, para fazer o `printIf(..)` point-free:

```js
var printIf = uncurry( partialRight( when, output ) );
```

Foi assim que fizemos: aplicamos parcialmente pela direita o método `output` como o segundo argumento (`fn`) de `when(..)`, o que nos deixa com uma função ainda esperando o primeiro argumento (`predicate`). *Essa* função, quando chamada, produz outra função esperando a string de mensagem; ficaria assim: `fn(predicate)(str)`.

Uma cadeia de múltiplas (duas) chamadas de função dessas parece demais com uma função currificada, então aplicamos `uncurry(..)` nesse resultado para produzir uma única função que espera os dois argumentos `str` e `predicate` juntos, o que bate com a assinatura original `printIf(predicate,str)`.

Aqui está o exemplo inteiro remontado (assumindo que vários utilitários que já detalhamos neste capítulo estejam presentes):

<a name="finalshortlong"></a>

```js
function output(msg) {
    console.log( msg );
}

function isShortEnough(str) {
    return str.length <= 5;
}

var isLongEnough = not( isShortEnough );

var printIf = uncurry( partialRight( when, output ) );

var msg1 = "Hello";
var msg2 = msg1 + " World";

printIf( isShortEnough, msg1 );         // Hello
printIf( isShortEnough, msg2 );

printIf( isLongEnough, msg1 );
printIf( isLongEnough, msg2 );          // Hello World
```

Tomara que a prática de FP de codar em estilo point-free esteja começando a fazer um pouco mais de sentido. Ainda vai levar bastante treino para se acostumar a pensar assim naturalmente. **E você ainda vai ter que fazer julgamentos** sobre se vale a pena codar point-free, e até que ponto isso vai beneficiar a legibilidade do seu código.

O que você acha? Pontos ou sem pontos pra você?

**Nota:** Quer mais prática com codificação point-free? Vamos revisitar essa técnica no [Capítulo 4, "Revisitando Pontos"](ch4.md/#revisitando-os-pontos), com base no conhecimento recém-adquirido de composição de funções.

## Resumo

A aplicação parcial é uma técnica para reduzir a aridade (isto é, o número esperado de argumentos de uma função) criando uma nova função em que alguns dos argumentos estão predefinidos.

O currying é uma forma especial de aplicação parcial em que a aridade é reduzida a 1, com uma corrente de chamadas de função encadeadas sucessivas, cada uma recebendo um argumento. Assim que todos os argumentos tiverem sido especificados por essas chamadas de função, a função original é executada com todos os argumentos coletados. Você também pode desfazer um currying.

Outros utilitários importantes, como `unary(..)`, `identity(..)` e `constant(..)`, fazem parte da caixa de ferramentas base da FP.

Point-free é um estilo de escrever código que elimina a verbosidade desnecessária de mapear parâmetros ("pontos") a argumentos, com o objetivo de deixar o código mais fácil de ler/entender.

Todas essas técnicas torcem as funções de um jeito que elas possam trabalhar juntas com mais naturalidade. Com as suas funções agora formatadas de forma compatível, o próximo capítulo vai te ensinar a combiná-las para modelar os fluxos de dados pelo seu programa.
