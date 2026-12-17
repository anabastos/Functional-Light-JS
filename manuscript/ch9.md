# Functional-Light JavaScript
# Capítulo 9: Operações em Lista

> *Se você sabe fazer algo incrível, continue fazendo isso repetidamente.*

Já vimos, mais cedo no texto, várias referências rápidas a alguns utilitários que agora queremos examinar bem de perto: `map(..)`, `filter(..)` e `reduce(..)`. Em JavaScript, esses utilitários costumam ser usados como métodos do protótipo de array (também chamado de "lista"), então é natural nos referirmos a eles como operações de array ou de lista.

Antes de falar dos métodos de array específicos, queremos examinar conceitualmente para que servem essas operações. Neste capítulo é igualmente importante entender *por que* as operações em lista importam e *como* elas funcionam. Chegue a este capítulo com esse detalhe em mente.

A grande maioria das ilustrações comuns dessas operações, tanto fora deste livro quanto aqui no capítulo, mostra tarefas triviais feitas em listas de valores (tipo dobrar cada número de um array); é um jeito barato e fácil de passar a ideia.

Mas não passe batido por esses exemplos simples e perca o ponto mais profundo. Parte do valor mais importante de FP em entender operações em lista vem de conseguir modelar uma sequência de tarefas — uma série de instruções que, de outra forma, não *pareceria* uma lista — como uma operação em lista, em vez de executá-las uma a uma.

Isso não é só um truque para escrever código mais enxuto. O que queremos é sair do estilo imperativo e ir para o declarativo, deixar os padrões de código mais facilmente reconhecíveis e, portanto, mais legíveis.

Mas tem algo **ainda mais importante para captar**. Com código imperativo, cada resultado intermediário de um conjunto de cálculos fica guardado em variável(is) por atribuição. Quanto mais desses padrões imperativos o seu código usa, mais difícil fica verificar que não há erros — na lógica, na mutação acidental de valores ou em causas/efeitos colaterais escondidos à espreita.

Ao encadear e/ou compor operações em lista, os resultados intermediários são rastreados implicitamente e, em grande parte, protegidos desses perigos.

