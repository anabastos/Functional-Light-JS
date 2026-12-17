# Functional-Light JavaScript
# Capítulo 4: Compondo Funções

A essa altura, espero que você já esteja bem mais à vontade com o que significa usar funções para programação funcional.

Um programador funcional enxerga cada função do seu programa como uma pecinha de Lego. Ele reconhece o tijolo azul 2x2 de relance, sabe exatamente como funciona e o que pode fazer com ele. Quando começa a montar um modelo de Lego maior e mais complexo, na medida em que precisa de cada peça seguinte, já tem instinto para saber qual das suas muitas peças sobressalentes pegar.

Mas às vezes você pega o tijolo azul 2x2 e o tijolo cinza 4x1, encaixa os dois de um jeito específico, e percebe: "essa é uma peça útil, que eu preciso o tempo todo".

Então agora você inventou uma nova "peça", a combinação de duas outras peças, e pode recorrer a esse tipo de peça sempre que precisar. É mais eficaz reconhecer e usar esse bloco composto azul-cinza em L onde ele é necessário do que pensar em montar os dois tijolos separados a cada vez.

Funções vêm em vários formatos e tamanhos. E podemos definir uma certa combinação delas para criar uma nova função composta que será útil em várias partes do programa. Esse processo de usar funções em conjunto se chama composição.

Composição é como um programador funcional modela o fluxo de dados pelo programa. De certo modo, é o conceito mais fundamental de toda a FP, porque sem ela você não consegue modelar dados e mudanças de estado de forma declarativa. Em outras palavras, todo o resto da FP desabaria sem a composição.

## Saída para Entrada

