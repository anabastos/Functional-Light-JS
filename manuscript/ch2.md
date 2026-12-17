# Functional-Light JavaScript
# Capítulo 2: A Natureza das Funções

Programação Funcional **não é só programar com a palavra-chave `function`.** Ah, se fosse fácil assim — eu poderia encerrar o livro aqui mesmo! Ainda assim, funções *são* de fato o centro da FP. E é o jeito como usamos funções que torna nosso código *funcional*.

Mas quão certo você está de que sabe o que *função* realmente significa?

Neste capítulo, vamos preparar o terreno para o resto do livro explorando todos os aspectos fundamentais das funções. Na verdade, isso é uma revisão de tudo o que até um programador não-FP deveria saber sobre funções. Mas, com certeza, se queremos tirar o máximo proveito dos conceitos de FP, é essencial *conhecer* funções de ponta a ponta.

Prepare-se, porque tem muito mais em uma função do que você talvez tenha percebido.

## O que é uma função?

A pergunta "O que é uma função?" superficialmente parece ter uma resposta óbvia: uma função é uma coleção de código que pode ser executada uma ou mais vezes.

Embora essa definição seja razoável, falta nela uma essência muito importante, que é o âmago de uma *função* no sentido que se aplica à FP. Então vamos cavar abaixo da superfície para entender funções de forma mais completa.

### Uma rápida revisão de matemática

Eu sei que prometi que ficaríamos longe da matemática o máximo possível, mas tenha paciência comigo por um instante enquanto observamos rapidinho algumas coisas fundamentais sobre funções e gráficos, vindas da álgebra, antes de prosseguir.

Você lembra de ter aprendido algo sobre `f(x)` na escola? E sobre a equação `y = f(x)`?

Digamos que uma equação seja definida assim: <code>f(x) = 2x<sup>2</sup> + 3</code>. O que isso significa? O que significa plotar essa equação em um gráfico? Aqui está o gráfico:

<p align="center">
    <img src="images/fig1.png" width="40%">
</p>

O que você pode notar é que, para qualquer valor de `x`, digamos `2`, se você o colocar na equação, obtém `11`. Mas o que é `11`? É o *valor de retorno* da função `f(x)`, que antes dissemos representar um valor `y`.

Em outras palavras, podemos optar por interpretar os valores de entrada e saída como um ponto em `(2,11)` naquela curva do gráfico. E para cada valor de `x` que colocamos, obtemos outro valor `y` que se combina com ele como coordenada de um ponto. Outro é `(0,3)`, e outro é `(-1,5)`. Junte todos esses pontos e você tem o gráfico daquela curva parabólica como mostrado aqui.

Então o que tudo isso tem a ver com FP?

Na matemática, uma função sempre recebe entrada(s) e sempre dá uma saída. Um termo que você vai ouvir bastante em torno da FP é "morfismo"; é um jeito elegante de descrever um conjunto de valores que mapeia para outro conjunto de valores, como as entradas de uma função relacionadas às saídas dessa função.

Na matemática algébrica, essas entradas e saídas costumam ser interpretadas como componentes de coordenadas a serem plotadas. Nos nossos programas, porém, podemos definir funções com todo tipo de entrada(s) e saída(s), mesmo que raramente elas sejam interpretadas como uma curva visualmente plotada num gráfico.

### Função vs procedimento

Então por que toda essa conversa de matemática e gráficos? Porque, essencialmente, Programação Funcional é sobre abraçar o uso de funções como *funções* nesse sentido matemático.

Você talvez esteja mais acostumado a pensar em funções como procedimentos. Qual é a diferença? Um procedimento é uma coleção arbitrária de funcionalidade. Pode ter entradas, pode não ter. Pode ter uma saída (valor de `return`), pode não ter.

Uma função recebe entrada(s) e definitivamente sempre tem um valor de `return`.

Se você pretende fazer Programação Funcional, **deveria usar funções o máximo possível**, e tentar evitar procedimentos sempre que der. Todas as suas `function`s deveriam receber entrada(s) e retornar saída(s).

Por quê? A resposta para isso terá muitos níveis de significado que vamos desvendar ao longo deste livro.

## Entrada de função

Até aqui, podemos concluir que funções precisam esperar entrada. Mas vamos mergulhar em como as entradas de função funcionam.

Você às vezes ouve as pessoas se referirem a essas entradas como "argumentos" e às vezes como "parâmetros". Então, o que é isso?

*Argumentos* são os valores que você passa, e *parâmetros* são as variáveis nomeadas dentro da função que recebem esses valores passados. Exemplo:

```js
function foo(x,y) {
    // ..
}

var a = 3;

foo( a, a * 2 );
```

`a` e `a * 2` (na verdade, o resultado de `a * 2`, que é `6`) são os *argumentos* da chamada `foo(..)`. `x` e `y` são os *parâmetros* que recebem os valores dos argumentos (`3` e `6`, respectivamente).

**Nota:** Em JavaScript, não existe exigência de que o número de *argumentos* corresponda ao número de *parâmetros*. Se você passar mais *argumentos* do que *parâmetros* declarados para recebê-los, os valores passam sem problema, intactos. Esses valores podem ser acessados de algumas formas diferentes, incluindo o velho objeto `arguments` do qual você talvez já tenha ouvido falar. Se você passar menos *argumentos* do que *parâmetros* declarados, cada parâmetro sem correspondência é tratado como uma variável "undefined", ou seja, ele está presente e disponível no escopo da função, mas começa com o valor vazio `undefined`.

### Parâmetros com valor padrão

A partir do ES6, parâmetros podem declarar *valores padrão*. No caso em que o argumento para aquele parâmetro não é passado, ou recebe o valor `undefined`, a expressão de atribuição padrão é substituída.

Considere:

```js
function foo(x = 3) {
    console.log( x );
}

foo();                  // 3
foo( undefined );       // 3
foo( null );            // null
foo( 0 );               // 0
```

É sempre uma boa prática pensar em quaisquer casos padrão que possam ajudar na usabilidade das suas funções. No entanto, parâmetros com valor padrão podem trazer mais complexidade na hora de ler e entender as variações de como uma função é chamada. Seja criterioso quanto ao quanto você depende desse recurso.