**Nota:** Mais do que nos capítulos anteriores, para manter os muitos trechos de código a seguir o mais curtos possível, vamos usar bastante a forma ES6 `=>`. Mas meu [conselho sobre `=>` do Capítulo 2](ch2.md/#funções-sem-function) continua valendo para código em geral.

## Processamento de listas não-FP

Como um preâmbulo rápido para a discussão deste capítulo, quero destacar algumas operações que podem parecer relacionadas a arrays de JavaScript e a operações em lista de FP, mas que não são. Elas não serão cobertas aqui, porque não são consistentes com as boas práticas gerais de FP:

* `forEach(..)`
* `some(..)`
* `every(..)`

`forEach(..)` é um auxiliar de iteração, mas foi projetado para que cada chamada de função opere com efeitos colaterais; você provavelmente já imagina por que isso não é uma operação em lista de FP endossada para a nossa discussão!

`some(..)` e `every(..)` até incentivam o uso de funções puras (especificamente, funções predicado como `filter(..)` espera), mas inevitavelmente reduzem uma lista a um resultado `true`/`false`, essencialmente como uma busca ou casamento. Esses dois utilitários não se encaixam bem no molde de como queremos modelar nosso código com FP, então vamos deixá-los de fora aqui.

## Mapeamento

Vamos começar nossa exploração das operações em lista de FP com uma das mais básicas e fundamentais: `map(..)`.

Um mapeamento é uma transformação de um valor para outro valor. Por exemplo, se você começa com o número `2` e multiplica por `3`, você o mapeou para `6`. É importante notar que não estamos falando de transformação de mapeamento implicando mutação *no próprio lugar* nem reatribuição; em vez disso, estamos olhando para como a transformação de mapeamento projeta um novo valor de um lugar para o outro.

Em outras palavras:

```js
var x = 2, y;

// transformation / projection
y = x * 3;

// mutation / reassignment
x = x * 3;
```

Se definirmos uma função para essa multiplicação por `3`, essa função age como uma função de mapeamento (transformadora):

```js
var multipleBy3 = v => v * 3;

var x = 2, y;

// transformation / projection
y = multiplyBy3( x );
```

Podemos estender naturalmente o mapeamento de uma transformação de valor único para uma coleção de valores. `map(..)` é uma operação que transforma todos os valores de uma lista enquanto os projeta para uma nova lista:

<p align="center">
    <img src="images/fig9.png" width="50%">
</p>

Para implementar `map(..)`:

```js
function map(mapperFn,arr) {
    var newList = [];

    for (let [idx,v] of arr.entries()) {
        newList.push(
            mapperFn( v, idx, arr )
        );
    }

    return newList;
}
```

**Nota:** A ordem dos parâmetros `mapperFn, arr` pode parecer invertida no começo, mas essa convenção é bem mais comum em bibliotecas de FP porque torna esses utilitários mais fáceis de compor (com currying).

A `mapperFn(..)` recebe naturalmente o item da lista a mapear/transformar, mas também um `idx` e o `arr`. Fazemos isso para manter consistência com o `map(..)` nativo de array. Essas informações extras podem ser muito úteis em alguns casos.

Mas em outros casos você pode querer usar uma `mapperFn(..)` que receba só o item da lista, porque os argumentos extras podem mudar o comportamento dela. No [Capítulo 3, "Tudo por um"](ch3.md/#todos-por-um), apresentamos `unary(..)`, que limita uma função a aceitar um único argumento (não importa quantos sejam passados).

Lembre do [exemplo do Capítulo 3](ch3.md/#user-content-mapunary) sobre limitar `parseInt(..)` a um único argumento para usá-lo com segurança como `mapperFn(..)`, que também podemos usar com o `map(..)` independente:

```js
map( ["1","2","3"], unary( parseInt ) );
// [1,2,3]
```

**Nota:** As operações do protótipo de array do JavaScript (`map(..)`, `filter(..)` e `reduce(..)`) aceitam todas um último argumento opcional para servir de vínculo `this` da função. Como discutimos no [Capítulo 2, "O que é this?"](ch2.md/#o-que-é-this), código baseado em `this` deve em geral ser evitado sempre que possível, para ficar consistente com as boas práticas de FP. Por isso, nossas implementações de exemplo neste capítulo não dão suporte a esse recurso de vínculo de `this`.

Além das óbvias operações numéricas ou de string que você poderia fazer numa lista desses respectivos tipos de valor, aqui vão outros exemplos de operações de mapeamento. Podemos usar `map(..)` para transformar uma lista de funções numa lista dos valores de retorno delas:

```js
var one = () => 1;
var two = () => 2;
var three = () => 3;

[one,two,three].map( fn => fn() );
// [1,2,3]
```

Ou podemos primeiro transformar uma lista de funções compondo cada uma delas com outra função, e depois executá-las:

```js
var increment = v => ++v;
var decrement = v => --v;
var square = v => v * v;

var double = v => v * 2;

[increment,decrement,square]
.map( fn => compose( fn, double ) )
.map( fn => fn( 3 ) );
// [7,5,36]
```

Algo interessante de observar sobre `map(..)`: normalmente assumiríamos que a lista é processada da esquerda para a direita, mas não há nada no conceito de `map(..)` que realmente exija isso. Cada transformação deve ser independente de todas as outras transformações.

Mapeamento em sentido geral poderia até ser paralelizado num ambiente que dê suporte a isso, o que, para uma lista grande, poderia melhorar drasticamente o desempenho. Não vemos o JavaScript fazer isso de fato porque nada exige que você passe uma função pura como `mapperFn(..)`, mesmo que você **devesse**. Se você passasse uma função impura e o JS executasse chamadas diferentes em ordens diferentes, isso viraria uma bagunça rapidinho.

Mesmo que, teoricamente, as operações de mapeamento individuais sejam independentes, o JS tem que assumir que não são. Uma pena.

### Síncrono vs. assíncrono

As operações em lista que discutimos neste capítulo operam todas de forma síncrona sobre uma lista de valores que já estão todos presentes; o `map(..)` como concebido aqui é uma operação *eager* (imediata). Mas outra forma de pensar na função de mapeamento é como um handler de evento que é invocado a cada novo valor encontrado na lista.

Imagine algo fictício como isto:

```js
var newArr = arr.map();

arr.addEventListener( "value", multiplyBy3 );
```

Agora, sempre que um valor é adicionado a `arr`, o handler de evento `multiplyBy3(..)` — a função de mapeamento — é chamado com o valor, e sua transformação é adicionada a `newArr`.

O que estamos insinuando é que arrays, e as operações de array que fazemos neles, são as versões síncronas e imediatas, enquanto essas mesmas operações também podem ser modeladas numa "lista preguiçosa" (também chamada de stream) que recebe seus valores ao longo do tempo. Vamos mergulhar nesse assunto no [Capítulo 10](ch10.md).

### Mapear vs. percorrer

Alguns defendem usar `map(..)` como uma forma geral de iteração `forEach(..)`, em que essencialmente o valor recebido passa intacto, mas aí algum efeito colateral pode ser executado:

```js
[1,2,3,4,5]
.map( function mapperFn(v){
    console.log( v );           // side effect!
    return v;
} )
..
```

A razão pela qual essa técnica pode parecer útil é que `map(..)` devolve o array, então você pode continuar encadeando mais operações depois dele; já o valor de retorno de `forEach(..)` é `undefined`. Ainda assim, acho que você deve evitar usar `map(..)` desse jeito, porque usar uma operação central de FP de um jeito decididamente não-FP só cria confusão.

Você já ouviu o velho ditado sobre usar a ferramenta certa para o trabalho certo, né? Martelo para prego, chave de fenda para parafuso... Aqui é um pouco diferente: é usar a ferramenta certa *do jeito certo*.

Um martelo foi feito para ser segurado na mão; se você segurar ele na boca e tentar martelar o prego, não vai ser muito eficaz. `map(..)` existe para mapear valores, não para criar efeitos colaterais.

### Uma palavra: functors

Neste livro, tentamos ao máximo ficar longe da terminologia inventada de FP. Às vezes usamos termos oficiais, mas geralmente quando conseguimos extrair algum sentido deles na conversa do dia a dia.

Vou quebrar esse padrão bem rapidinho e usar uma palavra que pode ser um pouco intimidadora: functor. A razão para falar de functors aqui é que agora já entendemos o que eles fazem, e porque esse termo é usado à beça no resto da literatura de FP; de fato, functors são ideias fundacionais de FP que vêm direto dos princípios matemáticos (teoria das categorias). Você estar pelo menos familiarizado com o termo, e não assustado com ele, vai te fazer bem.

Um functor é um valor que tem um utilitário para aplicar uma função operadora nesse valor, preservando a composição.

Se o valor em questão é composto, ou seja, é formado por valores individuais — como é o caso dos arrays, por exemplo! —, um functor usa a função operadora em cada valor individual. Além disso, o utilitário do functor cria um novo valor composto que guarda os resultados de todas as chamadas individuais da função operadora.

Tudo isso é um jeito chique de descrever o que acabamos de ver com `map(..)`. A função `map(..)` pega o valor associado a ela (um array) e uma função de mapeamento (a função operadora), e executa a função de mapeamento para cada valor individual do array. Por fim, devolve um novo array com todos os valores recém-mapeados dentro.

Outro exemplo: um functor de string seria uma string mais um utilitário que executa alguma função operadora sobre todos os caracteres da string, devolvendo uma nova string com as letras processadas. Considere este exemplo altamente forçado:

```js
function uppercaseLetter(c) {
    var code = c.charCodeAt( 0 );

    // lowercase letter?
    if (code >= 97 && code <= 122) {
        // uppercase it!
        code = code - 32;
    }

    return String.fromCharCode( code );
}

function stringMap(mapperFn,str) {
    return [...str].map( mapperFn ).join( "" );
}

stringMap( uppercaseLetter, "Hello World!" );
// HELLO WORLD!
```

`stringMap(..)` permite que uma string seja um functor. Você pode definir uma função de mapeamento para qualquer estrutura de dados; desde que o utilitário siga essas regras, a estrutura de dados é um functor.

## Filtragem

Imagine que eu levo uma cesta vazia ao supermercado e passo pela seção de frutas; tem uma banca enorme de frutas (maçãs, laranjas e bananas). Estou com muita fome, então quero levar o máximo de fruta que tiverem, mas na verdade só prefiro as frutas redondas (maçãs e laranjas). Então eu examino cada fruta, uma a uma, e saio com uma cesta cheia só de maçãs e laranjas.

Digamos que chamemos esse processo de *filtragem*. Você descreveria minhas compras mais naturalmente como começar com uma cesta vazia e **filtrar para dentro** (selecionar, incluir) apenas as maçãs e laranjas, ou como começar com a banca cheia de frutas e **filtrar para fora** (pular, excluir) as bananas enquanto a cesta enche?

Se você cozinha espaguete numa panela com água e depois despeja num escorredor (também chamado de filtro) sobre a pia, você está filtrando para dentro o espaguete ou filtrando para fora a água? Se você põe pó de café num filtro e faz uma xícara de café, você filtrou para dentro o café na xícara, ou filtrou para fora o pó de café?

Sua visão da filtragem depende de o que você quer ficar "retido" no filtro ou passar pelo filtro?

E em sites de companhias aéreas/hotéis, quando você escolhe opções para "filtrar seus resultados"? Você está filtrando para dentro os resultados que atendem ao seu critério, ou filtrando para fora tudo o que não atende? Pense com cuidado: esse exemplo talvez tenha uma semântica diferente dos anteriores.

### A confusão do filtro

Dependendo da sua perspectiva, filtrar é excludente ou includente. Essa confusão conceitual é uma pena.

Acho que a interpretação mais comum de filtragem — fora da programação, pelo menos — é que você filtra para fora o que não quer. Infelizmente, na programação, basicamente invertemos essa semântica para algo mais parecido com filtrar para dentro o que se quer.

A operação em lista `filter(..)` recebe uma função para decidir se cada valor do array original deve ou não estar no novo array. Essa função precisa devolver `true` se um valor deve passar, e `false` se deve ser pulado. Uma função que devolve `true`/`false` para esse tipo de decisão tem um nome especial: função predicado.

Se você pensa em `true` como um sinal positivo, a definição de `filter(..)` é que você está dizendo "manter" (filtrar para dentro) um valor, em vez de dizer "descartar" (filtrar para fora) um valor.

Para usar `filter(..)` como ação excludente, você tem que virar o cérebro do avesso para pensar em sinalizar positivamente uma exclusão devolvendo `false`, e deixar passivamente um valor passar devolvendo `true`.

A razão pela qual esse descompasso semântico importa é como você provavelmente vai nomear a função usada como `predicateFn(..)`, e o que isso significa para a legibilidade do código. Voltamos a esse ponto em instantes.

Veja como visualizar uma operação `filter(..)` numa lista de valores:

<p align="center">
    <img src="images/fig10.png" width="50%">
</p>

Para implementar `filter(..)`:

```js
function filter(predicateFn,arr) {
    var newList = [];

    for (let [idx,v] of arr.entries()) {
        if (predicateFn( v, idx, arr )) {
            newList.push( v );
        }
    }

    return newList;
}
```

Repare que, assim como `mapperFn(..)` antes, `predicateFn(..)` recebe não só o valor mas também o `idx` e o `arr`. Use `unary(..)` para limitar os argumentos conforme necessário.

Assim como `map(..)`, `filter(..)` é fornecido como utilitário nativo nos arrays de JS.

Vamos considerar uma função predicado assim:

```js
var whatToCallIt = v => v % 2 == 1;
```

Essa função usa `v % 2 == 1` para devolver `true` ou `false`. O efeito aqui é que um número ímpar devolve `true`, e um número par devolve `false`. Então, como deveríamos chamar essa função? Um nome natural seria:

```js
var isOdd = v => v % 2 == 1;
```

Considere como você usaria `isOdd(..)` numa verificação simples de valor em algum lugar do seu código:

```js
var midIdx;

if (isOdd( list.length )) {
    midIdx = (list.length + 1) / 2;
}
else {
    midIdx = list.length / 2;
}
```

Faz sentido, né? Mas vamos considerar usá-la com o `filter(..)` nativo de array para filtrar uma lista de valores:

```js
[1,2,3,4,5].filter( isOdd );
// [1,3,5]
```

Se você descrevesse o resultado `[1,3,5]`, diria "eu filtrei para fora os números pares" ou "eu filtrei para dentro os números ímpares"? Acho que a primeira forma é mais natural. Mas o código lê o contrário. O código lê, quase literalmente, que nós "filtramos (para dentro) cada número que é ímpar".

Pessoalmente, acho essa semântica confusa. Não há dúvida de que existe muito precedente entre desenvolvedores experientes. Mas se você começar com a mente limpa, essa expressão da lógica parece meio que não falar sem uma negativa dupla — ou seja, falar com negativa dupla.

Poderíamos facilitar renomeando `isOdd(..)` para `isEven(..)`:

```js
var isEven = v => v % 2 == 1;

[1,2,3,4,5].filter( isEven );
// [1,3,5]
```

Eba! Mas essa função não faz sentido nenhum com o nome dela, já que devolve `false` quando é par:

```js
isEven( 2 );        // false
```

Eca.

Lembre que no [Capítulo 3, "Sem pontos"](ch3.md/#sem-pontos), definimos um operador `not(..)` que nega uma função predicado. Considere:

```js
var isEven = not( isOdd );

isEven( 2 );        // true
```

Mas não podemos usar *esse* `isEven(..)` com `filter(..)` do jeito que está definido agora, porque nossa lógica ficaria invertida; acabaríamos com os pares, não os ímpares. Teríamos que fazer:

```js
[1,2,3,4,5].filter( not( isEven ) );
// [1,3,5]
```

Mas isso acaba com o propósito todo, então não vamos fazer isso. A gente só está andando em círculos.

### Filtrar para fora e filtrar para dentro

Para esclarecer toda essa confusão, vamos definir um `filterOut(..)` que de fato **filtra para fora** valores, negando internamente a checagem do predicado. Já que estamos nisso, vamos criar o alias `filterIn(..)` para o `filter(..)` existente:

```js
var filterIn = filter;

function filterOut(predicateFn,arr) {
    return filterIn( not( predicateFn ), arr );
}
```

Agora podemos usar a filtragem que fizer mais sentido em cada ponto do código:

```js
isOdd( 3 );                             // true
isEven( 2 );                            // true

filterIn( isOdd, [1,2,3,4,5] );         // [1,3,5]
filterOut( isEven, [1,2,3,4,5] );       // [1,3,5]
```

Acho que usar `filterIn(..)` e `filterOut(..)` (conhecido como `reject(..)` no Ramda) deixa seu código bem mais legível do que só usar `filter(..)` e deixar a semântica confusa e misturada para o leitor.

## Redução

Enquanto `map(..)` e `filter(..)` produzem novas listas, tipicamente esse terceiro operador (`reduce(..)`) combina (ou "reduz") os valores de uma lista a um único valor finito (não-lista), como um número ou uma string. Mas, mais adiante neste capítulo, veremos como levar `reduce(..)` a usos mais avançados. `reduce(..)` é uma das ferramentas mais importantes de FP; é tipo um canivete suíço com todos os acessórios.

Uma combinação/redução é definida abstratamente como pegar dois valores e transformá-los em um valor. Alguns contextos de FP chamam isso de "folding" (dobrar), como se você estivesse dobrando dois valores num só. Acho essa visualização útil.

Assim como no mapeamento e na filtragem, o modo da combinação é totalmente por sua conta, e geralmente depende dos tipos de valores da lista. Por exemplo, números normalmente são combinados por aritmética, strings por concatenação, e funções por composição.

Às vezes uma redução especifica um `initialValue` e começa o trabalho combinando-o com o primeiro valor da lista, cascateando pelos demais valores da lista. Fica assim:

<p align="center">
    <img src="images/fig11.png" width="50%">
</p>

Alternativamente, você pode omitir o `initialValue`, e nesse caso o primeiro valor da lista faz o papel de `initialValue` e a combinação começa no segundo valor da lista, assim:

<p align="center">
    <img src="images/fig12.png" width="50%">
</p>

**Atenção:** Em JavaScript, se não houver pelo menos um valor na redução (seja no array, seja especificado como `initialValue`), um erro é lançado. Cuidado para não omitir o `initialValue` se a lista da redução puder estar vazia em qualquer circunstância.

A função que você passa para `reduce(..)` para executar a redução costuma ser chamada de redutor (reducer). Um redutor tem assinatura diferente das funções de mapeamento e predicado que vimos antes. Redutores recebem primariamente o resultado atual da redução e o próximo valor com que reduzir. O resultado atual em cada passo da redução costuma ser chamado de acumulador.

Por exemplo, considere os passos de multiplicar-reduzir os números `5`, `10` e `15`, com um `initialValue` de `3`:

1. `3` * `5` = `15`
2. `15` * `10` = `150`
3. `150` * `15` = `2250`

Expresso em JavaScript com o método nativo `reduce(..)` dos arrays:

```js
[5,10,15].reduce( (product,v) => product * v, 3 );
// 2250
```

Mas uma implementação independente de `reduce(..)` poderia ser assim:

```js
function reduce(reducerFn,initialValue,arr) {
    var acc, startIdx;

    if (arguments.length == 3) {
        acc = initialValue;
        startIdx = 0;
    }
    else if (arr.length > 0) {
        acc = arr[0];
        startIdx = 1;
    }
    else {
        throw new Error( "Must provide at least one value." );
    }

    for (let idx = startIdx; idx < arr.length; idx++) {
        acc = reducerFn( acc, arr[idx], idx, arr );
    }

    return acc;
}
```

Assim como em `map(..)` e `filter(..)`, a função redutora também recebe os argumentos menos comuns `idx` e `arr`, caso sejam úteis para a redução. Eu diria que normalmente não uso esses, mas acho legal tê-los disponíveis.

Lembre que no [Capítulo 4 discutimos o utilitário `compose(..)`](ch4.md/#user-content-composereduce) e mostramos uma implementação com `reduce(..)`:

```js
function compose(...fns) {
    return function composed(result){
        return [...fns].reverse().reduce( function reducer(result,fn){
            return fn( result );
        }, result );
    };
}
```

Para ilustrar a composição baseada em `reduce(..)` de outro jeito, considere um redutor que compõe funções da esquerda para a direita (como `pipe(..)` faz), para usar numa cadeia de array:

```js
var pipeReducer = (composedFn,fn) => pipe( composedFn, fn );

var fn =
    [3,17,6,4]
    .map( v => n => v * n )
    .reduce( pipeReducer );

fn( 9 );            // 11016  (9 * 3 * 17 * 6 * 4)
fn( 10 );           // 12240  (10 * 3 * 17 * 6 * 4)
```

`pipeReducer(..)` infelizmente não é point-free (veja [Capítulo 3, "Sem pontos"](ch3.md/#sem-pontos)), mas não podemos simplesmente passar `pipe(..)` como o próprio redutor, porque ela é variádica; os argumentos extras (`idx` e `arr`) que `reduce(..)` passa para a função redutora seriam um problema.

Antes falamos de usar `unary(..)` para limitar uma `mapperFn(..)` ou `predicateFn(..)` a um único argumento. Pode ser útil ter um `binary(..)` que faça algo parecido mas limite a dois argumentos, para uma função `reducerFn(..)`:

```js
var binary =
    fn =>
        (arg1,arg2) =>
            fn( arg1, arg2 );
```

Usando `binary(..)`, nosso exemplo anterior fica um pouco mais limpo:

```js
var pipeReducer = binary( pipe );

var fn =
    [3,17,6,4]
    .map( v => n => v * n )
    .reduce( pipeReducer );

fn( 9 );            // 11016  (9 * 3 * 17 * 6 * 4)
fn( 10 );           // 12240  (10 * 3 * 17 * 6 * 4)
```

Diferente de `map(..)` e `filter(..)`, cuja ordem de passagem pelo array na verdade não importaria, `reduce(..)` definitivamente processa da esquerda para a direita. Se você quer reduzir da direita para a esquerda, o JavaScript oferece `reduceRight(..)`, com todos os outros comportamentos iguais aos de `reduce(..)`:

```js
var hyphenate = (str,char) => `${str}-${char}`;

["a","b","c"].reduce( hyphenate );
// "a-b-c"

["a","b","c"].reduceRight( hyphenate );
// "c-b-a"
```

<a name="composereduceright"></a>

Onde `reduce(..)` funciona da esquerda para a direita e, portanto, age naturalmente como `pipe(..)` na composição de funções, a ordenação da direita para a esquerda de `reduceRight(..)` é natural para uma operação parecida com `compose(..)`. Então vamos revisitar o [`compose(..)` do Capítulo 4](ch4.md/#user-content-composereduce), mas implementá-lo com `reduceRight(..)`:

```js
function compose(...fns) {
    return function composed(result){
        return fns.reduceRight( function reducer(result,fn){
            return fn( result );
        }, result );
    };
}
```

Agora não precisamos fazer `[...fns].reverse()`; é só reduzir na outra direção!

### Mapeamento como redução

A operação `map(..)` é iterativa por natureza, então também pode ser representada como uma redução (`reduce(..)`). O truque é perceber que o `initialValue` de `reduce(..)` pode ser ele próprio um array (vazio), e nesse caso o resultado de uma redução pode ser outra lista!

```js
var double = v => v * 2;

[1,2,3,4,5].map( double );
// [2,4,6,8,10]

[1,2,3,4,5].reduce(
    (list,v) => (
        list.push( double( v ) ),
        list
    ), []
);
// [2,4,6,8,10]
```

<a name="reducecheating"></a>

**Nota:** Estamos trapaceando com este redutor: usando um efeito colateral ao deixar `list.push(..)` mutar a lista que foi passada. Em geral isso obviamente não é uma boa ideia, mas como sabemos que a lista `[]` está sendo criada e passada ali, é menos perigoso. Você poderia ser mais formal — e menos performático! — criando uma nova lista com o valor `concat(..)`ado no final. Voltamos a [essa trapaça no Apêndice A](apA.md/#user-content-cheating).

Implementar `map(..)` com `reduce(..)` não é, na superfície, um passo óbvio nem uma melhoria. Mas essa capacidade será um reconhecimento crucial para técnicas mais avançadas, como as que veremos no [Apêndice A](apA.md).

### Filtragem como redução

Assim como `map(..)` pode ser feito com `reduce(..)`, `filter(..)` também:

```js
var isOdd = v => v % 2 == 1;

[1,2,3,4,5].filter( isOdd );
// [1,3,5]

[1,2,3,4,5].reduce(
    (list,v) => (
        isOdd( v ) ? list.push( v ) : undefined,
        list
    ), []
);
// [1,3,5]
```

**Nota:** Mais trapaça impura de redutor aqui. Em vez de `list.push(..)`, poderíamos ter feito `list.concat(..)` e devolvido a nova lista. Voltamos a [essa trapaça no Apêndice A](apA.md/#user-content-cheating).

## Operações em lista avançadas

Agora que estamos razoavelmente confortáveis com as operações fundamentais `map(..)`, `filter(..)` e `reduce(..)`, vamos ver mais algumas operações mais sofisticadas que podem ser úteis em várias situações. Em geral são utilitários que você encontra em diversas bibliotecas de FP.

### Únicos

Filtrar uma lista para incluir apenas valores únicos, com base na busca por `indexOf(..)` (que usa comparação de igualdade estrita `===`):

```js
var unique =
    arr =>
        arr.filter(
            (v,idx) =>
                arr.indexOf( v ) == idx
        );
```

Essa técnica funciona observando que devemos incluir apenas a primeira ocorrência de um item de `arr` na nova lista; ao rodar da esquerda para a direita, isso só será verdade se a posição `idx` for igual à posição encontrada por `indexOf(..)`.

Outro jeito de implementar `unique(..)` é percorrer `arr` e incluir um item numa nova lista (inicialmente vazia) se esse item ainda não estiver nela. Para esse processamento, usamos `reduce(..)`:

```js
var unique =
    arr =>
        arr.reduce(
            (list,v) =>
                list.indexOf( v ) == -1 ?
                    ( list.push( v ), list ) : list
        , [] );
```

**Nota:** Há muitas outras formas de implementar esse algoritmo com abordagens mais imperativas, como laços, e muitas delas provavelmente são "mais eficientes" em desempenho. No entanto, a vantagem de qualquer uma das abordagens apresentadas é usar operações em lista nativas existentes, o que as torna mais fáceis de encadear/compor junto com outras operações em lista. Falamos mais sobre essas preocupações ainda neste capítulo.

`unique(..)` gera uma nova lista sem duplicatas, bonitinho:

```js
unique( [1,4,7,1,3,1,7,9,2,6,4,0,5,3] );
// [1, 4, 7, 3, 9, 2, 6, 0, 5]
```

### Achatar

De vez em quando você tem (ou produz através de outras operações) um array que não é só uma lista plana de valores — por exemplo, ele pode incluir arrays aninhados, como aqui:

```js
[ [1, 2, 3], 4, 5, [6, [7, 8]] ]
```

E se você quisesse transformá-lo assim?

```js
[ 1, 2, 3, 4, 5, 6, 7, 8 ]
```

A operação que procuramos costuma se chamar `flatten(..)`, e poderia ser implementada assim usando nosso canivete suíço `reduce(..)`:

```js
var flatten =
    arr =>
        arr.reduce(
            (list,v) =>
                list.concat( Array.isArray( v ) ? flatten( v ) : v )
        , [] );
```

**Nota:** Essa escolha de implementação depende de recursão, como vimos no [Capítulo 8](ch8.md).

Para usar `flatten(..)` com um array de arrays (de qualquer profundidade aninhada):

```js
flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]] );
// [0,1,2,3,4,5,6,7,8,9,10,11,12,13]
```

Talvez você queira limitar o achatamento recursivo a uma certa profundidade. Podemos fazer isso adicionando um argumento opcional `depth` de limite à implementação:

```js
var flatten =
    (arr,depth = Infinity) =>
        arr.reduce(
            (list,v) =>
                list.concat(
                    depth > 0 ?
                        (depth > 1 && Array.isArray( v ) ?
                            flatten( v, depth - 1 ) :
                            v
                        ) :
                        [v]
                )
        , [] );
```

Ilustrando os resultados com diferentes profundidades de achatamento:

```js
flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]], 0 );
// [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]]

flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]], 1 );
// [0,1,2,3,4,[5,6,7],[8,[9,[10,[11,12],13]]]]

flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]], 2 );
// [0,1,2,3,4,5,6,7,8,[9,[10,[11,12],13]]]

flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]], 3 );
// [0,1,2,3,4,5,6,7,8,9,[10,[11,12],13]]

flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]], 4 );
// [0,1,2,3,4,5,6,7,8,9,10,[11,12],13]

flatten( [[0,1],2,3,[4,[5,6,7],[8,[9,[10,[11,12],13]]]]], 5 );
// [0,1,2,3,4,5,6,7,8,9,10,11,12,13]
```

#### Mapear e depois achatar

Um dos usos mais comuns do comportamento de `flatten(..)` é quando você mapeou uma lista de elementos em que cada valor transformado da lista original agora é, ele próprio, uma lista de valores. Por exemplo:

```js
var firstNames = [
    { name: "Jonathan", variations: [ "John", "Jon", "Jonny" ] },
    { name: "Stephanie", variations: [ "Steph", "Stephy" ] },
    { name: "Frederick", variations: [ "Fred", "Freddy" ] }
];

firstNames
.map( entry => [ entry.name, ...entry.variations ] );
// [ ["Jonathan","John","Jon","Jonny"], ["Stephanie","Steph","Stephy"],
//   ["Frederick","Fred","Freddy"] ]
```

O valor de retorno é um array de arrays, o que pode ser mais chato de trabalhar. Se queremos uma lista de uma dimensão só com todos os nomes, podemos então aplicar `flatten(..)` nesse resultado:

```js
flatten(
    firstNames
    .map( entry => [ entry.name, ...entry.variations ] )
);
// ["Jonathan","John","Jon","Jonny","Stephanie","Steph","Stephy",
//  "Frederick","Fred","Freddy"]
```

Além de ficar um pouco mais verboso, a desvantagem de fazer o `map(..)` e o `flatten(..)` como passos separados está principalmente no desempenho; essa abordagem processa a lista duas vezes, e cria uma lista intermediária que depois é jogada fora.

Bibliotecas de FP normalmente definem um `flatMap(..)` (muitas vezes também chamado de `chain(..)`) que faz o mapeamento e o achatamento combinados. Por consistência e facilidade de composição (via currying), o utilitário `flatMap(..)` (ou `chain(..)`) normalmente segue a ordem de parâmetros `mapperFn, arr` que vimos antes nos utilitários independentes `map(..)`, `filter(..)` e `reduce(..)`:

```js
flatMap( entry => [ entry.name, ...entry.variations ], firstNames );
// ["Jonathan","John","Jon","Jonny","Stephanie","Steph","Stephy",
//  "Frederick","Fred","Freddy"]
```

A implementação ingênua de `flatMap(..)`, com os dois passos feitos separadamente:

<a name="flatmap"></a>

```js
var flatMap =
    (mapperFn,arr) =>
        flatten( arr.map( mapperFn ), 1 );
```

**Nota:** Usamos `1` para a profundidade de achatamento porque a definição típica de `flatMap(..)` é que o achatamento é raso, só no primeiro nível.

Como essa abordagem ainda processa a lista duas vezes, com desempenho pior, podemos combinar as operações manualmente, usando `reduce(..)`:

```js
var flatMap =
    (mapperFn,arr) =>
        arr.reduce(
            (list,v) =>
                // note: concat(..) used here since it automatically
                // flattens an array into the concatenation
                list.concat( mapperFn( v ) )
        , [] );
```

Embora haja alguma conveniência e ganho de desempenho com um utilitário `flatMap(..)`, pode muito bem haver momentos em que você precise de outras operações misturadas, como `filter(..)`. Nesse caso, fazer o `map(..)` e o `flatten(..)` separadamente ainda pode ser mais apropriado.

### Zip

Até agora, as operações em lista que examinamos operaram sobre uma única lista. Mas alguns casos precisam processar múltiplas listas. Uma operação bem conhecida alterna a seleção de valores de cada uma de duas listas de entrada em sublistas, chamada `zip(..)`:

```js
zip( [1,3,5,7,9], [2,4,6,8,10] );
// [ [1,2], [3,4], [5,6], [7,8], [9,10] ]
```

Os valores `1` e `2` foram selecionados para a sublista `[1,2]`, depois `3` e `4` para `[3,4]`, e assim por diante. A definição de `zip(..)` exige um valor de cada uma das duas listas. Se as duas listas tiverem tamanhos diferentes, a seleção de valores continua até a lista mais curta se esgotar, com os valores extras da outra lista sendo ignorados.

Uma implementação de `zip(..)`:

```js
function zip(arr1,arr2) {
    var zipped = [];
    arr1 = [...arr1];
    arr2 = [...arr2];

    while (arr1.length > 0 && arr2.length > 0) {
        zipped.push( [ arr1.shift(), arr2.shift() ] );
    }

    return zipped;
}
```

As cópias `[...arr1]` e `[...arr2]` garantem que `zip(..)` seja pura, não causando efeitos colaterais nas referências de array recebidas.

**Nota:** Tem algumas coisas decididamente não-FP acontecendo nesta implementação. Tem um laço `while` imperativo e mutações de listas com `shift()` e `push(..)`. Mais cedo no livro, afirmei que é razoável que funções puras usem comportamento impuro por dentro (geralmente por desempenho), desde que os efeitos sejam totalmente autocontidos. Esta implementação é seguramente pura.

### Mesclar

Mesclar duas listas intercalando valores de cada fonte fica assim:

```js
mergeLists( [1,3,5,7,9], [2,4,6,8,10] );
// [1,2,3,4,5,6,7,8,9,10]
```

Pode não ser óbvio, mas esse resultado parece similar ao que obtemos se compusermos `flatten(..)` e `zip(..)`:

```js
zip( [1,3,5,7,9], [2,4,6,8,10] );
// [ [1,2], [3,4], [5,6], [7,8], [9,10] ]

flatten( [ [1,2], [3,4], [5,6], [7,8], [9,10] ] );
// [1,2,3,4,5,6,7,8,9,10]

// composed:
flatten( zip( [1,3,5,7,9], [2,4,6,8,10] ) );
// [1,2,3,4,5,6,7,8,9,10]
```

No entanto, lembre que `zip(..)` só seleciona valores até a mais curta das duas listas se esgotar, ignorando os valores restantes; mesclar duas listas naturalmente reteria esses valores extras. Além disso, `flatten(..)` funciona recursivamente em listas aninhadas, mas você talvez esperasse que a mesclagem de listas funcionasse só superficialmente, mantendo as listas aninhadas.

Então vamos definir um `mergeLists(..)` que funciona mais como esperaríamos:

```js
function mergeLists(arr1,arr2) {
    var merged = [];
    arr1 = [...arr1];
    arr2 = [...arr2];

    while (arr1.length > 0 || arr2.length > 0) {
        if (arr1.length > 0) {
            merged.push( arr1.shift() );
        }
        if (arr2.length > 0) {
            merged.push( arr2.shift() );
        }
    }

    return merged;
}
```

**Nota:** Várias bibliotecas de FP não definem um `mergeLists(..)`, mas sim um `merge(..)` que mescla propriedades de dois objetos; os resultados de um `merge(..)` assim serão diferentes do nosso `mergeLists(..)`.

Alternativamente, aqui vão duas opções para implementar a mesclagem de listas como um redutor:

```js
// via @rwaldron
var mergeReducer =
    (merged,v,idx) =>
        (merged.splice( idx * 2, 0, v ), merged);


// via @WebReflection
var mergeReducer =
    (merged,v,idx) =>
        merged
            .slice( 0, idx * 2 )
            .concat( v, merged.slice( idx * 2 ) );
```

E usando um `mergeReducer(..)`:

```js
[1,3,5,7,9]
.reduce( mergeReducer, [2,4,6,8,10] );
// [1,2,3,4,5,6,7,8,9,10]
```

**Dica:** Vamos usar o truque do `mergeReducer(..)` mais adiante no capítulo.

## Método vs. utilitário independente

Uma fonte comum de frustração para quem faz FP em JavaScript é unificar a estratégia de trabalho com utilitários quando alguns deles são fornecidos como funções independentes (pense nos vários utilitários de FP que derivamos nos capítulos anteriores) e outros são métodos do protótipo de array (como os que vimos neste capítulo).

A dor desse problema fica mais evidente quando você considera combinar várias operações:

```js
[1,2,3,4,5]
.filter( isOdd )
.map( double )
.reduce( sum, 0 );                  // 18

// vs.

reduce(
    map(
        filter( [1,2,3,4,5], isOdd ),
        double
    ),
    sum,
    0
);                                  // 18
```

Os dois estilos de API realizam a mesma tarefa, mas têm ergonomias bem diferentes. Muitos praticantes de FP preferem o segundo ao primeiro, mas o primeiro é inegavelmente mais comum em JavaScript. Uma coisa especificamente de que não gostam no segundo é o aninhamento das chamadas. A preferência pelo estilo de cadeia de métodos — normalmente chamado de estilo de API fluente, como no jQuery e outras ferramentas — é que ele é compacto/conciso e lê em ordem declarativa de cima para baixo.

A ordem visual dessa composição manual no estilo independente não é estritamente da esquerda para a direita (de cima para baixo) nem da direita para a esquerda (de baixo para cima); é de dentro para fora, o que prejudica a legibilidade.

A composição automática normaliza a ordem de leitura como da direita para a esquerda (de baixo para cima) nos dois estilos. Então, para explorar as implicações das diferenças de estilo, vamos examinar a composição especificamente; parece que deveria ser direto, mas é um pouco esquisito nos dois casos.

### Compondo cadeias de métodos

Os métodos de array recebem o argumento implícito `this`, então, apesar da aparência, não podem ser tratados como unários; isso torna a composição mais esquisita. Para lidar com isso, primeiro precisamos de uma versão de `partial(..)` ciente de `this`:

```js
var partialThis =
    (fn,...presetArgs) =>
        // intentionally `function` to allow `this`-binding
        function partiallyApplied(...laterArgs){
            return fn.apply( this, [...presetArgs, ...laterArgs] );
        };
```

Também vamos precisar de uma versão de `compose(..)` que chame cada um dos métodos parcialmente aplicados no contexto da cadeia — o valor de entrada que está sendo "passado" (via `this` implícito) pelo passo anterior:

```js
var composeChainedMethods =
    (...fns) =>
        result =>
            fns.reduceRight(
                (result,fn) =>
                    fn.call( result )
                , result
            );
```

E usando esses dois utilitários cientes de `this` juntos:

```js
composeChainedMethods(
   partialThis( Array.prototype.reduce, sum, 0 ),
   partialThis( Array.prototype.map, double ),
   partialThis( Array.prototype.filter, isOdd )
)
( [1,2,3,4,5] );                    // 18
```

**Nota:** As três referências no estilo `Array.prototype.XXX` estão pegando referências aos métodos nativos `Array.prototype.*` para que possamos reutilizá-los com nossos próprios arrays.

### Compondo utilitários independentes

A composição no estilo `compose(..)` independente desses utilitários não precisa de todas as contorções de `this`, o que é seu argumento mais favorável. Por exemplo, poderíamos definir os independentes assim:

```js
var filter = (arr,predicateFn) => arr.filter( predicateFn );

var map = (arr,mapperFn) => arr.map( mapperFn );

var reduce = (arr,reducerFn,initialValue) =>
    arr.reduce( reducerFn, initialValue );
```

Mas essa abordagem independente em particular, com o `arr` como primeiro parâmetro, sofre da própria esquisitice; o contexto de array em cascata é o primeiro argumento em vez do último, então temos que usar aplicação parcial pela direita para compô-los:

```js
compose(
    partialRight( reduce, sum, 0 ),
    partialRight( map, double ),
    partialRight( filter, isOdd )
)
( [1,2,3,4,5] );                    // 18
```

É por isso que bibliotecas de FP normalmente definem `filter(..)`, `map(..)` e `reduce(..)` para receberem o array por último, e não primeiro. Elas também costumam currificar os utilitários automaticamente:

```js
var filter = curry(
    (predicateFn,arr) =>
        arr.filter( predicateFn )
);

var map = curry(
    (mapperFn,arr) =>
        arr.map( mapperFn )
);

var reduce = curry(
    (reducerFn,initialValue,arr) =>
        arr.reduce( reducerFn, initialValue )
);
```

Trabalhando com os utilitários definidos desse jeito, o fluxo de composição fica um pouco mais agradável:

```js
compose(
    reduce( sum )( 0 ),
    map( double ),
    filter( isOdd )
)
( [1,2,3,4,5] );                    // 18
```

A limpeza dessa abordagem é em parte o motivo pelo qual praticantes de FP preferem o estilo de utilitário independente em vez de métodos de instância. Mas sua experiência pode variar.

### Adaptando métodos para uso independente

Na definição anterior de `filter(..)`/`map(..)`/`reduce(..)`, você talvez tenha notado o padrão comum aos três: todos despacham para o método de array nativo correspondente. Então, podemos gerar essas adaptações independentes com um utilitário? Sim! Vamos criar um utilitário chamado `unboundMethod(..)` para fazer exatamente isso:

```js
var unboundMethod =
    (methodName,argCount = 2) =>
        curry(
            (...args) => {
                var obj = args.pop();
                return obj[methodName]( ...args );
            },
            argCount
        );
```

E para usar esse utilitário:

```js
var filter = unboundMethod( "filter", 2 );
var map = unboundMethod( "map", 2 );
var reduce = unboundMethod( "reduce", 3 );

compose(
    reduce( sum )( 0 ),
    map( double ),
    filter( isOdd )
)
( [1,2,3,4,5] );                    // 18
```

**Nota:** `unboundMethod(..)` se chama `invoker(..)` no Ramda.

### Adaptando utilitários independentes para métodos

Se você prefere trabalhar só com métodos de array (estilo de cadeia fluente), tem duas escolhas. Você pode:

1. Estender o `Array.prototype` nativo com métodos adicionais.
2. Adaptar um utilitário independente para funcionar como função redutora e passá-lo ao método de instância `reduce(..)`.

**Não faça (1).** Nunca é uma boa ideia estender nativos embutidos como `Array.prototype` — a menos que você defina uma subclasse de `Array`, mas isso está além do escopo da nossa discussão aqui. Na tentativa de desencorajar más práticas, não vamos mais longe nessa abordagem.

Vamos **focar em (2)**. Para ilustrar esse ponto, vamos converter o utilitário independente recursivo `flatten(..)` de antes:

```js
var flatten =
    arr =>
        arr.reduce(
            (list,v) =>
                // note: concat(..) used here since it automatically
                // flattens an array into the concatenation
                list.concat( Array.isArray( v ) ? flatten( v ) : v )
        , [] );
```

Vamos extrair a função interna `reducer(..)` como utilitário independente (e adaptá-la para funcionar sem o `flatten(..)` externo):

```js
// intentionally a function to allow recursion by name
function flattenReducer(list,v) {
    // note: concat(..) used here since it automatically
    // flattens an array into the concatenation
    return list.concat(
        Array.isArray( v ) ? v.reduce( flattenReducer, [] ) : v
    );
}
```

Agora podemos usar esse utilitário numa cadeia de métodos de array via `reduce(..)`:

```js
[ [1, 2, 3], 4, 5, [6, [7, 8]] ]
.reduce( flattenReducer, [] )
// ..
```

## Procurando listas

Até agora, a maioria dos exemplos foi bem trivial, baseada em listas simples de números ou strings. Vamos falar agora de onde as operações em lista começam a brilhar: modelar uma série imperativa de instruções de forma declarativa.

Considere este exemplo base:

```js
var getSessionId = partial( prop, "sessId" );
var getUserId = partial( prop, "uId" );

var session, sessionId, user, userId, orders;

session = getCurrentSession();
if (session != null) sessionId = getSessionId( session );
if (sessionId != null) user = lookupUser( sessionId );
if (user != null) userId = getUserId( user );
if (userId != null) orders = lookupOrders( userId );
if (orders != null) processOrders( orders );
```

Primeiro, observe que as cinco declarações de variáveis e a série de condicionais `if` guardando as chamadas de função são efetivamente uma grande composição dessas seis chamadas `getCurrentSession()`, `getSessionId(..)`, `lookupUser(..)`, `getUserId(..)`, `lookupOrders(..)` e `processOrders(..)`. Idealmente, gostaríamos de nos livrar de todas essas declarações de variáveis e condicionais imperativas.

Infelizmente, os utilitários `compose(..)`/`pipe(..)` que exploramos no [Capítulo 4](ch4.md) não oferecem por si só um jeito conveniente de expressar as condicionais `!= null` na composição. Vamos definir um utilitário para ajudar:

```js
var guard =
    fn =>
        arg =>
            arg != null ? fn( arg ) : arg;
```

Esse utilitário `guard(..)` nos permite mapear as cinco funções guardadas por condicional:

```js
[ getSessionId, lookupUser, getUserId, lookupOrders, processOrders ]
.map( guard )
```

O resultado desse mapeamento é um array de funções prontas para compor (na verdade, para pipe, nessa ordem listada). Poderíamos espalhar esse array em `pipe(..)`, mas como já estamos fazendo operações em lista, vamos fazer com um `reduce(..)`, usando o valor de sessão de `getCurrentSession()` como valor inicial:

```js
.reduce(
    (result,nextFn) => nextFn( result )
    , getCurrentSession()
)
```

A seguir, observe que `getSessionId(..)` e `getUserId(..)` podem ser expressas como um mapeamento dos respectivos valores `"sessId"` e `"uId"`:

```js
[ "sessId", "uId" ].map( propName => partial( prop, propName ) )
```

Mas para usá-las, vamos precisar intercalá-las com as outras três funções (`lookupUser(..)`, `lookupOrders(..)` e `processOrders(..)`) para obter o array de cinco funções a guardar/compor como discutido antes.

Para fazer a intercalação, podemos modelar isso como mesclagem de listas. Lembre do `mergeReducer(..)` de antes neste capítulo:

```js
var mergeReducer =
    (merged,v,idx) =>
        (merged.splice( idx * 2, 0, v ), merged);
```

Podemos usar `reduce(..)` (nosso canivete suíço, lembra!?) para "inserir" `lookupUser(..)` no array entre as funções geradas `getSessionId(..)` e `getUserId(..)`, mesclando duas listas:

```js
.reduce( mergeReducer, [ lookupUser ] )
```

Depois concatenamos `lookupOrders(..)` e `processOrders(..)` no fim do array de funções em construção:

```js
.concat( lookupOrders, processOrders )
```

Recapitulando, a lista gerada de cinco funções é expressa como:

```js
[ "sessId", "uId" ].map( propName => partial( prop, propName ) )
.reduce( mergeReducer, [ lookupUser ] )
.concat( lookupOrders, processOrders )
```

Por fim, para juntar tudo, pegue essa lista de funções e acrescente a guarda e a composição de antes:

```js
[ "sessId", "uId" ].map( propName => partial( prop, propName ) )
.reduce( mergeReducer, [ lookupUser ] )
.concat( lookupOrders, processOrders )
.map( guard )
.reduce(
    (result,nextFn) => nextFn( result )
    , getCurrentSession()
);
```

Foram-se todas as declarações imperativas de variáveis e condicionais, e no lugar delas temos operações em lista limpas e declarativas encadeadas.

Sei que essa versão provavelmente é mais difícil de entender para a maioria dos leitores agora do que a original. Não se preocupe, isso é natural. A forma imperativa original é uma com a qual você provavelmente está muito mais familiarizado.

Parte da sua evolução para se tornar um programador funcional é desenvolver o reconhecimento de padrões de FP como as operações em lista, e isso exige muita exposição e prática. Com o tempo, eles vão saltar do código mais facilmente, à medida que seu senso de legibilidade for se deslocando para o estilo declarativo.

Antes de sairmos desse assunto, vamos fazer um teste de realidade: o exemplo aqui é muito forçado. Nem todo trecho de código será modelado de forma direta como operações em lista. A lição pragmática é desenvolver o instinto de procurar essas oportunidades, mas não se enroscar demais em acrobacias de código; alguma melhoria é melhor que nenhuma. Sempre dê um passo atrás e pergunte se você está **melhorando ou prejudicando** a legibilidade do código.

## Fusão

À medida que as operações em lista de FP permeiam o seu jeito de pensar código, é bem provável que você comece a reconhecer cadeias de comportamento combinado, como:

```js
..
.filter(..)
.map(..)
.reduce(..);
```

E, mais frequentemente do que não, você também vai acabar com cadeias com múltiplas instâncias adjacentes de cada operação, tipo:

```js
someList
.filter(..)
.filter(..)
.map(..)
.map(..)
.map(..)
.reduce(..);
```

A boa notícia é que o estilo de cadeia é declarativo e é fácil ler os passos específicos que vão acontecer, em ordem. O lado ruim é que cada uma dessas operações percorre a lista inteira, o que significa que o desempenho pode sofrer desnecessariamente, especialmente se a lista for maior.

Com o estilo independente alternativo, você talvez veja um código assim:

```js
map(
    fn3,
    map(
        fn2,
        map( fn1, someList )
    )
);
```

Nesse estilo, as operações são listadas de baixo para cima, e ainda percorremos a lista três vezes.

Fusão trata de combinar operadores adjacentes para reduzir o número de vezes que a lista é iterada. Vamos focar aqui em colapsar `map(..)`s adjacentes, porque é o mais direto de explicar.

Imagine este cenário:

```js
var removeInvalidChars = str => str.replace( /[^\w]*/g, "" );

var upper = str => str.toUpperCase();

var elide = str =>
    str.length > 10 ?
        str.substr( 0, 7 ) + "..." :
        str;

var words = "Mr. Jones isn't responsible for this disaster!"
    .split( /\s/ );

words;
// ["Mr.","Jones","isn't","responsible","for","this","disaster!"]

words
.map( removeInvalidChars )
.map( upper )
.map( elide );
// ["MR","JONES","ISNT","RESPONS...","FOR","THIS","DISASTER"]
```

Pense em cada valor que passa por esse fluxo de transformações. O primeiro valor da lista `words` começa como `"Mr."`, vira `"Mr"`, depois `"MR"`, e então passa por `elide(..)` sem mudança. Outro dado flui: `"responsible"` -> `"responsible"` -> `"RESPONSIBLE"` -> `"RESPONS..."`.

Em outras palavras, você poderia pensar nessas transformações de dados assim:

```js
elide( upper( removeInvalidChars( "Mr." ) ) );
// "MR"

elide( upper( removeInvalidChars( "responsible" ) ) );
// "RESPONS..."
```

Pegou o ponto? Podemos expressar os três passos separados das chamadas `map(..)` adjacentes como uma composição das transformadoras, já que todas são funções unárias e cada uma devolve o valor adequado como entrada para a próxima. Podemos fundir as funções de mapeamento usando `compose(..)`, e então passar a função composta para uma única chamada `map(..)`:

```js
words
.map(
    compose( elide, upper, removeInvalidChars )
);
// ["MR","JONES","ISNT","RESPONS...","FOR","THIS","DISASTER"]
```

Esse é outro caso em que `pipe(..)` pode ser uma forma mais conveniente de composição, pela legibilidade da ordem:

```js
words
.map(
    pipe( removeInvalidChars, upper, elide )
);
// ["MR","JONES","ISNT","RESPONS...","FOR","THIS","DISASTER"]
```

E quanto a fundir duas ou mais funções predicado de `filter(..)`? Tipicamente tratadas como funções unárias, elas parecem adequadas para composição. Mas o detalhe é que cada uma devolve um tipo de valor (`boolean`) diferente do que a próxima gostaria como entrada. Fundir chamadas `reduce(..)` adjacentes também é possível, mas redutores não são unários, então isso é um pouco mais desafiador; precisamos de truques mais sofisticados para conseguir esse tipo de fusão. Vamos cobrir essas técnicas avançadas no [Apêndice A](apA.md).

## Além das listas

Até agora estivemos discutindo operações no contexto da estrutura de dados lista (array); é de longe o cenário mais comum em que você as encontra. Mas, num sentido mais geral, essas operações podem ser feitas em qualquer coleção de valores.

Assim como dissemos antes que o `map(..)` de array adapta uma operação de valor único para todos os seus valores, qualquer estrutura de dados pode fornecer uma operação `map(..)` para fazer o mesmo. Da mesma forma, ela pode implementar `filter(..)`, `reduce(..)` ou qualquer outra operação que faça sentido para trabalhar com os valores da estrutura.

A parte importante a manter, no espírito de FP, é que esses operadores devem se comportar de acordo com a imutabilidade de valor, ou seja, devem devolver uma nova estrutura de dados em vez de mutar a existente.

<img src="images/fig7.png" align="left" width="20%" hspace="20" vspace="20">

Vamos ilustrar com uma estrutura de dados bem conhecida: a árvore binária. Uma árvore binária é um nó (só um objeto!) que tem no máximo duas referências a outros nós (que também são árvores binárias), normalmente chamadas de árvores filhas *esquerda* e *direita*. Cada nó da árvore guarda um valor da estrutura de dados como um todo.

Para facilitar a ilustração, vamos fazer da nossa árvore binária uma árvore binária de busca (BST). Mas as operações que vamos identificar funcionam igual para qualquer árvore binária comum que não seja BST.

**Nota:** Uma árvore binária de busca é uma árvore binária geral com uma restrição especial sobre a relação dos valores da árvore entre si. Cada valor dos nós do lado esquerdo de uma árvore é menor que o valor do nó na raiz dessa árvore, que por sua vez é menor que cada valor dos nós do lado direito da árvore. A noção de "menor que" é relativa ao tipo de dado guardado; pode ser numérica para números, lexicográfica para strings, e assim por diante. BSTs por definição precisam permanecer balanceadas, o que torna a busca por um valor na árvore mais eficiente, usando um algoritmo recursivo de busca binária.

Para criar um objeto de nó de árvore binária, vamos usar esta função fábrica:

```js
var BinaryTree =
    (value,parent,left,right) => ({ value, parent, left, right });
```

Por conveniência, fazemos cada nó guardar as árvores filhas `left` e `right`, além de uma referência ao seu próprio nó `parent`.

Vamos agora definir uma BST de nomes de produtos agrícolas comuns (frutas, legumes):

```js
var banana = BinaryTree( "banana" );
var apple = banana.left = BinaryTree( "apple", banana );
var cherry = banana.right = BinaryTree( "cherry", banana );
var apricot = apple.right = BinaryTree( "apricot", apple );
var avocado = apricot.right = BinaryTree( "avocado", apricot );
var cantaloupe = cherry.left = BinaryTree( "cantaloupe", cherry );
var cucumber = cherry.right = BinaryTree( "cucumber", cherry );
var grape = cucumber.right = BinaryTree( "grape", cucumber );
```

Nessa estrutura de árvore específica, `banana` é o nó raiz; essa árvore poderia ter sido montada com nós em posições diferentes, mas ainda seria uma BST com a mesma travessia.

Nossa árvore fica assim:

<p align="center">
    <img src="images/fig8.png" width="60%">
</p>

Há várias formas de percorrer uma árvore binária para processar seus valores. Se for uma BST (a nossa é!) e fizermos uma travessia *em ordem* — sempre visitar a árvore filha esquerda primeiro, depois o próprio nó, depois a árvore filha direita —, vamos visitar os valores em ordem crescente (ordenada).

Como você não consegue simplesmente fazer `console.log(..)` de uma árvore binária como faz com um array, vamos primeiro definir um método de conveniência, mais para usar na impressão. `forEach(..)` vai visitar os nós de uma árvore binária do mesmo jeito que um array:

```js
// in-order traversal
BinaryTree.forEach = function forEach(visitFn,node){
    if (node) {
        if (node.left) {
            forEach( visitFn, node.left );
        }

        visitFn( node );

        if (node.right) {
            forEach( visitFn, node.right );
        }
    }
};
```

**Nota:** Trabalhar com árvores binárias se presta mais naturalmente a processamento recursivo. Nosso utilitário `forEach(..)` se chama recursivamente para processar as árvores filhas esquerda e direita. Já discutimos recursão no [Capítulo 8](ch8.md), onde cobrimos recursão no capítulo sobre recursão.

Lembre que `forEach(..)` foi descrito no começo deste capítulo como útil apenas para efeitos colaterais, o que não é muito desejado em FP. Neste caso, vamos usar `forEach(..)` só para o efeito colateral de I/O, então é perfeitamente razoável como auxiliar.

Use `forEach(..)` para imprimir os valores da árvore:

```js
BinaryTree.forEach( node => console.log( node.value ), banana );
// apple apricot avocado banana cantaloupe cherry cucumber grape

// visit only the `cherry`-rooted subtree
BinaryTree.forEach( node => console.log( node.value ), cherry );
// cantaloupe cherry cucumber grape
```

Para operar na nossa estrutura de árvore binária usando padrões de FP, vamos começar definindo um `map(..)`:

```js
BinaryTree.map = function map(mapperFn,node){
    if (node) {
        let newNode = mapperFn( node );
        newNode.parent = node.parent;
        newNode.left = node.left ?
            map( mapperFn, node.left ) : undefined;
        newNode.right = node.right ?
            map( mapperFn, node.right ): undefined;

        if (newNode.left) {
            newNode.left.parent = newNode;
        }
        if (newNode.right) {
            newNode.right.parent = newNode;
        }

        return newNode;
    }
};
```

Você talvez tenha assumido que faríamos `map(..)` só nas propriedades `value` dos nós, mas em geral podemos de fato querer mapear os próprios nós da árvore. Então a `mapperFn(..)` recebe o nó inteiro sendo visitado, e espera receber de volta um novo nó `BinaryTree(..)`, com a transformação aplicada. Se você simplesmente devolver o mesmo nó, essa operação vai mutar sua árvore e muito provavelmente causar resultados inesperados!

Vamos mapear nossa árvore para uma lista de produtos com todos os nomes em maiúsculas:

```js
var BANANA = BinaryTree.map(
    node => BinaryTree( node.value.toUpperCase() ),
    banana
);

BinaryTree.forEach( node => console.log( node.value ), BANANA );
// APPLE APRICOT AVOCADO BANANA CANTALOUPE CHERRY CUCUMBER GRAPE
```

`BANANA` é uma árvore diferente (com todos os nós diferentes) de `banana`, assim como chamar `map(..)` num array devolve um novo array. Assim como em arrays de outros objetos/arrays, se `node.value` em si referencia algum objeto/array, você também vai precisar cuidar manualmente de copiá-lo na função de mapeamento se quiser imutabilidade mais profunda.

E o `reduce(..)`? Mesmo processo básico: fazer uma travessia em ordem dos nós da árvore. Um uso seria reduzir nossa árvore a um array dos seus valores, o que seria útil para adaptar outras operações típicas de lista. Ou podemos reduzir nossa árvore a uma concatenação de string com todos os nomes de produtos.

Vamos imitar o comportamento do `reduce(..)` de array, que torna o argumento `initialValue` opcional. Esse algoritmo é um pouco mais complicado, mas ainda administrável:

```js
BinaryTree.reduce = function reduce(reducerFn,initialValue,node){
    if (arguments.length < 3) {
        // shift the parameters since `initialValue` was omitted
        node = initialValue;
    }

    if (node) {
        let result;

        if (arguments.length < 3) {
            if (node.left) {
                result = reduce( reducerFn, node.left );
            }
            else {
                return node.right ?
                    reduce( reducerFn, node, node.right ) :
                    node;
            }
        }
        else {
            result = node.left ?
                reduce( reducerFn, initialValue, node.left ) :
                initialValue;
        }

        result = reducerFn( result, node );
        result = node.right ?
            reduce( reducerFn, result, node.right ) : result;
        return result;
    }

    return initialValue;
};
```

Vamos usar `reduce(..)` para montar nossa lista de compras (um array):

```js
BinaryTree.reduce(
    (result,node) => [ ...result, node.value ],
    [],
    banana
);
// ["apple","apricot","avocado","banana","cantaloupe"
//   "cherry","cucumber","grape"]
```

Por fim, vamos considerar `filter(..)` para a nossa árvore. Esse algoritmo é o mais complicado até agora porque efetivamente (não de fato) envolve remover nós da árvore, o que exige tratar vários casos de borda. Mas não se intimide com a implementação. Só passe por cima dela por enquanto, se preferir, e foque em como a usamos.

```js
BinaryTree.filter = function filter(predicateFn,node){
    if (node) {
        let newNode;
        let newLeft = node.left ?
            filter( predicateFn, node.left ) : undefined;
        let newRight = node.right ?
            filter( predicateFn, node.right ) : undefined;

        if (predicateFn( node )) {
            newNode = BinaryTree(
                node.value,
                node.parent,
                newLeft,
                newRight
            );
            if (newLeft) {
                newLeft.parent = newNode;
            }
            if (newRight) {
                newRight.parent = newNode;
            }
        }
        else {
            if (newLeft) {
                if (newRight) {
                    newNode = BinaryTree(
                        undefined,
                        node.parent,
                        newLeft,
                        newRight
                    );
                    newLeft.parent = newRight.parent = newNode;

                    if (newRight.left) {
                        let minRightNode = newRight;
                        while (minRightNode.left) {
                            minRightNode = minRightNode.left;
                        }

                        newNode.value = minRightNode.value;

                        if (minRightNode.right) {
                            minRightNode.parent.left =
                                minRightNode.right;
                            minRightNode.right.parent =
                                minRightNode.parent;
                        }
                        else {
                            minRightNode.parent.left = undefined;
                        }

                        minRightNode.right =
                            minRightNode.parent = undefined;
                    }
                    else {
                        newNode.value = newRight.value;
                        newNode.right = newRight.right;
                        if (newRight.right) {
                            newRight.right.parent = newNode;
                        }
                    }
                }
                else {
                    return newLeft;
                }
            }
            else {
                return newRight;
            }
        }

        return newNode;
    }
};
```

A maior parte desta listagem de código é dedicada a tratar o deslocamento das referências de pai/filho de um nó quando ele é "removido" (filtrado para fora) da estrutura de árvore duplicada.

Como exemplo para ilustrar o uso de `filter(..)`, vamos restringir nossa árvore de produtos só aos legumes:

```js
var vegetables = [ "asparagus", "avocado", "broccoli", "carrot",
    "celery", "corn", "cucumber", "lettuce", "potato", "squash",
    "zucchini" ];

var whatToBuy = BinaryTree.filter(
    // filter the produce list only for vegetables
    node => vegetables.indexOf( node.value ) != -1,
    banana
);

// shopping list
BinaryTree.reduce(
    (result,node) => [ ...result, node.value ],
    [],
    whatToBuy
);
// ["avocado","cucumber"]
```

**Nota:** Não estamos fazendo nenhum esforço para rebalancear uma árvore depois de qualquer uma das operações `map`/`reduce`/`filter` em BSTs. Tecnicamente, isso significa que os resultados não são eles próprios árvores binárias de *busca*. A maioria dos valores de JS tem uma operação razoável de comparação menor-que (`<`) com a qual poderíamos rebalancear essa árvore, mas alguns valores (como promises) não teriam tal definição. Para manter este capítulo com um tamanho prático, vamos deixar essa complicação de lado.

Você provavelmente vai usar a maioria das operações em lista deste capítulo no contexto de arrays simples. Mas agora vimos que os conceitos se aplicam a quaisquer estruturas de dados e operações de que você precise. Essa é uma expressão poderosa de como FP pode ser amplamente aplicado a muitos cenários diferentes de aplicação!

## Resumo

Três operações em lista comuns e poderosas que vimos:

* `map(..)`: Transforma valores enquanto os projeta para uma nova lista.
* `filter(..)`: Seleciona ou exclui valores enquanto os projeta para uma nova lista.
* `reduce(..)`: Combina valores de uma lista para produzir algum outro valor (normalmente, mas nem sempre, não-lista).

Outras operações mais avançadas úteis no processamento de listas: `unique(..)`, `flatten(..)` e `merge(..)`.

Fusão usa composição de funções para consolidar múltiplas chamadas `map(..)` adjacentes. É principalmente uma otimização de desempenho, mas também melhora a natureza declarativa das suas operações em lista.

Listas normalmente são visualizadas como arrays, mas podem ser generalizadas como qualquer estrutura de dados que represente/produza uma coleção ordenada de valores. Assim, todas essas "operações em lista" são na verdade "operações em estrutura de dados".