Já vimos alguns exemplos de composição. Por exemplo, nossa discussão de [`unary(..)` no Capítulo 3](ch3.md/#user-content-unary) incluía esta expressão: [`[..].map(unary(parseInt))`](ch3.md/#user-content-mapunary). Pense no que está acontecendo ali.

Para compor duas funções, você passa a saída da primeira chamada como entrada da segunda chamada. Em `map(unary(parseInt))`, a chamada `unary(parseInt)` retorna um valor (uma função); esse valor é passado diretamente como argumento para `map(..)`, que retorna um array.

Para dar um passo atrás e visualizar o fluxo conceitual dos dados, considere:

```txt
arrayValue <-- map <-- unary <-- parseInt
```

`parseInt` é a entrada de `unary(..)`. A saída de `unary(..)` é a entrada de `map(..)`. A saída de `map(..)` é `arrayValue`. Essa é a composição de `map(..)` e `unary(..)`.

**Nota:** A orientação da direita para a esquerda aqui é proposital, ainda que pareça estranha neste ponto do seu aprendizado. Vamos voltar a explicar isso com mais calma depois.

Pense nesse fluxo de dados como uma esteira numa fábrica de doces, em que cada operação é uma etapa do processo de esfriar, cortar e embrulhar um doce. Vamos usar a metáfora da fábrica de doces ao longo deste capítulo para explicar o que é composição.

<p align="center">
    <img src="images/fig2.png">
</p>

Vamos examinar a composição em ação, uma etapa de cada vez. Considere estas duas utilidades que você pode ter no seu programa:

```js
function words(str) {
    return String( str )
        .toLowerCase()
        .split( /\s|\b/ )
        .filter( function alpha(v){
            return /^[\w]+$/.test( v );
        } );
}

function unique(list) {
    var uniqList = [];

    for (let v of list) {
        // value not yet in the new list?
        if (uniqList.indexOf( v ) === -1 ) {
            uniqList.push( v );
        }
    }

    return uniqList;
}
```

`words(..)` divide uma string num array de palavras. `unique(..)` recebe uma lista de palavras e a filtra para que não sobre nenhuma palavra repetida.

Para usar essas duas utilidades na análise de um texto:

```js
var text = "To compose two functions together, pass the \
output of the first function call as the input of the \
second function call.";

var wordsFound = words( text );
var wordsUsed = unique( wordsFound );

wordsUsed;
// ["to","compose","two","functions","together","pass",
// "the","output","of","first","function","call","as",
// "input","second"]
```

Chamamos de `wordsFound` o array que sai de `words(..)`. A entrada de `unique(..)` também é um array, então podemos passar `wordsFound` para ela.

De volta à linha de montagem da fábrica de doces: a primeira máquina recebe como "entrada" o chocolate derretido, e sua "saída" é um bloco de chocolate moldado e resfriado. A máquina seguinte, um pouco mais adiante na linha, recebe como "entrada" o bloco de chocolate, e sua "saída" é um doce de chocolate já cortado. Em seguida, uma máquina da linha pega os pedacinhos de doce da esteira e entrega balas embrulhadas, prontas para ensacar e despachar.

<img src="images/fig3.png" align="right" width="9%" hspace="20">

A fábrica de doces vai razoavelmente bem com esse processo, mas, como toda empresa, a diretoria não para de procurar formas de crescer.

Para acompanhar a demanda por mais produção de doces, eles decidem tirar a geringonça da esteira e simplesmente empilhar as três máquinas uma sobre a outra, de modo que a válvula de saída de uma fique ligada direto na válvula de entrada da que está logo abaixo. Não existe mais aquele espaço enorme desperdiçado onde um bloco de chocolate descia devagar e barulhento pela esteira da primeira máquina até a segunda.

Essa inovação economiza muito espaço no chão de fábrica, então a diretoria fica feliz, certa de que vai produzir mais doces por dia!

O equivalente em código dessa configuração melhorada da fábrica é pular a etapa intermediária (a variável `wordsFound` do trecho anterior) e simplesmente usar as duas chamadas de função juntas:

```js
var wordsUsed = unique( words( text ) );
```

**Nota:** Embora normalmente leiamos as chamadas de função da esquerda para a direita — `unique(..)` e depois `words(..)` — a ordem das operações na verdade é mais da direita para a esquerda, ou de dentro para fora. `words(..)` vai rodar primeiro, e depois `unique(..)`. Mais adiante vamos falar de um padrão que faz a ordem de execução coincidir com a nossa leitura natural da esquerda para a direita, chamado `pipe(..)`.

As máquinas empilhadas até funcionam, mas é meio desajeitado ficar com fios pendurados para todo lado. Quanto mais dessas pilhas de máquinas eles criam, mais bagunçado fica o chão de fábrica. E o esforço para montar e manter todas essas pilhas consome um tempo danado.

<img src="images/fig4.png" align="left" width="15%" hspace="20">

Certa manhã, uma engenheira da fábrica de doces tem uma grande ideia. Ela percebe que seria muito mais eficiente fazer uma caixa externa para esconder todos os fios; por dentro, as três máquinas ficam ligadas entre si, e por fora tudo fica limpo e organizado. No topo dessa nova e elegante máquina há uma válvula para despejar o chocolate derretido, e na parte de baixo uma válvula que cospe as balas de chocolate embrulhadas. Genial!

Essa única máquina composta é muito mais fácil de transportar e instalar onde a fábrica precisar dela. Os trabalhadores do chão de fábrica ficam ainda mais felizes, porque não precisam mais mexer em botões e mostradores de três máquinas separadas; rapidinho eles passam a preferir a máquina única e elegante.

Voltando ao código: agora percebemos que o par `words(..)` e `unique(..)`, nessa ordem específica de execução (pense: Lego composto), é algo que poderíamos usar em várias outras partes da aplicação. Então vamos definir uma função composta que junta as duas:

```js
function uniqueWords(str) {
    return unique( words( str ) );
}
```

`uniqueWords(..)` recebe uma string e retorna um array. É uma composição das duas funções, `unique(..)` e `words(..)`; ela cria este fluxo de dados:

```txt
wordsUsed <-- unique <-- words <-- text
```

Você provavelmente já reconheceu: a revolução em curso no design da fábrica de doces é a composição de funções.

### Construindo Máquinas

A fábrica de doces vai tocando bem, e graças a todo o espaço economizado agora sobra lugar de sobra para experimentar novos tipos de doce. Em cima do sucesso anterior, a diretoria está animada para continuar inventando novas máquinas compostas e elegantes para o sortimento crescente de doces.

Mas os engenheiros da fábrica penam para acompanhar, porque cada vez que é preciso fazer um novo tipo de máquina composta e elegante, eles gastam um bom tempo construindo a nova caixa externa e encaixando as máquinas individuais dentro dela.

Então os engenheiros procuram um fornecedor de máquinas industriais. Ficam espantados ao descobrir que o fornecedor oferece uma máquina **fabricante de máquinas**! Por incrível que pareça, eles compram uma máquina capaz de pegar um par das máquinas menores da fábrica — a de resfriar chocolate e a de cortar, por exemplo — e ligá-las automaticamente, ainda embrulhando tudo numa caixa maior, limpinha. Isso certamente vai fazer a fábrica de doces decolar!

<p align="center">
    <img src="images/fig5.png" width="50%">
</p>

De volta à terra do código, vamos considerar uma utilidade chamada `compose2(..)` que cria a composição de duas funções automaticamente, exatamente do mesmo jeito que fizemos à mão:

```js
function compose2(fn2,fn1) {
    return function composed(origValue){
        return fn2( fn1( origValue ) );
    };
}

// or the ES6 => form
var compose2 =
    (fn2,fn1) =>
        origValue =>
            fn2( fn1( origValue ) );
```

Você notou que definimos a ordem dos parâmetros como `fn2,fn1`, e mais: que é a segunda função listada (ou seja, o parâmetro `fn1`) que roda primeiro, e depois a primeira função listada (`fn2`)? Em outras palavras, as funções se compõem da direita para a esquerda.

Pode parecer uma escolha estranha, mas há motivos para ela. A maioria das bibliotecas de FP típicas define seu `compose(..)` para trabalhar da direita para a esquerda em termos de ordenação, então vamos seguir essa convenção.

Mas por quê? Acho que a explicação mais fácil (mas talvez não a mais historicamente precisa) é que listamos as funções na ordem em que elas são escritas no código manual, ou melhor, na ordem em que as encontramos ao ler da esquerda para a direita.

`unique(words(str))` lista as funções na ordem da esquerda para a direita `unique, words`, então fazemos nossa utilidade `compose2(..)` aceitá-las nessa ordem também. A ordem de execução é da direita para a esquerda, mas a ordem no código é da esquerda para a direita. Preste bem atenção para manter essas duas coisas distintas na cabeça.

Agora, a definição mais eficiente da máquina de fazer doces é:

```js
var uniqueWords = compose2( unique, words );
```

### Variação de Composição

Pode parecer que a combinação `<-- unique <-- words` é a única ordem em que essas duas funções podem ser compostas. Mas na verdade podemos compô-las na ordem oposta para criar uma utilidade com uma finalidade um pouco diferente:

```js
var letters = compose2( words, unique );

var chars = letters( "How are you Henry?" );
chars;
// ["h","o","w","a","r","e","y","u","n"]
```

Isso funciona porque a utilidade `words(..)`, por segurança com tipos de valor, primeiro converte sua entrada em string usando `String(..)`. Então o array que `unique(..)` retorna — agora a entrada de `words(..)` — vira a string `"H,o,w, ,a,r,e,y,u,n,?"`, e o resto do comportamento de `words(..)` processa essa string no array `chars`.

Reconheço que este é um exemplo forçado. Mas o ponto é que composições de funções nem sempre são unidirecionais. Às vezes colocamos o tijolo cinza em cima do azul, e às vezes colocamos o azul em cima.

É melhor a fábrica de doces tomar cuidado se tentar colocar as balas embrulhadas na máquina que mistura e resfria o chocolate!

## Composição Geral

Se conseguimos definir a composição de duas funções, basta continuar para suportar a composição de qualquer número de funções. O fluxo geral de visualização de dados para qualquer número de funções compostas fica assim:

```txt
finalValue <-- func1 <-- func2 <-- ... <-- funcN <-- origValue
```

<p align="center">
    <img src="images/fig6.png" width="50%">
</p>

Agora a fábrica de doces tem a melhor máquina de todas: uma máquina que pega qualquer número de máquinas menores separadas e cospe uma máquina grande e elegante que executa cada etapa na ordem. É uma operação de doces e tanto! É o sonho do Willy Wonka!

Podemos implementar uma utilidade `compose(..)` geral assim:

<a name="generalcompose"></a>

```js
function compose(...fns) {
    return function composed(result){
        // copy the array of functions
        var list = [...fns];

        while (list.length > 0) {
            // take the last function off the end of the list
            // and execute it
            result = list.pop()( result );
        }

        return result;
    };
}

// or the ES6 => form
var compose =
    (...fns) =>
        result => {
            var list = [...fns];

            while (list.length > 0) {
                // take the last function off the end of the list
                // and execute it
                result = list.pop()( result );
            }

            return result;
        };
```

**Atenção:** `fns` é um array de argumentos coletados, não um array passado de fora, e por isso é local a `compose(..)`. É tentador pensar que o `[...fns]` seria, então, desnecessário. Porém, nesta implementação específica, o `.pop()` dentro da função interna `composed(..)` está mutando a lista, então, se não fizéssemos uma cópia a cada vez, a função composta retornada só poderia ser usada de forma confiável uma vez. Vamos revisitar esse perigo no [Capítulo 6](ch6.md/#user-content-hiddenmutation).

Agora vejamos um exemplo de composição de mais de duas funções. Lembrando do nosso exemplo de composição `uniqueWords(..)`, vamos acrescentar um `skipShortWords(..)` à mistura:

```js
function skipShortWords(words) {
    var filteredWords = [];

    for (let word of words) {
        if (word.length > 4) {
            filteredWords.push( word );
        }
    }

    return filteredWords;
}
```

Vamos definir `biggerWords(..)`, que inclui `skipShortWords(..)`. O equivalente em composição manual é `skipShortWords( unique( words( text ) ) )`, então vamos fazer isso com `compose(..)`:

```js
var text = "To compose two functions together, pass the \
output of the first function call as the input of the \
second function call.";

var biggerWords = compose( skipShortWords, unique, words );

var wordsUsed = biggerWords( text );

wordsUsed;
// ["compose","functions","together","output","first",
// "function","input","second"]
```

Para fazer algo mais interessante com composição, vamos usar [`partialRight(..)`, que vimos pela primeira vez no Capítulo 3](ch3.md/#user-content-partialright). Podemos construir uma aplicação parcial à direita do próprio `compose(..)`, pré-especificando o segundo e o terceiro argumentos (`unique(..)` e `words(..)`, respectivamente); vamos chamá-la de `filterWords(..)`.

Depois, podemos completar a composição várias vezes chamando `filterWords(..)`, mas com primeiros argumentos diferentes a cada vez:

```js
// Note: uses a `<= 4` check instead of the `> 4` check
// that `skipShortWords(..)` uses
function skipLongWords(list) { /* .. */ }

var filterWords = partialRight( compose, unique, words );

var biggerWords = filterWords( skipShortWords );
var shorterWords = filterWords( skipLongWords );

biggerWords( text );
// ["compose","functions","together","output","first",
// "function","input","second"]

shorterWords( text );
// ["to","two","pass","the","of","call","as"]
```

Pare um instante para pensar no que a aplicação parcial à direita sobre `compose(..)` nos dá. Ela permite especificar de antemão a(s) primeira(s) etapa(s) de uma composição, e então criar variações especializadas dessa composição com etapas subsequentes diferentes (`biggerWords(..)` e `shorterWords(..)`). Esse é um dos truques mais poderosos da FP!

Você também pode fazer `curry(..)` de uma composição em vez de aplicação parcial, embora, por causa da ordenação da direita para a esquerda, você vá querer mais frequentemente `curry( reverseArgs(compose), ..)` do que simplesmente `curry( compose, ..)`.

**Nota:** Como `curry(..)` (pelo menos [do jeito que implementamos no Capítulo 3](ch3.md/#user-content-curry)) depende de detectar a aridade (`length`) ou de tê-la especificada manualmente, e `compose(..)` é uma função variádica, você vai precisar especificar a aridade pretendida à mão, tipo `curry(.. , 3)`.

### Implementações Alternativas

Talvez você nunca implemente seu próprio `compose(..)` para usar em produção, e use apenas a implementação de alguma biblioteca como ela vem. Mas eu descobri que entender como isso funciona por baixo dos panos ajuda muito a consolidar os conceitos gerais de FP.

Então vamos examinar algumas opções diferentes de implementação de `compose(..)`. Também vamos ver que cada implementação tem seus prós e contras, especialmente em desempenho.

Vamos olhar a [utilidade `reduce(..)` em detalhe no Capítulo 9](ch9.md/#redução), mas por ora basta saber que ela reduz uma lista (array) a um único valor finito. É tipo um loop chique.

Por exemplo, se você fizesse uma redução por soma numa lista de números (como `[1,2,3,4,5,6]`), você percorreria a lista somando conforme avança. A redução somaria `1` com `2`, somaria esse resultado com `3`, depois somaria esse resultado com `4`, e assim por diante, chegando à soma final: `21`.

A versão original de `compose(..)` usa um loop e calcula de imediato (ou seja, ansiosamente) o resultado de uma chamada para passar à seguinte. Isso é uma redução de uma lista de funções, então podemos fazer a mesma coisa com `reduce(..)`:

<a name="composereduce"></a>

```js
function compose(...fns) {
    return function composed(result){
        return [...fns].reverse().reduce( function reducer(result,fn){
            return fn( result );
        }, result );
    };
}

// or the ES6 => form
var compose = (...fns) =>
    result =>
        [...fns].reverse().reduce(
            (result,fn) =>
                fn( result )
            , result
        );
```

**Nota:** Esta implementação de `compose(..)` usa `[...fns].reverse().reduce(..)` para reduzir da direita para a esquerda. Vamos [revisitar `compose(..)` no Capítulo 9](ch9.md/#user-content-composereduceright), usando `reduceRight(..)` para essa finalidade.

Repare que o loop do `reduce(..)` acontece toda vez que a função final `composed(..)` roda, e que cada `result(..)` intermediário é repassado à iteração seguinte como entrada da próxima chamada.

A vantagem desta implementação é que o código é mais conciso e também usa uma construção de FP bem conhecida: `reduce(..)`. E o desempenho dela também é parecido com o da versão original com loop `for`.

Porém, esta implementação tem a limitação de que a função composta externa (ou seja, a primeira função da composição) só pode receber um único argumento. A maioria das outras implementações repassa todos os argumentos para essa primeira chamada. Se toda função da composição for unária, isso não é problema. Mas se você precisa passar vários argumentos para essa primeira chamada, vai querer outra implementação.

Para corrigir essa limitação de argumento único na primeira chamada, podemos continuar usando `reduce(..)`, mas produzindo um empacotamento com avaliação preguiçosa:

```js
function compose(...fns) {
    return fns.reverse().reduce( function reducer(fn1,fn2){
        return function composed(...args){
            return fn2( fn1( ...args ) );
        };
    } );
}

// or the ES6 => form
var compose =
    (...fns) =>
        fns.reverse().reduce( (fn1,fn2) =>
            (...args) =>
                fn2( fn1( ...args ) )
        );
```

Repare que retornamos diretamente o resultado da chamada `reduce(..)`, que é em si uma função, e não um resultado calculado. *Essa* função nos deixa passar quantos argumentos quisermos, repassando todos eles pela linha até a primeira chamada da composição, e depois fazendo cada resultado subir de volta por cada chamada seguinte.

Em vez de calcular o resultado corrente e repassá-lo conforme o loop do `reduce(..)` avança, esta implementação roda o loop do `reduce(..)` **uma única vez**, logo de início, no momento da composição, e adia todos os cálculos das chamadas de função — o que chamamos de cálculo preguiçoso. Cada resultado parcial da redução é uma função cada vez mais envolvida.

Quando você chama a função composta final e fornece um ou mais argumentos, todos os níveis da função grande e aninhada, da chamada mais interna à mais externa, são executados em sucessão inversa (não por um loop).

As características de desempenho potencialmente serão diferentes das da implementação anterior, baseada em `reduce(..)`. Aqui, `reduce(..)` roda só uma vez para produzir uma função composta grande, e depois essa chamada de função composta simplesmente executa todas as suas funções aninhadas a cada chamada. Na versão anterior, o `reduce(..)` rodava a cada chamada.

Os resultados podem variar quanto a qual implementação é melhor, mas tenha em mente que esta última não tem a limitação de quantidade de argumentos que a anterior tem.

Também podemos definir `compose(..)` usando recursão. A definição recursiva de `compose(fn1,fn2, .. fnN)` ficaria assim:

```txt
compose( compose(fn1,fn2, .. fnN-1), fnN );
```

**Nota:** Vamos cobrir recursão com mais detalhe no [Capítulo 8](ch8.md), então, se essa abordagem parecer confusa, não se preocupe por enquanto. Ou vá ler aquele capítulo, depois volte e releia esta nota. :)

Veja como implementamos `compose(..)` com recursão:

```js
function compose(...fns) {
    // pull off the last two arguments
    var [ fn1, fn2, ...rest ] = fns.reverse();

    var composedFn = function composed(...args){
        return fn2( fn1( ...args ) );
    };

    if (rest.length == 0) return composedFn;

    return compose( ...rest.reverse(), composedFn );
}

// or the ES6 => form
var compose =
    (...fns) => {
        // pull off the last two arguments
        var [ fn1, fn2, ...rest ] = fns.reverse();

        var composedFn =
            (...args) =>
                fn2( fn1( ...args ) );

        if (rest.length == 0) return composedFn;

        return compose( ...rest.reverse(), composedFn );
    };
```

Acho que o benefício de uma implementação recursiva é sobretudo conceitual. Pessoalmente, acho muito mais fácil pensar numa ação repetitiva em termos recursivos do que num loop em que preciso acompanhar o resultado corrente, então prefiro que o código expresse isso desse jeito.

Outras pessoas vão achar a abordagem recursiva bem mais assustadora de acompanhar mentalmente. Convido você a tirar suas próprias conclusões.

## Composição Reordenada

Falamos antes sobre a ordenação da direita para a esquerda nas implementações padrão de `compose(..)`. A vantagem está em listar os argumentos (funções) na mesma ordem em que eles apareceriam se a composição fosse feita à mão.

A desvantagem é que eles ficam listados na ordem inversa da execução, o que pode confundir. Também era mais desajeitado ter que usar `partialRight(compose, ..)` para pré-especificar a(s) *primeira(s)* função(ões) a executar na composição.

A ordenação inversa, compondo da esquerda para a direita, tem um nome comum: `pipe(..)`. Dizem que o nome vem do mundo Unix/Linux, onde vários programas são encadeados "canalizando" (operador `|`) a saída do primeiro para dentro da entrada do segundo, e assim por diante (ou seja, `ls -la | grep "foo" | less`).

`pipe(..)` é idêntico a `compose(..)`, exceto que processa a lista de funções na ordem da esquerda para a direita:

```js
function pipe(...fns) {
    return function piped(result){
        var list = [...fns];

        while (list.length > 0) {
            // take the first function from the list
            // and execute it
            result = list.shift()( result );
        }

        return result;
    };
}
```

Na verdade, poderíamos simplesmente definir `pipe(..)` como a inversão de argumentos de `compose(..)`:

```js
var pipe = reverseArgs( compose );
```

Foi fácil!

Lembre deste exemplo da composição geral de antes:

```js
var biggerWords = compose( skipShortWords, unique, words );
```

Para expressar isso com `pipe(..)`, basta inverter a ordem em que listamos:

```js
var biggerWords = pipe( words, unique, skipShortWords );
```

A vantagem de `pipe(..)` é que ele lista as funções na ordem de execução, o que às vezes reduz a confusão de quem lê. Pode ser mais simples ler o código `pipe( words, unique, skipShortWords )` e reconhecer que está executando `words(..)` primeiro, depois `unique(..)` e, por fim, `skipShortWords(..)`.

`pipe(..)` também é útil quando você quer aplicar parcialmente a(s) *primeira(s)* função(ões) que executam. Antes fizemos isso com aplicação parcial à direita de `compose(..)`.

Compare:

```js
var filterWords = partialRight( compose, unique, words );

// vs

var filterWords = partial( pipe, words, unique );
```

Como você deve lembrar da nossa primeira implementação de [`partialRight(..)` no Capítulo 3](ch3.md/#user-content-partialright), ela usa `reverseArgs(..)` por baixo dos panos, exatamente como nosso `pipe(..)` faz agora. Então chegamos ao mesmo resultado de qualquer jeito.

*Neste caso específico*, a leve vantagem de desempenho de usar `pipe(..)` vem do fato de que, como não estamos tentando preservar a ordem de argumentos da direita para a esquerda do `compose(..)`, não precisamos inverter a ordem dos argumentos de volta, como fazemos dentro de `partialRight(..)`. Então `partial(pipe, ..)` é um pouco mais eficiente aqui do que `partialRight(compose, ..)`.

## Abstração

A abstração pesa muito no nosso raciocínio sobre composição, então vamos examiná-la com mais detalhe.

Assim como aplicação parcial e currying (veja o [Capítulo 3](ch3.md/#alguns-agora-outros-depois)) permitem uma progressão de funções generalizadas para especializadas, podemos abstrair extraindo a generalidade comum entre duas ou mais tarefas. A parte geral é definida uma vez só, para evitar repetição. Para realizar a especialização de cada tarefa, a parte geral é parametrizada.

Por exemplo, considere este código (obviamente forçado):

```js
function saveComment(txt) {
    if (txt != "") {
        comments[comments.length] = txt;
    }
}

function trackEvent(evt) {
    if (evt.name !== undefined) {
        events[evt.name] = evt;
    }
}
```

As duas utilidades estão armazenando um valor numa fonte de dados. Essa é a generalidade. A especialidade é que uma delas coloca o valor no fim de um array, enquanto a outra define o valor numa propriedade de um objeto.

Então vamos abstrair:

```js
function storeData(store,location,value) {
    store[location] = value;
}

function saveComment(txt) {
    if (txt != "") {
        storeData( comments, comments.length, txt );
    }
}

function trackEvent(evt) {
    if (evt.name !== undefined) {
        storeData( events, evt.name, evt );
    }
}
```

A tarefa geral de referenciar uma propriedade num objeto (ou array, graças à conveniente sobrecarga de operador do `[ ]` em JS) e definir seu valor foi abstraída numa função própria, `storeData(..)`. Embora essa utilidade tenha só uma linha de código agora, dá para imaginar outros comportamentos gerais comuns às duas tarefas, como gerar um ID numérico único ou guardar um timestamp junto com o valor.

Se repetirmos o comportamento geral comum em vários lugares, corremos o risco de manutenção de mudar algumas instâncias e esquecer outras. Há um princípio em jogo nesse tipo de abstração, frequentemente chamado de "don't repeat yourself" (DRY).

DRY busca ter uma única definição no programa para cada tarefa. Um outro aforismo para motivar a codificação DRY é que programadores são, no geral, preguiçosos e não querem fazer trabalho desnecessário.

A abstração pode ser levada longe demais. Considere:

```js
function conditionallyStoreData(store,location,value,checkFn) {
    if (checkFn( value, store, location )) {
        store[location] = value;
    }
}

function notEmpty(val) { return val != ""; }

function isUndefined(val) { return val === undefined; }

function isPropUndefined(val,obj,prop) {
    return isUndefined( obj[prop] );
}

function saveComment(txt) {
    conditionallyStoreData( comments, comments.length, txt, notEmpty );
}

function trackEvent(evt) {
    conditionallyStoreData( events, evt.name, evt, isPropUndefined );
}
```

No esforço de ser DRY e evitar repetir um `if`, movemos a condicional para dentro da abstração geral. Também assumimos que *talvez* tenhamos, no futuro, verificações de strings não vazias ou de valores não `undefined` em outros pontos do programa, então é bom já deixar essas verificações DRY também!

Este código *é* mais DRY, mas até demais. Programadores precisam tomar cuidado para aplicar o nível adequado de abstração a cada parte do programa, nem mais, nem menos.

Quanto à nossa discussão maior sobre composição de funções neste capítulo, pode parecer que o benefício dela é esse tipo de abstração DRY. Mas não pule para essa conclusão, porque acho que a composição na verdade serve a um propósito mais importante no nosso código.

Além disso, **a composição é útil mesmo quando existe só uma ocorrência de alguma coisa** (nenhuma repetição para eliminar com DRY).

### Separação Permite Foco

Além de generalização versus especialização, acho que existe outra definição mais útil de abstração, revelada por esta citação:

> ... abstração é um processo pelo qual o programador associa um nome a um fragmento de programa potencialmente complicado, que pode então ser pensado em termos do seu propósito ou função, em vez de em termos de como essa função é alcançada. Ao esconder detalhes irrelevantes, a abstração reduz a complexidade conceitual, tornando possível ao programador focar num subconjunto administrável do texto do programa a qualquer momento.
>
> Michael L. Scott, Programming Language Pragmatics<a href="#user-content-footnote-1"><sup>1</sup></a>

O ponto que essa citação faz é que a abstração — de modo geral, extrair um pedaço de código para uma função própria — serve ao propósito principal de separar duas peças de funcionalidade, de modo que seja possível focar em cada uma delas independentemente da outra.

Note que abstração, nesse sentido, não tem exatamente a intenção de *esconder* detalhes, como se tratássemos as coisas como caixas-pretas que *nunca* examinamos.

Nessa citação, "irrelevante", no que diz respeito ao que é escondido, não deve ser entendido como um julgamento qualitativo absoluto, mas relativo ao que você quer focar em determinado momento. Em outras palavras, quando separamos X de Y, se eu quero focar em X, Y é irrelevante naquele momento. Em outro momento, se quero focar em Y, X é irrelevante naquele momento.

**Não estamos abstraindo para esconder detalhes; estamos separando detalhes para melhorar o foco.**

Lembre que, no começo do livro, eu disse que o objetivo da FP é criar código mais legível e compreensível. Uma forma eficaz de fazer isso é desembaraçar código complectido (leia: firmemente trançado, como fios de corda) em peças de código separadas e mais simples (leia: frouxamente ligadas). Assim, quem lê não se distrai com os detalhes de uma parte enquanto procura os detalhes da outra.

Nosso objetivo maior não é implementar algo só uma vez, como no espírito do DRY. Na verdade, às vezes vamos até repetir código de propósito.

Como [afirmamos no Capítulo 3](ch3.md/#por-que-currying-e-aplicação-parcial), o objetivo principal da abstração é implementar coisas separadas, separadamente. Estamos tentando melhorar o foco, porque isso melhora a legibilidade.

Ao separar duas ideias, inserimos uma fronteira semântica entre elas, o que nos dá a capacidade de focar em cada lado independentemente do outro. Em muitos casos, essa fronteira semântica é algo como o nome de uma função. A implementação da função foca em *como* calcular alguma coisa, e o ponto de chamada que usa essa função pelo nome foca no *que* fazer com a saída dela. Abstraímos o *como* do *que*, para que fiquem separados e possam ser raciocinados separadamente.

Outra forma de descrever esse objetivo é com o estilo de programação imperativo versus declarativo. Código imperativo se preocupa principalmente em declarar explicitamente *como* realizar uma tarefa. Código declarativo declara *qual* deve ser o resultado e deixa a implementação para alguma outra responsabilidade.

Código declarativo abstrai o *que* do *como*. Normalmente a codificação declarativa é preferida em legibilidade à imperativa, embora nenhum programa (exceto, claro, código de máquina com 1s e 0s) seja totalmente de um tipo ou de outro. O programador precisa buscar equilíbrio entre os dois.

O ES6 acrescentou muitas facilidades sintáticas que transformam operações imperativas antigas em formas declarativas mais novas. Talvez uma das mais claras seja a desestruturação. Desestruturação é um padrão de atribuição que descreve como um valor composto (objeto, array) é desmontado nos valores que o constituem.

Veja um exemplo de desestruturação de array:

```js
function getData() {
    return [1,2,3,4,5];
}

// imperative
var tmp = getData();
var a = tmp[0];
var b = tmp[3];

// declarative
var [ a ,,, b ] = getData();
```

O *que* é atribuir o primeiro valor do array a `a` e o quarto valor a `b`. O *como* é obter uma referência ao array (`tmp`) e referenciar manualmente os índices `0` e `3` nas atribuições a `a` e `b`, respectivamente.

A desestruturação de array *esconde* a atribuição? Depende do ponto de vista. Eu afirmo que ela simplesmente separa o *que* do *como*. O motor do JS continua fazendo as atribuições, mas isso evita que você precise se distrair com *como* elas são feitas.

Em vez disso, você lê `[ a ,,, b ] = ..` e consegue ver o padrão de atribuição apenas dizendo *o que* vai acontecer. Desestruturação de array é um exemplo de abstração declarativa.

### Composição como Abstração

O que tudo isso tem a ver com composição de funções? Composição de funções também é abstração declarativa.

Lembre do exemplo de `shorterWords(..)` de antes. Vamos comparar uma definição imperativa e uma declarativa para ele:

```js
// imperative
function shorterWords(text) {
    return skipLongWords( unique( words( text ) ) );
}

// declarative
var shorterWords = compose( skipLongWords, unique, words );
```

A forma declarativa foca no *que* — essas três funções canalizam dados de uma string para uma lista de palavras mais curtas — e deixa o *como* para os internos de `compose(..)`.

Num sentido maior, a linha `shorterWords = compose(..)` explica o *como* para definir uma utilidade `shorterWords(..)`, deixando esta linha declarativa em outro ponto do código para focar apenas no *que*:

```js
shorterWords( text );
```

A composição abstrai a obtenção de uma lista de palavras mais curtas dos passos necessários para isso.

Por contraste, e se não tivéssemos usado a abstração por composição?

```js
var wordsFound = words( text );
var uniqueWordsFound = unique( wordsFound );
skipLongWords( uniqueWordsFound );
```

Ou ainda:

```js
skipLongWords( unique( words( text ) ) );
```

Qualquer uma dessas duas versões demonstra um estilo mais imperativo, em contraste com o estilo declarativo anterior. O foco de quem lê nesses dois trechos fica irremediavelmente preso ao *como* e menos no *que*.

Composição de funções não é só sobre economizar código com DRY. Mesmo que o uso de `shorterWords(..)` aconteça num único lugar — então não há repetição a evitar! — separar o *como* do *que* ainda melhora nosso código.

Composição é uma ferramenta poderosa de abstração que transforma código imperativo em código declarativo mais legível.

## Revisitando os Pontos

Agora que cobrimos composição a fundo (um truque que vai ser imensamente útil em muitas áreas da FP), vamos vê-la em ação revisitando o estilo point-free do [Capítulo 3, "Sem Pontos"](ch3.md/#sem-pontos), com um cenário bem mais complexo de refatorar:

```js
// given: ajax( url, data, cb )

var getPerson = partial( ajax, "http://some.api/person" );
var getLastOrder = partial( ajax, "http://some.api/order", { id: -1 } );

getLastOrder( function orderFound(order){
    getPerson( { id: order.personId }, function personFound(person){
        output( person.name );
    } );
} );
```

Os "pontos" que gostaríamos de remover são as referências aos parâmetros `order` e `person`.

Vamos começar tentando tirar o "ponto" `person` da função `personFound(..)`. Para isso, primeiro vamos definir:

```js
function extractName(person) {
    return person.name;
}
```

Considere que essa operação poderia ser expressa em termos genéricos: extrair qualquer propriedade, pelo nome, de qualquer objeto. Vamos chamar essa utilidade de `prop(..)`:

```js
function prop(name,obj) {
    return obj[name];
}

// or the ES6 => form
var prop =
    (name,obj) =>
        obj[name];
```

Já que estamos lidando com propriedades de objeto, vamos também definir a utilidade oposta: `setProp(..)`, para definir o valor de uma propriedade num objeto.

Porém, queremos tomar cuidado para não simplesmente mutar um objeto existente, mas criar um clone do objeto, fazer a mudança no clone e retorná-lo. As razões para esse cuidado serão discutidas em detalhe no [Capítulo 5](ch5.md).

<a name="setprop"></a>

```js
function setProp(name,obj,val) {
    var o = Object.assign( {}, obj );
    o[name] = val;
    return o;
}
```

Agora, para definir um `extractName(..)` que puxa uma propriedade `"name"` de um objeto, vamos aplicar parcialmente `prop(..)`:

```js
var extractName = partial( prop, "name" );
```

**Nota:** Não deixe passar que o `extractName(..)` aqui ainda não extraiu nada de fato. Aplicamos parcialmente `prop(..)` para criar uma função que está esperando para extrair a propriedade `"name"` do objeto que passarmos. Também poderíamos ter feito isso com `curry(prop)("name")`.

Em seguida, vamos estreitar o foco das chamadas de busca aninhadas do nosso exemplo para isto:

```js
getLastOrder( function orderFound(order){
    getPerson( { id: order.personId }, outputPersonName );
} );
```

Como podemos definir `outputPersonName(..)`? Para visualizar o que precisamos, pense no fluxo de dados desejado:

```txt
output <-- extractName <-- person
```

`outputPersonName(..)` precisa ser uma função que recebe um valor (objeto), passa esse valor para `extractName(..)` e depois passa o resultado para `output(..)`.

Espero que você tenha reconhecido que isso é uma operação de `compose(..)`. Então podemos definir `outputPersonName(..)` assim:

```js
var outputPersonName = compose( output, extractName );
```

A função `outputPersonName(..)` que acabamos de criar é o callback fornecido para `getPerson(..)`. Então podemos definir uma função chamada `processPerson(..)` que predefine o argumento de callback, usando `partialRight(..)`:

```js
var processPerson = partialRight( getPerson, outputPersonName );
```

Vamos reconstruir o exemplo de buscas aninhadas com a nossa nova função:

```js
getLastOrder( function orderFound(order){
    processPerson( { id: order.personId } );
} );
```

Ufa, estamos avançando bem!

Mas precisamos continuar e remover o "ponto" `order`. O próximo passo é observar que `personId` pode ser extraído de um objeto (como `order`) via `prop(..)`, do mesmo jeito que fizemos com `name` no objeto `person`:

```js
var extractPersonId = partial( prop, "personId" );
```

Para construir o objeto (da forma `{ id: .. }`) que precisa ser passado para `processPerson(..)`, vamos criar outra utilidade para envolver um valor num objeto, numa propriedade com nome especificado, chamada `makeObjProp(..)`:

```js
function makeObjProp(name,value) {
    return setProp( name, {}, value );
}

// or the ES6 => form
var makeObjProp =
    (name,value) =>
        setProp( name, {}, value );
```

**Dica:** Esta utilidade é conhecida como `objOf(..)` na biblioteca Ramda.

Assim como fizemos com `prop(..)` para criar `extractName(..)`, vamos aplicar parcialmente `makeObjProp(..)` para construir uma função `personData(..)` que monta o nosso objeto de dados:

```js
var personData = partial( makeObjProp, "id" );
```

Para usar `processPerson(..)` e realizar a busca de uma pessoa vinculada a um valor `order`, o fluxo conceitual de dados pelas operações de que precisamos é:

```txt
processPerson <-- personData <-- extractPersonId <-- order
```

Então vamos usar `compose(..)` de novo para definir uma utilidade `lookupPerson(..)`:

```js
var lookupPerson =
    compose( processPerson, personData, extractPersonId );
```

E... é isso! Juntando o exemplo inteiro de novo, sem nenhum "ponto":

```js
var getPerson = partial( ajax, "http://some.api/person" );
var getLastOrder =
    partial( ajax, "http://some.api/order", { id: -1 } );

var extractName = partial( prop, "name" );
var outputPersonName = compose( output, extractName );
var processPerson = partialRight( getPerson, outputPersonName );
var personData = partial( makeObjProp, "id" );
var extractPersonId = partial( prop, "personId" );
var lookupPerson =
    compose( processPerson, personData, extractPersonId );

getLastOrder( lookupPerson );
```

Uau. Point-free. E o `compose(..)` acabou sendo muito útil em dois lugares!

Acho que, neste caso, mesmo com os passos para chegar à resposta final tendo sido um pouco longos, o resultado é um código bem mais legível, porque acabamos nomeando explicitamente cada etapa.

E mesmo que você não tenha gostado de ver e nomear todas essas etapas intermediárias, dá para manter o point-free e ligar as expressões sem variáveis individuais:

```js
partial( ajax, "http://some.api/order", { id: -1 } )
(
    compose(
        partialRight(
            partial( ajax, "http://some.api/person" ),
            compose( output, partial( prop, "name" ) )
        ),
        partial( makeObjProp, "id" ),
        partial( prop, "personId" )
    )
);
```

Esse trecho é menos verboso, sem dúvida, mas acho que é menos legível que o anterior, em que cada operação tem sua própria variável. De um jeito ou de outro, a composição ajudou no nosso estilo point-free.

## Resumo

Composição de funções é um padrão para definir uma função que encaminha a saída de uma chamada de função para outra chamada, e a saída desta para outra, e assim por diante.

Como funções em JS só podem retornar um único valor, o padrão essencialmente exige que todas as funções da composição (exceto talvez a primeira chamada) sejam unárias, recebendo só uma entrada vinda da saída da função anterior.

Em vez de listar cada etapa como uma chamada discreta no código, a composição de funções com uma utilidade como `compose(..)` ou `pipe(..)` abstrai esse detalhe de implementação, para que o código fique mais legível e possamos focar no *que* a composição vai realizar, e não em *como* isso será feito.

Composição é fluxo de dados declarativo, ou seja, nosso código descreve o fluxo de dados de forma explícita, óbvia e legível.

De muitas maneiras, a composição é o padrão fundamental mais importante, em grande parte porque é o único jeito de encaminhar dados pelo programa além de usar efeitos colaterais; o próximo capítulo explora por que devemos evitá-los sempre que possível.

----

<a name="footnote-1"><sup>1</sup></a>Scott, Michael L. “Chapter 3: Names, Scopes, and Bindings.” Programming Language Pragmatics, 4th ed., Morgan Kaufmann, 2015, pp. 115.