### Contando entradas

O número de argumentos que uma função "espera" — quantos argumentos você provavelmente vai querer passar para ela — é determinado pelo número de parâmetros declarados:

```js
function foo(x,y,z) {
    // ..
}
```

`foo(..)` *espera* três argumentos, porque tem três parâmetros declarados. Essa contagem tem um termo especial: aridade. Aridade é o número de parâmetros em uma declaração de função. A aridade de `foo(..)` é `3`.

Além disso, uma função com aridade 1 também é chamada de "unária", uma função com aridade 2 também é chamada de "binária", e uma função com aridade 3 ou mais é chamada de "n-ária".

Você pode querer inspecionar uma referência de função durante a execução de um programa para determinar sua aridade. Isso pode ser feito com a propriedade `length` dessa referência de função:

```js
function foo(x,y,z) {
    // ..
}

foo.length;             // 3
```

Um motivo para determinar a aridade durante a execução seria se um trecho de código recebesse uma referência de função de múltiplas fontes e enviasse valores diferentes dependendo da aridade de cada uma.

Por exemplo, imagine um caso em que uma referência de função `fn` pudesse esperar um, dois ou três argumentos, mas você sempre quisesse passar apenas uma variável `x` na última posição:

```js
// `fn` is set to some function reference
// `x` exists with some value

if (fn.length == 1) {
    fn( x );
}
else if (fn.length == 2) {
    fn( undefined, x );
}
else if (fn.length == 3) {
    fn( undefined, undefined, x );
}
```

**Dica:** A propriedade `length` de uma função é somente leitura e é determinada no momento em que você declara a função. Ela deve ser pensada como, essencialmente, um pedaço de metadados que descreve algo sobre o uso pretendido da função.

Uma pegadinha a se observar é que certos tipos de variações na lista de parâmetros podem fazer a propriedade `length` da função reportar algo diferente do que você talvez espere:

```js
function foo(x,y = 2) {
    // ..
}

function bar(x,...args) {
    // ..
}

function baz( {a,b} ) {
    // ..
}

foo.length;             // 1
bar.length;             // 1
baz.length;             // 1
```

E quanto a contar o número de argumentos que a chamada atual da função recebeu? Isso antes era trivial, mas agora a situação é um pouco mais complicada. Cada função tem um objeto `arguments` (semelhante a array) disponível, que guarda uma referência a cada um dos argumentos passados. Você pode então inspecionar a propriedade `length` de `arguments` para descobrir quantos foram realmente passados:

```js
function foo(x,y,z) {
    console.log( arguments.length );
}

foo( 3, 4 );    // 2
```

A partir do ES5 (e do modo estrito, especificamente), `arguments` é considerado por alguns como meio que obsoleto; muitos evitam usá-lo se possível. Em JS, nós "nunca" quebramos a compatibilidade com versões anteriores, por mais que isso pudesse ajudar no progresso futuro, então `arguments` nunca será removido. Mas hoje em dia é comum sugerirem que você evite usá-lo sempre que possível.

Contudo, eu sugiro que `arguments.length`, e só ele, é OK continuar usando naqueles casos em que você precisa se importar com o número de argumentos passados. Uma versão futura de JS talvez adicione um recurso que ofereça a capacidade de determinar o número de argumentos passados sem consultar `arguments.length`; se isso acontecer, aí podemos abandonar de vez o uso de `arguments`!

Cuidado: **nunca** acesse argumentos por posição, como `arguments[1]`. Fique só com `arguments.length`, e só se você precisar.

Só que, como você vai acessar um argumento que foi passado numa posição além dos parâmetros declarados? Eu respondo isso daqui a pouco; mas primeiro, dê um passo atrás e se pergunte: "Por que eu iria querer fazer isso?" Sério. Pense nisso com atenção por um minuto.

Deveria ser bem raro que isso acontecesse; não deveria ser algo que você espera ou em que se apoia regularmente ao escrever suas funções. Se você se pegar numa situação dessas, gaste uns 20 minutos a mais tentando projetar a interação com essa função de outra forma. Dê um nome a esse argumento extra, mesmo que seja excepcional.

Uma assinatura de função que aceita uma quantidade indeterminada de argumentos é chamada de função variádica. Algumas pessoas preferem esse estilo de design de função, mas acho que você vai notar que, muitas vezes, quem faz FP quer evitar isso quando possível.

OK, chega de insistir nesse ponto.

Digamos que você precise mesmo acessar os argumentos de um jeito posicional, semelhante a array, talvez porque esteja acessando um argumento que não tem um parâmetro formal naquela posição. Como fazemos isso?

O ES6 ao resgate! Vamos declarar nossa função com o operador `...` — chamado de várias formas: "spread", "rest" ou (minha preferência) "gather" (juntar):

```js
function foo(x,y,z,...args) {
    // ..
}
```

Viu o `...args` na lista de parâmetros? É uma forma declarativa do ES6 que diz ao motor para coletar (hã, "juntar") todos os argumentos restantes (se houver) não atribuídos a parâmetros nomeados, e colocá-los num array de verdade chamado `args`. `args` sempre será um array, mesmo que vazio. Mas ele **não** incluirá os valores atribuídos aos parâmetros `x`, `y` e `z`, apenas qualquer outra coisa passada além desses três primeiros valores:

```js
function foo(x,y,z,...args) {
    console.log( x, y, z, args );
}

foo();                  // undefined undefined undefined []
foo( 1, 2, 3 );         // 1 2 3 []
foo( 1, 2, 3, 4 );      // 1 2 3 [ 4 ]
foo( 1, 2, 3, 4, 5 );   // 1 2 3 [ 4, 5 ]
```

Então, se você *realmente* quer projetar uma função que dê conta de um número arbitrário de argumentos passados, use `...args` (ou o nome que preferir) no final. Agora você terá um array de verdade, não obsoleto e não nojento, de onde acessar esses valores de argumento.

Só preste atenção ao fato de que o valor `4` está na posição `0` desse `args`, não na posição `3`. E o `length` dele não vai incluir aqueles três valores `1`, `2` e `3`. `...args` junta todo o resto, sem incluir `x`, `y` e `z`.

Você *pode* usar o operador `...` na lista de parâmetros mesmo que não haja outros parâmetros formais declarados:

```js
function foo(...args) {
    // ..
}
```

Agora `args` será o array completo de argumentos, sejam eles quais forem, e você pode usar `args.length` para saber exatamente quantos argumentos foram passados. E você está à vontade para usar `args[1]` ou `args[317]`, se quiser. Só não passe 318 argumentos, por favor.

### Arrays de argumentos

E se você quisesse passar um array de valores como os argumentos de uma chamada de função?

```js
function foo(...args) {
    console.log( args[3] );
}

var arr = [ 1, 2, 3, 4, 5 ];

foo( ...arr );                      // 4
```

Nosso novo amigo `...` é usado, mas agora não só na lista de parâmetros; ele também é usado na lista de argumentos no local da chamada. Nesse contexto, ele tem o comportamento oposto. Na lista de parâmetros, dissemos que ele *junta* argumentos. Na lista de argumentos, ele os *espalha*. Então o conteúdo de `arr` é de fato espalhado como argumentos individuais para a chamada `foo(..)`. Você percebe como isso é diferente de simplesmente passar uma referência ao array `arr` inteiro?

Aliás, múltiplos valores e espalhamentos com `...` podem ser intercalados, como você achar melhor:

```js
var arr = [ 2 ];

foo( 1, ...arr, 3, ...[4,5] );      // 4
```

Pense em `...` nesse sentido simétrico: numa posição de lista de valores, ele *espalha*. Numa posição de atribuição — como numa lista de parâmetros, porque argumentos são *atribuídos a* parâmetros — ele *junta*.

Seja qual for o comportamento que você invoque, `...` torna o trabalho com arrays de argumentos muito mais fácil. Foram-se os dias de `slice(..)`, `concat(..)` e `apply(..)` para manipular nossos arrays de valores de argumento.

**Dica:** Na verdade, esses métodos não são de todo inúteis. Haverá alguns lugares em que vamos depender deles ao longo do código deste livro. Mas certamente na maioria dos lugares, `...` será muito mais legível de forma declarativa, e preferível por isso.

### Desestruturação de parâmetros

Considere a `foo(..)` variádica da seção anterior:

```js
function foo(...args) {
    // ..
}

foo( ...[1,2,3] );
```

E se quiséssemos mudar essa interação para que quem chama nossa função passe um array de valores em vez de valores de argumento individuais? É só tirar os dois usos de `...`:

```js
function foo(args) {
    // ..
}

foo( [1,2,3] );
```

Simples o bastante. Mas e se agora quiséssemos dar um nome de parâmetro a cada um dos dois primeiros valores do array passado? Não estamos mais declarando parâmetros individuais, então parece que perdemos essa capacidade.

Felizmente, a desestruturação do ES6 é a resposta. Desestruturação é uma forma de declarar um *padrão* para o tipo de estrutura (objeto, array etc.) que você espera ver, e como a decomposição (atribuição) de suas partes individuais deve ser processada.

Considere:

<a name="funcparamdestr"></a>

```js
function foo( [x,y,...args] = [] ) {
    // ..
}

foo( [1,2,3] );
```

Você percebe os colchetes `[ .. ]` em volta da lista de parâmetros agora? Isso se chama desestruturação de parâmetro de array.

Neste exemplo, a desestruturação diz ao motor que um array é esperado nessa posição de atribuição (também conhecida como parâmetro). O padrão diz para pegar o primeiro valor desse array e atribuir a uma variável de parâmetro local chamada `x`, o segundo a `y`, e o que sobrar é *juntado* em `args`.

### A importância do estilo declarativo

Considerando a `foo(..)` desestruturada que acabamos de ver, poderíamos, em vez disso, ter processado os parâmetros manualmente:

```js
function foo(params) {
    var x = params[0];
    var y = params[1];
    var args = params.slice( 2 );

    // ..
}
```

Mas aqui destacamos um princípio que só apresentamos brevemente no [Capítulo 1](ch1.md/#legibilidade): código declarativo comunica mais efetivamente do que código imperativo.

Código declarativo (por exemplo, a desestruturação no primeiro trecho de `foo(..)`, ou os usos do operador `...`) foca em qual deve ser o resultado de um trecho de código.

Código imperativo (como as atribuições manuais no segundo trecho) foca mais em como chegar ao resultado. Se você depois ler esse código imperativo, tem que executá-lo mentalmente inteiro para entender o resultado desejado. O resultado está *codificado* ali, mas não é tão claro porque fica nublado pelos detalhes de *como* chegamos lá.

A `foo(..)` anterior é considerada mais legível, porque a desestruturação esconde os detalhes desnecessários de *como* gerenciar as entradas dos parâmetros; o leitor fica livre para focar só no *que* faremos com esses parâmetros. Essa é claramente a preocupação mais importante, então é nela que o leitor deveria estar focado para entender o código o mais completamente possível.

Sempre que possível, e em qualquer grau que nossa linguagem e nossas bibliotecas/frameworks permitirem, **deveríamos buscar código declarativo e autoexplicativo.**

## Argumentos nomeados

Assim como podemos desestruturar parâmetros de array, podemos desestruturar parâmetros de objeto:

```js
function foo( {x,y} = {} ) {
    console.log( x, y );
}

foo( {
    y: 3
} );                    // undefined 3
```

Passamos um objeto como o único argumento, e ele é desestruturado em duas variáveis de parâmetro separadas, `x` e `y`, às quais são atribuídos os valores das propriedades correspondentes do objeto passado. Não importou que a propriedade `x` não estivesse no objeto; ela simplesmente acabou como uma variável com `undefined`, como você esperaria.

Mas a parte da desestruturação de parâmetro de objeto que eu quero que você observe é o objeto passado para `foo(..)`.

Numa chamada normal como `foo(undefined,3)`, a posição é usada para mapear do argumento para o parâmetro; colocamos o `3` na segunda posição para que ele seja atribuído a um parâmetro `y`. Mas nesse novo tipo de local de chamada, em que a desestruturação de parâmetros está envolvida, uma simples propriedade de objeto indica a qual parâmetro (`y`) o valor do argumento `3` deve ser atribuído.

Não tivemos que dar conta de `x` *naquele* local de chamada porque, na prática, não nos importávamos com `x`. Simplesmente o omitimos, em vez de ter que fazer algo distrativo como passar `undefined` como marcador de posição.

Algumas linguagens têm um recurso explícito para isso: argumentos nomeados. Em outras palavras, no local da chamada, rotular um valor de entrada para indicar a qual parâmetro ele mapeia. JavaScript não tem argumentos nomeados, mas a desestruturação de parâmetro de objeto é a melhor coisa seguinte.

Outro benefício relacionado à FP de usar desestruturação de objeto para passar potencialmente múltiplos argumentos é que uma função que aceita apenas um parâmetro (o objeto) é muito mais fácil de compor com a saída única de outra função. Muito mais sobre isso no [Capítulo 4](ch4.md).

### Parâmetros sem ordem

Outro benefício-chave é que argumentos nomeados, por serem especificados como propriedades de objeto, não são fundamentalmente ordenados. Isso significa que podemos especificar entradas na ordem que quisermos:

```js
function foo( {x,y} = {} ) {
    console.log( x, y );
}

foo( {
    y: 3
} );                    // undefined 3
```

Estamos pulando o parâmetro `x` simplesmente omitindo-o. Ou poderíamos especificar um argumento `x` se nos importássemos, mesmo listando-o depois de `y` no literal de objeto. O local da chamada não é mais poluído por marcadores de posição ordenados como `undefined` para pular um parâmetro.

Argumentos nomeados são muito mais flexíveis, e atraentes do ponto de vista da legibilidade, especialmente quando a função em questão pode receber três, quatro ou mais entradas.

**Dica:** Se esse estilo de argumentos de função parece útil ou interessante para você, dê uma olhada na cobertura da minha [biblioteca FPO no Apêndice C](apC.md/#bônus-fpo).

## Saída de função

Vamos desviar nossa atenção das entradas de uma função para a saída dela.

Em JavaScript, funções sempre retornam um valor. Estas três funções têm comportamento de `return` idêntico:

```js
function foo() {}

function bar() {
    return;
}

function baz() {
    return undefined;
}
```

O valor `undefined` é implicitamente `return`ado se você não tiver um `return` ou se tiver só um `return;` vazio.

Mas mantendo o máximo possível do espírito da definição de função da FP — usar funções e não procedimentos — nossas funções deveriam sempre ter saídas, o que significa que deveriam `return`ar explicitamente um valor, e normalmente não `undefined`.

Uma instrução `return` só pode retornar um único valor. Então, se sua função precisa retornar múltiplos valores, sua única opção viável é juntá-los num valor composto, como um array ou um objeto:

```js
function foo() {
    var retValue1 = 11;
    var retValue2 = 31;
    return [ retValue1, retValue2 ];
}
```

Depois, vamos atribuir `x` e `y` a partir de dois itens respectivos do array que volta de `foo()`:

```js
var [ x, y ] = foo();
console.log( x + y );           // 42
```

Juntar múltiplos valores num array (ou objeto) para retornar, e depois desestruturar esses valores de volta em atribuições distintas, é um jeito de expressar de forma transparente múltiplas saídas de uma função.

**Dica:** Eu seria negligente se não sugerisse que você tirasse um momento para considerar se uma função que precisa de múltiplas saídas poderia ser refatorada para evitar isso, talvez separada em duas ou mais funções menores de propósito único. Às vezes isso será possível, às vezes não; mas você pelo menos deveria considerar.

### Retornos antecipados

A instrução `return` não serve só para retornar um valor de uma função. Ela também é uma estrutura de controle de fluxo; encerra a execução da função naquele ponto. Uma função com múltiplas instruções `return` tem, portanto, múltiplos pontos de saída possíveis, o que significa que pode ser mais difícil ler uma função para entender seu comportamento de saída se houver muitos caminhos que possam produzir essa saída.

Considere:

```js
function foo(x) {
    if (x > 10) return x + 1;

    var y = x / 2;

    if (y > 3) {
        if (x % 2 == 0) return x;
    }

    if (y > 1) return y;

    return x;
}
```

Quiz rápido: sem trapacear rodando esse código no navegador, o que `foo(2)` retorna? E `foo(4)`? E `foo(8)`? E `foo(12)`?

Quão confiante você está nas suas respostas? Quanto imposto mental você pagou para chegar a elas? Eu errei nas duas primeiras vezes que tentei pensar nisso, e fui eu que escrevi!

Acho que parte do problema de legibilidade aqui é que estamos usando `return` não só para retornar valores diferentes, mas também como uma construção de controle de fluxo para encerrar a execução de uma função mais cedo em certos casos. Obviamente existem jeitos melhores de escrever esse controle de fluxo (a lógica `if` etc.), mas também acho que existem jeitos de tornar os caminhos de saída mais óbvios.

**Nota:** As respostas do quiz são `2`, `2`, `8` e `13`.

Considere esta versão do código:

```js
function foo(x) {
    var retValue;

    if (retValue == undefined && x > 10) {
        retValue = x + 1;
    }

    var y = x / 2;

    if (y > 3) {
        if (retValue == undefined && x % 2 == 0) {
            retValue = x;
        }
    }

    if (retValue == undefined && y > 1) {
        retValue = y;
    }

    if (retValue == undefined) {
        retValue = x;
    }

    return retValue;
}
```

Esta versão é inquestionavelmente mais verbosa. Mas eu argumentaria que a lógica é um pouco mais simples de acompanhar, porque toda ramificação em que `retValue` pode ser definido é *protegida* pela condição que verifica se ele já foi definido.

Em vez de `return`ar da função mais cedo, usamos controle de fluxo normal (lógica `if`) para determinar a atribuição de `retValue`. No final, simplesmente `return retValue`.

Não estou dizendo incondicionalmente que você deveria sempre ter um único `return`, ou que nunca deveria fazer `return`s antecipados, mas acho que você deveria ter cuidado com a parte de controle de fluxo do `return` criando mais implicitismo nas definições das suas funções. Tente descobrir o jeito mais explícito de expressar a lógica; muitas vezes esse será o melhor jeito.

### Saídas não `return`adas

Uma técnica que você provavelmente já usou na maior parte do código que escreveu, e talvez nem tenha pensado muito nisso, é fazer uma função produzir parte ou todos os seus valores simplesmente alterando variáveis fora dela mesma.

Lembra da nossa função <code>f(x) = 2x<sup>2</sup> + 3</code> de mais cedo no capítulo? Poderíamos tê-la definido assim em JS:

```js
var y;

function f(x) {
    y = (2 * Math.pow( x, 2 )) + 3;
}

f( 2 );

y;                      // 11
```

Sei que este é um exemplo bobo; poderíamos facilmente ter `return`ado o valor em vez de defini-lo em `y` de dentro da função:

```js
function f(x) {
    return (2 * Math.pow( x, 2 )) + 3;
}

var y = f( 2 );

y;                      // 11
```

Ambas as funções realizam a mesma tarefa, então existe algum motivo para preferirmos uma versão à outra? **Sim, com certeza.**

Um jeito de explicar a diferença é que o `return` da última versão sinaliza uma saída explícita, enquanto a atribuição a `y` na primeira é uma saída implícita. Você talvez já tenha alguma intuição que te guia nesses casos; normalmente, desenvolvedores preferem padrões explícitos a implícitos.

Mas alterar uma variável num escopo externo, como fizemos com a atribuição a `y` dentro de `foo(..)`, é só um jeito de conseguir uma saída implícita. Um exemplo mais sutil é fazer mudanças em valores não locais por referência.

Considere:

```js
function sum(list) {
    var total = 0;
    for (let i = 0; i < list.length; i++) {
        if (!list[i]) list[i] = 0;

        total = total + list[i];
    }

    return total;
}

var nums = [ 1, 3, 9, 27, , 84 ];

sum( nums );            // 124
```

A saída mais óbvia dessa função é a soma `124`, que `return`amos explicitamente. Mas você percebe a outra saída? Experimente esse código e depois inspecione o array `nums`. Agora você percebe a diferença?

Em vez de um slot vazio com valor `undefined` na posição `4`, agora há um `0`. A operação aparentemente inofensiva `list[i] = 0` acabou afetando o valor do array do lado de fora, mesmo tendo operado sobre uma variável local de parâmetro, `list`.

Por quê? Porque `list` guarda uma cópia de referência da referência de `nums`, não uma cópia de valor do array `[1,3,9,..]`. JavaScript usa referências e cópias de referência para arrays, objetos e funções, então podemos criar uma saída acidental da nossa função com muita facilidade.

Essa saída implícita de função tem um nome especial no mundo da FP: efeitos colaterais. E uma função que *não tem efeitos colaterais* também tem um nome especial: função pura. Vamos falar muito mais sobre isso no [Capítulo 5](ch5.md), mas a moral da história é que vamos querer preferir funções puras e evitar efeitos colaterais sempre que possível.

## Funções de funções

Funções podem receber e retornar valores de qualquer tipo. Uma função que recebe ou retorna um ou mais valores de outras funções tem o nome especial: função de ordem superior.

Considere:

```js
function forEach(list,fn) {
    for (let v of list) {
        fn( v );
    }
}

forEach( [1,2,3,4,5], function each(val){
    console.log( val );
} );
// 1 2 3 4 5
```

`forEach(..)` é uma função de ordem superior porque recebe uma função como argumento.

Uma função de ordem superior também pode produzir outra função, como:

```js
function foo() {
    return function inner(msg){
        return msg.toUpperCase();
    };
}

var f = foo();

f( "Hello!" );          // HELLO!
```

`return` não é o único jeito de "produzir" uma função interna:

```js
function foo() {
    return bar( function inner(msg){
        return msg.toUpperCase();
    } );
}

function bar(func) {
    return func( "Hello!" );
}

foo();                  // HELLO!
```

Funções que tratam outras funções como valores são, por definição, funções de ordem superior. Quem faz FP escreve essas o tempo todo!

### Mantendo o escopo

Uma das coisas mais poderosas de toda a programação, e especialmente da FP, é como uma função se comporta quando está dentro do escopo de outra função. Quando a função interna faz referência a uma variável da função externa, isso se chama closure.

Definido de forma pragmática:

> Closure é quando uma função lembra e acessa variáveis de fora do seu próprio escopo, mesmo quando essa função é executada num escopo diferente.

Considere:

```js
function foo(msg) {
    var fn = function inner(){
        return msg.toUpperCase();
    };

    return fn;
}

var helloFn = foo( "Hello!" );

helloFn();              // HELLO!
```

A variável de parâmetro `msg` no escopo de `foo(..)` é referenciada dentro da função interna. Quando `foo(..)` é executada e a função interna é criada, ela captura o acesso à variável `msg` e mantém esse acesso mesmo depois de ser `return`ada.

Uma vez que temos `helloFn`, uma referência à função interna, `foo(..)` já terminou e pareceria que seu escopo deveria ter ido embora, o que significaria que a variável `msg` não existiria mais. Mas isso não acontece, porque a função interna tem um closure sobre `msg` que a mantém viva. A variável `msg` capturada sobrevive enquanto a função interna (agora referenciada por `helloFn`, num escopo diferente) continuar existindo.

Vamos ver mais alguns exemplos de closure em ação:

```js
function person(name) {
    return function identify(){
        console.log( `I am ${name}` );
    };
}

var fred = person( "Fred" );
var susan = person( "Susan" );

fred();                 // I am Fred
susan();                // I am Susan
```

A função interna `identify()` tem closure sobre o parâmetro `name`.

O acesso que o closure habilita não se restringe a meramente ler o valor original da variável — não é só um instantâneo, mas sim um vínculo vivo. Você pode atualizar o valor, e esse novo estado atual continua lembrado até o próximo acesso:

```js
function runningCounter(start) {
    var val = start;

    return function current(increment = 1){
        val = val + increment;
        return val;
    };
}

var score = runningCounter( 0 );

score();                // 1
score();                // 2
score( 13 );            // 15
```

**Atenção:** Por motivos que vamos explorar com mais profundidade mais adiante no livro, este exemplo de usar closure para lembrar um estado que muda (`val`) é provavelmente algo que você vai querer evitar quando possível.

Se você tem uma operação que precisa de duas entradas, sendo que uma você já conhece agora e a outra será especificada depois, pode usar closure para lembrar a primeira entrada:

```js
function makeAdder(x) {
    return function sum(y){
        return x + y;
    };
}

// we already know `10` and `37` as first inputs, respectively
var addTo10 = makeAdder( 10 );
var addTo37 = makeAdder( 37 );

// later, we specify the second inputs
addTo10( 3 );           // 13
addTo10( 90 );          // 100

addTo37( 13 );          // 50
```

Normalmente, uma função `sum(..)` receberia tanto uma entrada `x` quanto uma `y` para somá-las. Mas neste exemplo recebemos e lembramos (via closure) o(s) valor(es) de `x` primeiro, enquanto o(s) valor(es) de `y` são especificados separadamente depois.

**Nota:** Essa técnica de especificar entradas em chamadas de função sucessivas é muito comum em FP, e vem em duas formas: aplicação parcial e currying. Vamos mergulhar nelas mais a fundo no [Capítulo 3](ch3.md/#alguns-agora-outros-depois).

Claro, como funções são só valores em JS, podemos lembrar valores de função via closure:

```js
function formatter(formatFn) {
    return function inner(str){
        return formatFn( str );
    };
}

var lower = formatter( function formatting(v){
    return v.toLowerCase();
} );

var upperFirst = formatter( function formatting(v){
    return v[0].toUpperCase() + v.substr( 1 ).toLowerCase();
} );

lower( "WOW" );             // wow
upperFirst( "hello" );      // Hello
```

Em vez de distribuir/repetir a lógica de `toUpperCase()` e `toLowerCase()` por todo o nosso código, a FP nos incentiva a criar funções simples que encapsulam — um jeito elegante de dizer "embrulham" — esse comportamento.

Especificamente, criamos duas funções unárias simples, `lower(..)` e `upperFirst(..)`, porque essas funções serão muito mais fáceis de conectar para trabalhar com outras funções no resto do nosso programa.

**Dica:** Você percebeu como `upperFirst(..)` poderia ter usado `lower(..)`?

Vamos usar closure intensamente ao longo do resto do texto. Pode ser que seja a prática fundamental mais importante de toda a FP, se não da programação como um todo. Garanta que você esteja realmente confortável com ela!

## Sintaxe

Antes de seguirmos adiante neste aquecimento sobre funções, vamos tirar um momento para discutir a sintaxe delas.

Mais do que muitas outras partes deste texto, as discussões nesta seção são em grande parte opinião e preferência, seja você concorde com as visões apresentadas aqui ou adote as opostas. Essas ideias são altamente subjetivas, embora muitas pessoas pareçam sentir-se bastante categóricas a respeito delas.

No fim, quem decide é você.

### O que há em um nome?

Falando sintaticamente, declarações de função exigem a inclusão de um nome:

```js
function helloMyNameIs() {
    // ..
}
```

Mas expressões de função podem vir tanto na forma nomeada quanto na anônima:

```js
foo( function namedFunctionExpr(){
    // ..
} );

bar( function(){    // <-- look, no name!
    // ..
} );
```

A propósito, o que exatamente queremos dizer com anônima? Especificamente, funções têm uma propriedade `name` que guarda o valor de string do nome dado à função sintaticamente, como `"helloMyNameIs"` ou `"namedFunctionExpr"`. Essa propriedade `name` é usada mais notavelmente pelo console/ferramentas de desenvolvedor do seu ambiente JS para listar a função quando ela participa de um stack trace (normalmente de uma exceção).

Funções anônimas geralmente são exibidas como `(anonymous function)`.

Se você já teve que depurar um programa JS a partir de nada além de um stack trace de exceção, provavelmente sentiu a dor de ver `(anonymous function)` aparecer linha após linha. Essa listagem não dá ao desenvolvedor pista alguma sobre o caminho de onde veio a exceção. Não está fazendo favor nenhum ao desenvolvedor.

Se você nomear suas expressões de função, o nome é sempre usado. Então, se você usar um bom nome como `handleProfileClicks` em vez de `foo`, vai obter stack traces muito mais úteis.

A partir do ES6, expressões de função anônimas são, em certos casos, auxiliadas por *inferência de nome*. Considere:

```js
var x = function(){};

x.name;         // x
```

Se o motor consegue adivinhar qual nome você *provavelmente* quer que a função tenha, ele simplesmente o usa.

Mas cuidado: nem todas as formas sintáticas se beneficiam da inferência de nome. Provavelmente o lugar mais comum em que uma expressão de função aparece é como argumento de uma chamada de função:

```js
function foo(fn) {
    console.log( fn.name );
}

var x = function(){};

foo( x );               // x
foo( function(){} );    //
```

Quando o nome não pode ser inferido pela sintaxe ao redor imediata, ele permanece uma string vazia. Uma função dessas será reportada como `(anonymous function)` num stack trace, caso ocorra.

Existem outros benefícios em uma função ser nomeada além da questão de depuração. Primeiro, o nome sintático (também chamado de nome léxico) é útil para autorreferência interna. A autorreferência é necessária para recursão (tanto síncrona quanto assíncrona) e também ajuda com manipuladores de eventos.

Considere estes diferentes cenários:

```js
// sync recursion:
function findPropIn(propName,obj) {
    if (obj == undefined || typeof obj != "object") return;

    if (propName in obj) {
        return obj[propName];
    }
    else {
        for (let prop of Object.keys( obj )) {
            let ret = findPropIn( propName, obj[prop] );
            if (ret !== undefined) {
                return ret;
            }
        }
    }
}
```

```js
// async recursion:
setTimeout( function waitForIt(){
    // does `it` exist yet?
    if (!o.it) {
        // try again later
        setTimeout( waitForIt, 100 );
    }
}, 100 );
```

```js
// event handler unbinding
document.getElementById( "onceBtn" )
    .addEventListener( "click", function handleClick(evt){
        // unbind event
        evt.target.removeEventListener( "click", handleClick, false );

        // ..
    }, false );
```

Em todos esses casos, o nome léxico da função nomeada foi uma autorreferência útil e confiável de dentro dela mesma.

Além disso, mesmo em casos simples com funções de uma linha só, nomeá-las tende a tornar o código mais autoexplicativo e, portanto, mais fácil de ler para quem nunca o leu antes:

```js
people.map( function getPreferredName(person){
    return person.nicknames[0] || person.firstName;
} )
// ..
```

O nome de função `getPreferredName(..)` diz ao leitor algo sobre o que a operação de mapeamento pretende fazer que não é de todo óbvio só pelo código dela. Esse rótulo de nome ajuda o código a ser mais legível.

Outro lugar em que expressões de função anônimas são comuns é com expressões de função imediatamente invocadas (IIFEs):

```js
(function(){

    // look, I'm an IIFE!

})();
```

Você praticamente nunca vê IIFEs usando nomes para suas expressões de função, mas deveriam. Por quê? Por todos os mesmos motivos que acabamos de ver: depuração de stack trace, autorreferência confiável e legibilidade. Se você não conseguir bolar nenhum outro nome para sua IIFE, pelo menos use a palavra IIFE:

```js
(function IIFE(){

    // You already knew I was an IIFE!

})();
```

Onde quero chegar é que existem múltiplos motivos pelos quais **funções nomeadas são sempre preferíveis a funções anônimas.** Na verdade, eu iria tão longe a ponto de dizer que basicamente nunca existe um caso em que uma função anônima seja mais preferível. Elas simplesmente não têm vantagem alguma sobre suas contrapartes nomeadas.

É incrivelmente fácil escrever funções anônimas, porque é um nome a menos ao qual temos que dedicar nossa atenção mental para bolar.

Vou ser honesto: sou tão culpado disso quanto qualquer um. Não gosto de me debater com nomes. Os primeiros nomes que penso para uma função geralmente são ruins. Tenho que revisitar a nomeação de novo e de novo. Preferiria muito mais simplesmente desistir com uma boa e velha expressão de função anônima.

Mas estamos trocando facilidade de escrita por dor de leitura. Esse não é um bom trade-off. Ser preguiçoso ou pouco criativo a ponto de não querer bolar nomes para suas funções é uma desculpa comum demais, mas fraca, para usar funções anônimas.

**Dê nome a cada uma das funções.** E se você ficar ali travado, incapaz de bolar um bom nome para alguma função que escreveu, eu sugeriria fortemente que você ainda não entende plenamente o propósito dessa função — ou que ela é ampla ou abstrata demais. Você precisa voltar e reprojetar a função até isso ficar mais claro. E a essa altura, um nome ficará mais aparente.

Na minha prática, se não tenho um bom nome para usar numa função, eu a nomeio `TODO` inicialmente. Tenho certeza de que pelo menos vou pegar isso depois, quando procurar por comentários "TODO" antes de commitar o código.

Posso testemunhar pela minha própria experiência que, na luta para nomear algo bem, eu geralmente acabei entendendo aquilo melhor, depois, e muitas vezes até refatorei seu design para melhorar a legibilidade e a manutenibilidade.

Esse investimento de tempo vale muito a pena.

### Funções sem `function`

Até agora estivemos usando a sintaxe canônica completa para funções. Mas você sem dúvida também já ouviu todo o burburinho em torno da sintaxe de função de seta `=>` do ES6.

Compare:

```js
people.map( function getPreferredName(person){
    return person.nicknames[0] || person.firstName;
} );

// vs.

people.map( person => person.nicknames[0] || person.firstName );
```

Uau.

A palavra-chave `function` sumiu, e também `return`, os parênteses (`( )`), as chaves (`{ }`) e o ponto e vírgula mais interno (`;`). No lugar de tudo isso, usamos um tal símbolo de seta gorda (`=>`).

Mas tem outra coisa que omitimos. Você percebeu? O nome da função, `getPreferredName`.

Isso mesmo; funções de seta `=>` são lexicalmente anônimas; não há jeito de fornecer sintaticamente um nome a elas. Seus nomes podem ser inferidos como nas funções regulares, mas, de novo, o caso mais comum de valores de expressão de função passados como argumentos não recebe nenhuma ajuda desse jeito. Que droga.

Se `person.nicknames` não estiver definido por algum motivo, uma exceção será lançada, o que significa que essa `(anonymous function)` estará no topo do stack trace. Eca.

Honestamente, o anonimato das funções de seta `=>` é uma `=>` punhalada no coração, para mim. Não consigo tolerar a perda da nomeação. É mais difícil de ler, mais difícil de depurar e impossível de autorreferenciar.

Mas se isso não fosse ruim o bastante, o outro tapa na cara é que existe um monte de variações sintáticas sutis pelas quais você precisa atravessar se tiver cenários diferentes para a definição da sua função. Não vou cobrir todas elas em detalhe aqui, mas, brevemente:

```js
people.map( person => person.nicknames[0] || person.firstName );

// multiple parameters? need ( )
people.map( (person,idx) => person.nicknames[0] || person.firstName );

// parameter destructuring? need ( )
people.map( ({ person }) => person.nicknames[0] || person.firstName );

// parameter default? need ( )
people.map( (person = {}) => person.nicknames[0] || person.firstName );

// returning an object? need ( )
people.map( person =>
    ({ preferredName: person.nicknames[0] || person.firstName })
);
```

O argumento para o entusiasmo em torno de `=>` no mundo da FP é principalmente que ela segue quase exatamente a notação matemática para funções, especialmente em linguagens FP como Haskell. A forma da sintaxe de função de seta `=>` comunica matematicamente.

Cavando ainda mais fundo, eu sugeriria que o argumento a favor de `=>` é que, usando uma sintaxe muito mais leve, reduzimos as fronteiras visuais entre funções, o que nos deixa usar expressões de função simples quase como usaríamos expressões preguiçosas — outra favorita de quem faz FP.

Acho que a maioria dos praticantes de FP vai dispensar as preocupações que estou compartilhando. Eles amam funções anônimas e amam economizar sintaxe. Mas, como disse antes: você decide.

**Nota:** Embora eu não prefira usar `=>` na prática no meu código de produção, elas são úteis em explorações rápidas de código. Além disso, vamos usar funções de seta em muitos lugares ao longo do resto deste livro — especialmente quando apresentarmos utilitários típicos de FP — onde a concisão é preferida para otimizar o espaço físico limitado nos trechos de código. Tire suas próprias conclusões sobre se essa abordagem tornará seu próprio código pronto para produção mais ou menos legível.

## O que é `this`?

Se você não está familiarizado com as regras de vinculação de `this` em JavaScript, recomendo dar uma olhada no meu livro *You Don't Know JS: this & Object Prototypes*. Para os propósitos desta seção, vou presumir que você sabe como `this` é determinado numa chamada de função (uma das quatro regras). Mas, mesmo que você ainda esteja confuso sobre *this*, a boa notícia é que vamos concluir que você não deveria usar `this` se está tentando fazer FP.

**Nota:** Estamos abordando um tópico sobre o qual, no fim, vamos concluir que não deveríamos usar. Por quê!? Porque o tópico de `this` tem implicações para outros tópicos cobertos mais adiante neste livro. Por exemplo, nossas noções de pureza de função são impactadas pelo fato de `this` ser essencialmente uma entrada implícita para uma função (veja o [Capítulo 5](ch5.md)). Além disso, nossa perspectiva sobre `this` afeta se escolhemos métodos de array (`arr.map(..)`) em vez de utilitários independentes (`map(..,arr)`) (veja o [Capítulo 9](ch9.md)). Entender `this` é essencial para entender por que `this` realmente *não* deveria fazer parte da sua FP!

As `function`s de JavaScript têm uma palavra-chave `this` que é automaticamente vinculada por chamada de função. A palavra-chave `this` pode ser descrita de muitos jeitos diferentes, mas prefiro dizer que ela fornece um contexto de objeto para a função rodar contra.

`this` é uma entrada implícita de parâmetro para sua função.

Considere:

```js
function sum() {
    return this.x + this.y;
}

var context = {
    x: 1,
    y: 2
};

sum.call( context );        // 3

context.sum = sum;
context.sum();              // 3

var s = sum.bind( context );
s();                        // 3
```

Claro, se `this` pode ser entrada numa função implicitamente, o mesmo contexto de objeto poderia ser enviado como um argumento explícito:

```js
function sum(ctx) {
    return ctx.x + ctx.y;
}

var context = {
    x: 1,
    y: 2
};

sum( context );
```

Mais simples. E esse tipo de código será muito mais fácil de lidar em FP. É muito mais fácil conectar múltiplas funções juntas, ou usar qualquer uma das outras técnicas de manipulação de entradas que veremos no próximo capítulo, quando as entradas são sempre explícitas. Fazê-las com entradas implícitas como `this` varia de desajeitado a quase impossível, dependendo do cenário.

Existem outros truques que podemos aproveitar num sistema baseado em `this`, incluindo delegação de protótipo (também coberta em detalhe em *You Don't Know JS: this & Object Prototypes*):

```js
var Auth = {
    authorize() {
        var credentials = `${this.username}:${this.password}`;
        this.send( credentials, resp => {
            if (resp.error) this.displayError( resp.error );
            else this.displaySuccess();
        } );
    },
    send(/* .. */) {
        // ..
    }
};

var Login = Object.assign( Object.create( Auth ), {
    doLogin(user,pw) {
        this.username = user;
        this.password = pw;
        this.authorize();
    },
    displayError(err) {
        // ..
    },
    displaySuccess() {
        // ..
    }
} );

Login.doLogin( "fred", "123456" );
```

**Nota:** `Object.assign(..)` é um utilitário ES6+ para fazer uma cópia de atribuição rasa de propriedades de um ou mais objetos de origem para um único objeto de destino: `Object.assign( target, source1, ... )`.

Caso você esteja tendo dificuldade em analisar o que esse código faz: temos dois objetos separados, `Login` e `Auth`, em que `Login` realiza delegação de protótipo para `Auth`. Por meio da delegação e do compartilhamento implícito do contexto `this`, esses dois objetos praticamente se compõem durante a chamada `this.authorize()`, de modo que propriedades/métodos em `this` são compartilhados dinamicamente com a função `Auth.authorize(..)`.

*Esse* código não se encaixa em vários princípios da FP por uma variedade de motivos, mas um dos problemas óbvios é o compartilhamento implícito de `this`. Poderíamos ser mais explícitos quanto a isso e manter o código mais próximo do estilo amigável à FP:

```js
// ..

authorize(ctx) {
    var credentials = `${ctx.username}:${ctx.password}`;
    Auth.send( credentials, function onResp(resp){
        if (resp.error) ctx.displayError( resp.error );
        else ctx.displaySuccess();
    } );
}

// ..

doLogin(user,pw) {
    Auth.authorize( {
        username: user,
        password: pw
    } );
}

// ..
```

Da minha perspectiva, o problema não está em usar objetos para organizar comportamento. Está em tentarmos usar entrada implícita em vez de sermos explícitos quanto a ela. Quando estou com meu chapéu de FP, quero deixar as coisas de `this` na prateleira.

## Resumo

Funções são poderosas.

Mas sejamos claros sobre o que é uma função. Não é só uma coleção de instruções/operações. Especificamente, uma função precisa de uma ou mais entradas (idealmente, só uma!) e uma saída.

Funções dentro de funções podem ter closure sobre variáveis externas e lembrá-las para depois. Esse é um dos conceitos mais importantes de toda a programação, e um alicerce fundamental da FP.

Cuidado com funções anônimas, especialmente funções de seta `=>`. Elas são convenientes de escrever, mas transferem o custo do autor para o leitor. A razão inteira de estarmos estudando FP aqui é escrever código mais legível, então não se apresse tanto a pular nessa onda.

Não use funções que conhecem `this`. Simplesmente não use.

Você agora deveria estar desenvolvendo uma perspectiva clara e colorida na sua mente sobre o que *função* significa em Programação Funcional. Está na hora de começar a domar funções para fazê-las interoperar, e o próximo capítulo te ensina uma variedade de técnicas críticas que você vai precisar pelo caminho.
