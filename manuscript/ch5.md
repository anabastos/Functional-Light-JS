# Functional-Light JavaScript
# Capítulo 5: Reduzindo Efeitos Colaterais

Em [Capítulo 2](ch2.md), discutimos como uma função pode ter saídas além do seu valor de `return`. A essa altura você já deve estar bem à vontade com a definição de função da FP, então a ideia de saídas paralelas assim -- efeitos colaterais! -- deveria soar suspeita.

Vamos examinar as várias formas diferentes de efeitos colaterais e ver por que elas são prejudiciais à qualidade e à legibilidade do nosso código.

Mas não vou enterrar o assunto. O desfecho deste capítulo: é impossível escrever um programa sem efeitos colaterais. Bom, não impossível; claro que dá. Mas esse programa não faria nada útil ou observável. Se você escrevesse um programa com zero efeitos colaterais, não conseguiria diferenciá-lo de um programa vazio.

O programador funcional não elimina todos os efeitos colaterais. O objetivo, na verdade, é limitá-los o máximo possível. Para isso, primeiro precisamos entendê-los por completo.

## Efeitos Colaterais, Por Favor

Causa e efeito: uma das observações mais fundamentais e intuitivas que nós humanos podemos fazer sobre o mundo à nossa volta. Empurre um livro para fora da beirada da mesa e ele cai no chão. Você não precisa de um diploma de física para saber que a causa foi você empurrar o livro e o efeito foi a gravidade puxando-o para o chão. Há uma relação clara e direta.

Em programação, também lidamos inteiramente com causa e efeito. Se você chama uma função (causa), ela mostra uma mensagem na tela (efeito).

Ao ler um programa, é de suma importância que o leitor consiga identificar claramente cada causa e cada efeito. Na medida em que uma relação direta entre causa e efeito não pode ser vista prontamente numa passada de olhos pelo programa, a legibilidade desse programa fica degradada.

Considere:

```js
function foo(x) {
    return x * 2;
}

var y = foo( 3 );
```

Nesse programa trivial, fica imediatamente claro que chamar foo (a causa) com o valor `3` terá o efeito de retornar o valor `6`, que então é atribuído a `y` (o efeito). Não há ambiguidade aqui.

Mas agora:

```js
function foo(x) {
    y = x * 2;
}

var y;

foo( 3 );
```

Este programa tem exatamente o mesmo resultado. Mas há uma diferença enorme. A causa e o efeito estão separados. O efeito é indireto. Definir `y` desse jeito é o que chamamos de efeito colateral.

**Nota:** quando uma função faz referência a uma variável fora de si mesma, isso é chamado de variável livre. Nem toda referência a variável livre será ruim, mas vamos querer tomar muito cuidado com elas.

E se eu te desse uma referência para chamar uma função `bar(..)` cujo código você não pode ver, mas eu te dissesse que ela não tem esses efeitos colaterais indiretos, apenas um efeito explícito de valor de `return`?

```js
bar( 4 );           // 42
```

Como você sabe que as entranhas de `bar(..)` não criam nenhum efeito colateral, agora você consegue raciocinar sobre qualquer chamada de `bar(..)` como essa de um jeito muito mais direto. Mas se você não soubesse que `bar(..)` não tem efeitos colaterais, para entender o resultado de chamá-la teria que ir ler e dissecar toda a lógica dela. Isso é um imposto mental extra para o leitor.

**A legibilidade de uma função que produz efeitos colaterais é pior** porque exige mais leitura para entender o programa.

Mas o problema vai mais fundo. Considere:

```js
var x = 1;

foo();

console.log( x );

bar();

console.log( x );

baz();

console.log( x );
```

Quão seguro você está sobre quais valores serão impressos em cada `console.log(x)`?

A resposta correta é: nem um pouco. Se você não tem certeza se `foo()`, `bar()` e `baz()` produzem efeitos colaterais ou não, não dá para garantir o que `x` será em cada passo, a menos que você inspecione as implementações de cada uma **e** depois rastreie o programa da linha 1 em diante, acompanhando todas as mudanças de estado pelo caminho.

Em outras palavras, o `console.log(x)` final é impossível de analisar ou prever, a menos que você tenha executado mentalmente o programa inteiro até aquele ponto.

Adivinha quem é bom em rodar o seu programa? A engine do JS. Adivinha quem não é tão bom em rodar o seu programa? O leitor do seu código. E, no entanto, a sua escolha de escrever código (potencialmente) com efeitos colaterais em uma ou mais dessas chamadas de função significa que você sobrecarregou o leitor, que precisa executar mentalmente o programa inteiro até uma certa linha para conseguir ler e entender aquela linha.

Se `foo()`, `bar()` e `baz()` fossem todas livres de efeitos colaterais, elas não poderiam afetar `x`, o que significa que não precisamos executá-las para traçar mentalmente o que acontece com `x`. Isso é menos imposto mental e deixa o código mais legível.

### Causas Ocultas

Saídas, mudanças de estado, são a manifestação mais comumente citada de efeitos colaterais. Mas outra prática que prejudica a legibilidade é o que alguns chamam de causas colaterais. Considere:

```js
function foo(x) {
    return x + y;
}

var y = 3;

foo( 1 );           // 4
```

`y` não é alterado por `foo(..)`, então não é o mesmo tipo de efeito colateral que vimos antes. Mas agora, a chamada de `foo(..)` na verdade depende da presença e do estado atual de um `y`. Se depois fizermos:

```js
y = 5;

// ..

foo( 1 );           // 6
```

Será que nos surpreenderíamos que a chamada de `foo(1)` retornasse resultados diferentes de uma vez para outra?

`foo(..)` tem uma indireção de causa que é prejudicial à legibilidade. O leitor não consegue ver, sem inspecionar com cuidado a implementação de `foo(..)`, quais causas estão contribuindo para o efeito de saída. *Parece* que o argumento `1` é a única causa, mas acontece que não é.

Para ajudar a legibilidade, todas as causas que vão contribuir para determinar a saída de efeito de `foo(..)` deveriam ser tornadas entradas diretas e óbvias de `foo(..)`. O leitor do código verá claramente a(s) causa(s) e o efeito.

#### Estado Fixo

Evitar causas colaterais significa que a função `foo(..)` não pode referenciar nenhuma variável livre?

Considere este código:

```js
function foo(x) {
    return x + bar( x );
}

function bar(x) {
    return x * 2;
}

foo( 3 );           // 9
```

Fica claro que tanto para `foo(..)` quanto para `bar(..)` a única causa direta é o parâmetro `x`. Mas e a chamada `bar(x)`? `bar` é apenas um identificador e, em JS, por padrão nem sequer é uma constante (ou seja, uma variável não reatribuível). A função `foo(..)` está contando com o valor de `bar` -- uma variável que referencia a segunda função -- como uma variável livre.

Então este programa está contando com uma causa colateral?

Eu digo que não. Ainda que seja *possível* sobrescrever o valor da variável `bar` com alguma outra função, eu não estou fazendo isso neste código, nem é uma prática comum minha ou um precedente. Para todos os efeitos práticos, minhas funções são constantes (nunca reatribuídas).

Considere:

```js
const PI = 3.141592;

function foo(x) {
    return x * PI;
}

foo( 3 );           // 9.424776000000001
```

**Nota:** o JavaScript tem `Math.PI` embutido, então estamos usando o exemplo `PI` neste texto apenas como ilustração conveniente. Na prática, use sempre `Math.PI` em vez de definir o seu próprio!

E quanto ao trecho anterior? `PI` é uma causa colateral de `foo(..)`?

Duas observações vão nos ajudar a responder essa pergunta de um jeito razoável:

1. Pense em toda chamada que você possa vir a fazer a `foo(3)`. Ela sempre vai retornar aquele valor `9.424..`? **Sim.** Todas as vezes. Se você der a mesma entrada (`x`), ela sempre vai retornar a mesma saída.

2. Você poderia substituir todo uso de `PI` pelo seu valor imediato, e o programa rodaria **exatamente** igual a antes? **Sim.** Não há nenhuma parte deste programa que dependa de poder mudar o valor de `PI` -- de fato, como é um `const`, ele não pode ser reatribuído -- então a variável `PI` aqui existe só por legibilidade/manutenção. Seu valor pode ser embutido sem nenhuma mudança no comportamento do programa.

Minha conclusão: `PI` aqui não viola o espírito de minimizar/evitar efeitos (ou causas) colaterais. Nem a chamada `bar(x)` do trecho anterior.

Nos dois casos, `PI` e `bar` não fazem parte do estado do programa. São referências fixas, não reatribuídas. Se elas não mudam ao longo do programa, não precisamos nos preocupar em rastreá-las como estado que muda. Como tal, não prejudicam nossa legibilidade. E não podem ser fonte de bugs relacionados a variáveis mudando de formas inesperadas.

**Nota:** o uso de `const` aqui não sustenta, na minha opinião, o argumento de que `PI` está absolvido como causa colateral; `var PI` levaria à mesma conclusão. O que importa é a ausência de reatribuição de `PI`, não a incapacidade de fazê-lo. Vamos discutir [`const` no Capítulo 6](ch6.md/#reatribuição).

#### Aleatoriedade

Talvez você nunca tenha pensado nisso antes, mas aleatoriedade é uma causa colateral. Uma função que usa `Math.random()` não pode ter saída previsível com base na sua entrada. Então qualquer código que gera IDs únicos aleatórios etc. será, por definição, considerado dependente das causas colaterais do programa.

Na computação, usamos o que se chama de algoritmos pseudoaleatórios para geração. Acontece que aleatoriedade de verdade é bem difícil, então a gente meio que finge com algoritmos complexos que produzem valores que parecem observavelmente aleatórios. Esses algoritmos calculam longas sequências de números, mas o segredo é que a sequência é na verdade previsível se você souber o ponto de partida. Esse ponto de partida é chamado de semente (seed).

Algumas linguagens permitem especificar o valor da semente para a geração de números aleatórios. Se você sempre especificar a mesma semente, sempre vai obter a mesma sequência de saídas das gerações de "números pseudoaleatórios" seguintes. Isso é incrivelmente útil para fins de teste, por exemplo, mas incrivelmente perigoso para uso em aplicações do mundo real.

Em JS, a aleatoriedade do cálculo de `Math.random()` é baseada numa entrada indireta, porque você não pode especificar a semente. Como tal, temos que tratar a geração de números aleatórios embutida como uma causa colateral.

### Efeitos de I/O

A forma mais comum (e essencialmente inevitável) de causa/efeito colateral é entrada/saída (I/O). Um programa sem I/O é totalmente sem propósito, porque seu trabalho não pode ser observado de nenhuma forma. Programas úteis precisam no mínimo ter saída, e muitos também precisam de entrada. Entrada é causa colateral e saída é efeito colateral.

A entrada típica para o programador de JS no navegador são eventos do usuário (mouse, teclado), e a saída é o DOM. Se você trabalha mais com Node.js, provavelmente recebe entrada e envia saída para o sistema de arquivos, conexões de rede e/ou os streams `stdin`/`stdout`.

Na verdade, essas fontes podem ser tanto entrada quanto saída, tanto causa quanto efeito. Tome o DOM, por exemplo. Nós atualizamos (efeito colateral) um elemento do DOM para mostrar texto ou uma imagem ao usuário, mas o estado atual do DOM também é uma entrada implícita (causa colateral) para essas operações.

### Bugs Colaterais

Os cenários em que causas e efeitos colaterais podem levar a bugs são tão variados quanto os programas que existem. Mas vamos examinar um cenário para ilustrar esses perigos, na esperança de que eles nos ajudem a reconhecer erros parecidos nos nossos próprios programas.

Considere:

```js
var users = {};
var userOrders = {};

function fetchUserData(userId) {
    ajax( `http://some.api/user/${userId}`, function onUserData(user){
        users[userId] = user;
    } );
}

function fetchOrders(userId) {
    ajax(
        `http://some.api/orders/${userId}`,
        function onOrders(orders){
            for (let order of orders) {
                // keep a reference to latest order for each user
                users[userId].latestOrder = order;
                userOrders[order.orderId] = order;
            }
        }
    );
}

function deleteOrder(orderId) {
    var user = users[ userOrders[orderId].userId ];
    var isLatestOrder = (userOrders[orderId] == user.latestOrder);

    // deleting the latest order for a user?
    if (isLatestOrder) {
        hideLatestOrderDisplay();
    }

    ajax(
        `http://some.api/delete/order/${orderId}`,
        function onDelete(success){
            if (success) {
                // deleted the latest order for a user?
                if (isLatestOrder) {
                    user.latestOrder = null;
                }

                userOrders[orderId] = null;
            }
            else if (isLatestOrder) {
                showLatestOrderDisplay();
            }
        }
    );
}
```

Aposto que para alguns leitores um dos bugs potenciais aqui é bem óbvio. Se o callback `onOrders(..)` rodar antes do callback `onUserData(..)`, ele vai tentar adicionar uma propriedade `latestOrder` a um valor (o objeto `user` em `users[userId]`) que ainda não foi definido.

Então uma forma de "bug" que pode ocorrer com lógica que depende de causas/efeitos colaterais é a condição de corrida entre duas operações diferentes (assíncronas ou não!) que esperamos que rodem numa certa ordem, mas que em alguns casos podem rodar em ordem diferente. Existem estratégias para garantir a ordem das operações, e é bem óbvio que a ordem é crítica nesse caso.

Outro bug mais sutil pode nos morder aqui. Você o viu?

Considere esta ordem de chamadas:

```js
fetchUserData( 123 );
onUserData(..);
fetchOrders( 123 );
onOrders(..);

// later

fetchOrders( 123 );
deleteOrder( 456 );
onOrders(..);
onDelete(..);
```

Você vê o entrelaçamento de `fetchOrders(..)` e `onOrders(..)` com o par `deleteOrder(..)` e `onDelete(..)`? Esse sequenciamento potencial expõe uma condição estranha com nossas causas/efeitos colaterais de gerenciamento de estado.

Há um atraso no tempo (por causa do callback) entre quando definimos a flag `isLatestOrder` e quando a usamos para decidir se devemos esvaziar a propriedade `latestOrder` do objeto de dados do usuário em `users`. Durante esse atraso, se o callback `onOrders(..)` disparar, ele pode potencialmente mudar qual valor de pedido o `latestOrder` daquele usuário referencia. Quando `onDelete(..)` disparar, ele vai supor que ainda precisa anular a referência `latestOrder`.

O bug: os dados (estado) *podem* agora estar fora de sincronia. `latestOrder` será anulado, quando potencialmente deveria ter continuado apontando para um pedido mais novo que chegou em `onOrders(..)`.

A pior parte desse tipo de bug é que você não recebe uma exceção que derruba o programa, como aconteceu com o outro bug. Simplesmente temos estado incorreto; o comportamento da nossa aplicação está "silenciosamente" quebrado.

A dependência de sequenciamento entre `fetchUserData(..)` e `fetchOrders(..)` é bem óbvia e tratada de forma direta. Mas a dependência potencial de sequenciamento entre `fetchOrders(..)` e `deleteOrder(..)` é bem menos óbvia. Essas duas parecem ser mais independentes. E garantir que a ordem delas seja preservada é mais complicado, porque você não sabe de antemão (antes dos resultados de `fetchOrders(..)`) se aquele sequenciamento realmente precisa ser imposto.

Sim, você pode recalcular a flag `isLatestOrder` assim que `deleteOrder(..)` disparar. Mas aí você tem outro problema: o estado da sua UI pode ficar fora de sincronia.

Se você tinha chamado `hideLatestOrderDisplay()` antes, agora vai precisar chamar a função `showLatestOrderDisplay()`, mas só se um novo `latestOrder` tiver de fato sido definido. Então você vai precisar rastrear pelo menos três estados: o pedido excluído era o "mais recente" originalmente, e o "mais recente" está definido, e esses dois pedidos são diferentes? Esses são problemas solucionáveis, claro. Mas não são nem de longe óbvios.

Todo esse transtorno existe porque decidimos estruturar nosso código com causas/efeitos colaterais sobre um conjunto compartilhado de estado.

Programadores funcionais detestam esses tipos de bug de causa/efeito colateral porque eles machucam demais nossa capacidade de ler, raciocinar sobre, validar e, em última instância, **confiar** no código. É por isso que eles levam tão a sério o princípio de evitar causas/efeitos colaterais.

Existem várias estratégias diferentes para evitar/corrigir causas/efeitos colaterais. Vamos falar de algumas mais adiante neste capítulo e de outras em capítulos posteriores. Vou dizer uma coisa com certeza: **escrever com causas/efeitos colaterais costuma ser o nosso padrão normal**, então evitá-los vai exigir um esforço cuidadoso e intencional.

## Uma Vez É Suficiente, Obrigado

Se você precisa fazer mudanças de estado por efeito colateral, uma classe de operações útil para limitar o problema potencial é a idempotência. Se a sua atualização de um valor é idempotente, os dados ficam resilientes ao caso de você ter múltiplas atualizações assim vindas de fontes diferentes de efeitos colaterais.

Se você pesquisar a respeito, a definição de idempotência pode ser um pouco confusa; matemáticos usam um sentido um pouco diferente do que programadores costumam usar. Porém, as duas perspectivas são úteis para o programador funcional.

Primeiro, vamos dar um contraexemplo que não é idempotente nem matematicamente nem programaticamente:

```js
function updateCounter(obj) {
    if (obj.count < 10) {
        obj.count++;
        return true;
    }

    return false;
}
```

Essa função muta um objeto por referência incrementando `obj.count`, então produz um efeito colateral naquele objeto. Se `updateCounter(o)` for chamado múltiplas vezes -- enquanto `o.count` for menor que `10`, no caso -- o estado do programa muda a cada vez. Além disso, a saída de `updateCounter(..)` é um booleano, o que não serve para realimentar uma chamada subsequente de `updateCounter(..)`.

### Idempotência Matemática

Do ponto de vista matemático, idempotência significa uma operação cuja saída nunca muda depois da primeira chamada, se você realimentar essa saída na operação repetidamente. Em outras palavras, `foo(x)` produziria a mesma saída que `foo(foo(x))` e `foo(foo(foo(x)))`.

Um exemplo matemático típico é `Math.abs(..)` (valor absoluto). `Math.abs(-2)` é `2`, que é o mesmo resultado que `Math.abs(Math.abs(Math.abs(Math.abs(-2))))`. Outros utilitários matemáticos idempotentes incluem:

* `Math.min(..)`
* `Math.max(..)`
* `Math.round(..)`
* `Math.floor(..)`
* `Math.ceil(..)`

Algumas operações matemáticas customizadas que poderíamos definir com essa mesma característica:

```js
function toPower0(x) {
    return Math.pow( x, 0 );
}

function snapUp3(x) {
    return x - (x % 3) + (x % 3 > 0 && 3);
}

toPower0( 3 ) == toPower0( toPower0( 3 ) );         // true

snapUp3( 3.14 ) == snapUp3( snapUp3( 3.14 ) );      // true
```

Idempotência ao estilo matemático **não** se restringe a operações matemáticas. Outro lugar onde podemos ilustrar essa forma de idempotência é com as coerções de tipos primitivos do JavaScript:

```js
var x = 42, y = "hello";

String( x ) === String( String( x ) );              // true

Boolean( y ) === Boolean( Boolean( y ) );           // true
```

Mais cedo no texto, exploramos uma ferramenta comum de FP que satisfaz essa forma de idempotência:

```js
identity( 3 ) === identity( identity( 3 ) );    // true
```

Certas operações com strings também são naturalmente idempotentes, como:

```js
function upper(x) {
    return x.toUpperCase();
}

function lower(x) {
    return x.toLowerCase();
}

var str = "Hello World";

upper( str ) == upper( upper( str ) );              // true

lower( str ) == lower( lower( str ) );              // true
```

Podemos até projetar operações de formatação de string mais sofisticadas de forma idempotente, como:

```js
function currency(val) {
    var num = parseFloat(
        String( val ).replace( /[^\d.-]+/g, "" )
    );
    var sign = (num < 0) ? "-" : "";
    return `${sign}$${Math.abs( num ).toFixed( 2 )}`;
}

currency( -3.1 );                                   // "-$3.10"

currency( -3.1 ) == currency( currency( -3.1 ) );   // true
```

`currency(..)` ilustra uma técnica importante: em alguns casos o desenvolvedor pode tomar medidas extras para normalizar uma operação de entrada/saída e garantir que ela seja idempotente onde normalmente não seria.

Sempre que possível, restringir os efeitos colaterais a operações idempotentes é muito melhor do que atualizações irrestritas.

### Idempotência de Programação

A definição orientada à programação para idempotência é parecida, mas menos formal. Em vez de exigir `f(x) === f(f(x))`, essa visão de idempotência é apenas que `f(x);` resulta no mesmo comportamento de programa que `f(x); f(x);`. Em outras palavras, o resultado de chamar `f(x)` nas vezes seguintes à primeira chamada não muda nada.

Essa perspectiva se encaixa mais com nossas observações sobre efeitos colaterais, porque é mais provável que uma operação `f(..)` assim crie um efeito colateral idempotente do que necessariamente retorne um valor de saída idempotente.

Esse estilo de idempotência é frequentemente citado para operações (verbos) HTTP como GET ou PUT. Se uma API REST HTTP segue corretamente a orientação da especificação para idempotência, PUT é definido como uma operação de atualização que substitui completamente um recurso. Como tal, um cliente poderia enviar uma requisição PUT uma vez ou várias vezes (com os mesmos dados), e o servidor teria o mesmo estado resultante de qualquer forma.

Pensando nisso em termos mais concretos com programação, vamos examinar algumas operações de efeito colateral quanto à sua idempotência (ou falta dela):

```js
// idempotent:
obj.count = 2;
a[a.length - 1] = 42;
person.name = upper( person.name );

// non-idempotent:
obj.count++;
a[a.length] = 42;
person.lastUpdated = Date.now();
```

Lembre-se: a noção de idempotência aqui é que cada operação idempotente (como `obj.count = 2`) poderia ser repetida várias vezes sem mudar o estado do programa além da primeira atualização. As operações não idempotentes mudam o estado a cada vez.

E as atualizações de DOM?

```js
var hist = document.getElementById( "orderHistory" );

// idempotent:
hist.innerHTML = order.historyText;

// non-idempotent:
var update = document.createTextNode( order.latestUpdate );
hist.appendChild( update );
```

A diferença principal ilustrada aqui é que a atualização idempotente substitui o conteúdo do elemento do DOM. O estado atual do elemento do DOM é irrelevante, porque ele é sobrescrito incondicionalmente. A operação não idempotente adiciona conteúdo ao elemento; implicitamente, o estado atual do elemento do DOM faz parte do cálculo do próximo estado.

Nem sempre será possível definir suas operações sobre dados de forma idempotente, mas se você conseguir, isso com certeza vai ajudar a reduzir as chances de os seus efeitos colaterais aparecerem para quebrar suas expectativas quando você menos esperar.

## Felicidade Pura

Uma função sem causas/efeitos colaterais é chamada de função pura. Uma função pura é idempotente no sentido de programação, porque não pode ter nenhum efeito colateral. Considere:

```js
function add(x,y) {
    return x + y;
}
```

Todas as entradas (`x` e `y`) e saídas (`return ..`) são diretas; não há referências a variáveis livres. Chamar `add(3,4)` várias vezes seria indistinguível de chamá-la apenas uma vez. `add(..)` é pura e idempotente no estilo de programação.

Porém, nem toda função pura é idempotente no sentido matemático, porque elas não precisam retornar um valor que sirva para ser realimentado como sua própria entrada. Considere:

```js
function calculateAverage(nums) {
    var sum = 0;
    for (let num of nums) {
        sum += num;
    }
    return sum / nums.length;
}

calculateAverage( [1,2,4,7,11,16,22] );         // 9
```

A saída `9` não é um array, então você não pode passá-la de volta: `calculateAverage(calculateAverage( .. ))`.

Como discutimos antes, uma função pura *pode* referenciar variáveis livres, desde que essas variáveis livres não sejam causas colaterais.

Alguns exemplos:

```js
const PI = 3.141592;

function circleArea(radius) {
    return PI * radius * radius;
}

function cylinderVolume(radius,height) {
    return height * circleArea( radius );
}
```

`circleArea(..)` referencia a variável livre `PI`, mas ela é uma constante, então não é uma causa colateral. `cylinderVolume(..)` referencia a variável livre `circleArea`, que também não é uma causa colateral porque este programa a trata, na prática, como uma referência constante ao valor da sua função. As duas funções são puras.

Outro exemplo em que uma função ainda pode ser pura mas referenciar variáveis livres é com closure:

```js
function unary(fn) {
    return function onlyOneArg(arg){
        return fn( arg );
    };
}
```

`unary(..)` em si é claramente pura -- sua única entrada é `fn` e sua única saída é a função retornada por `return` -- mas e a função interna `onlyOneArg(..)`, que fecha sobre a variável livre `fn`?

Ela ainda é pura porque `fn` nunca muda. De fato, temos plena confiança nisso porque, lexicalmente falando, aquelas poucas linhas são as únicas que poderiam reatribuir `fn`.

**Nota:** `fn` é uma referência a um objeto de função, que por padrão é um valor mutável. Em algum outro lugar do programa *poderia*, por exemplo, adicionar uma propriedade a esse objeto de função, o que tecnicamente "muda" o valor (mutação, não reatribuição). Porém, como não dependemos de nada sobre `fn` além da nossa capacidade de chamá-la, e não é possível afetar a chamabilidade de um valor de função, `fn` continua efetivamente imutável para os nossos propósitos de raciocínio; ela não pode ser uma causa colateral.

Outro jeito comum de articular a pureza de uma função é: **dadas as mesmas entradas, ela sempre produz a mesma saída.** Se você passar `3` para `circleArea(..)`, ela sempre vai produzir o mesmo resultado (`28.274328`).

Se uma função *pode* produzir uma saída diferente cada vez que recebe as mesmas entradas, ela é impura. Mesmo que essa função sempre `return` o mesmo valor, se ela produz um efeito colateral de saída indireto, o estado do programa muda a cada vez que ela é chamada; isso é impuro.

Funções impuras são indesejáveis porque tornam todas as suas chamadas mais difíceis de raciocinar. A chamada de uma função pura é perfeitamente previsível. Quando alguém lendo o código vê várias chamadas `circleArea(3)`, não precisa gastar nenhum esforço extra para descobrir qual será a saída *a cada vez*.

**Nota:** uma coisa interessante para pensar: o calor produzido pela CPU ao realizar qualquer operação é um efeito colateral inevitável até das funções/programas mais puros? E que tal só o atraso de tempo da CPU enquanto ela gasta tempo numa operação pura antes de poder fazer outra?

### Puramente Relativa

Precisamos ter muito cuidado ao falar que uma função é pura. A natureza dinâmica dos valores em JavaScript torna fácil demais ter causas/efeitos colaterais não óbvios.

Considere:

```js
function rememberNumbers(nums) {
    return function caller(fn){
        return fn( nums );
    };
}

var list = [1,2,3,4,5];

var simpleList = rememberNumbers( list );
```

`simpleList(..)` parece uma função pura, já que é uma referência à função interna `caller(..)`, que apenas fecha sobre a variável livre `nums`. Porém, existem várias formas de `simpleList(..)` na verdade se revelar impura.

Primeiro, nossa afirmação de pureza se baseia no valor do array (referenciado tanto por `list` quanto por `nums`) nunca mudar:

```js
function median(nums) {
    return (nums[0] + nums[nums.length - 1]) / 2;
}

simpleList( median );       // 3

// ..

list.push( 6 );

// ..

simpleList( median );       // 3.5
```

Quando mutamos o array, a chamada `simpleList(..)` muda sua saída. Então, `simpleList(..)` é pura ou impura? Depende da sua perspectiva. Ela é pura para um dado conjunto de suposições. Poderia ser pura em qualquer programa que não tivesse a mutação `list.push(6)`.

Poderíamos nos proteger contra esse tipo de impureza alterando a definição de `rememberNumbers(..)`. Uma abordagem é duplicar o array `nums`:

```js
function rememberNumbers(nums) {
    // make a copy of the array
    nums = [...nums];

    return function caller(fn){
        return fn( nums );
    };
}
```

Mas um efeito colateral oculto ainda mais complicado poderia estar à espreita:

```js
var list = [1,2,3,4,5];

// make `list[0]` be a getter with a side effect
Object.defineProperty(
    list,
    0,
    {
        get: function(){
            console.log( "[0] was accessed!" );
            return 1;
        }
    }
);

var simpleList = rememberNumbers( list );
// [0] was accessed!
```

Uma opção talvez mais robusta é mudar a assinatura de `rememberNumbers(..)` para não receber um array em primeiro lugar, mas sim os números como argumentos individuais:

```js
function rememberNumbers(...nums) {
    return function caller(fn){
        return fn( nums );
    };
}

var simpleList = rememberNumbers( ...list );
// [0] was accessed!
```

Os dois `...` têm o efeito de copiar `list` para `nums` em vez de passá-la por referência.

**Nota:** a mensagem no console como efeito colateral aqui não vem de `rememberNumbers(..)`, mas do espalhamento `...list`. Então, neste caso, tanto `rememberNumbers(..)` quanto `simpleList(..)` são puras.

Mas e se a mutação for ainda mais difícil de perceber? A composição de uma função pura com uma função impura **sempre** produz uma função impura. Se passarmos uma função impura para a `simpleList(..)` que de resto é pura, agora ela é impura:

```js
// yes, a silly contrived example :)
function firstValue(nums) {
    return nums[0];
}

function lastValue(nums) {
    return firstValue( nums.reverse() );
}

simpleList( lastValue );    // 5

list;                       // [1,2,3,4,5] -- OK!

simpleList( lastValue );    // 1
```

**Nota:** apesar de `reverse()` parecer seguro (como outros métodos de array em JS) no sentido de que retorna um array invertido, ele na verdade muta o array em vez de criar um novo.

Precisamos de uma definição mais robusta de `rememberNumbers(..)` para nos proteger contra `fn(..)` mutar o `nums` fechado, por referência:

```js
function rememberNumbers(...nums) {
    return function caller(fn){
        // send in a copy!
        return fn( [...nums] );
    };
}
```

Então `simpleList(..)` já é confiavelmente pura!? **Não.** :(

Estamos apenas nos protegendo contra efeitos colaterais que conseguimos controlar (mutação por referência). Qualquer função que passarmos e que tenha outros efeitos colaterais vai ter poluído a pureza de `simpleList(..)`:

```js
simpleList( function impureIO(nums){
    console.log( nums.length );
} );
```

Na verdade, não há como definir `rememberNumbers(..)` para produzir uma função `simpleList(..)` perfeitamente pura.

Pureza é uma questão de confiança. Mas temos que admitir que, em muitos casos, **qualquer confiança que sintamos é na verdade relativa ao contexto** do nosso programa e ao que sabemos sobre ele. Na prática (em JavaScript), a questão da pureza de uma função não é ser absolutamente pura ou não, mas uma faixa de confiança na sua pureza.

Quanto mais pura, melhor. Quanto mais esforço você colocar em tornar uma função pura (ou mais pura), maior será a sua confiança ao ler código que a usa, e isso tornará aquela parte do código mais legível.

## Transparência, ou Não

Até agora, definimos a pureza de uma função tanto como uma função sem causas/efeitos colaterais quanto como uma função que, dadas as mesmas entradas, sempre produz a mesma saída. São apenas duas formas diferentes de olhar para as mesmas características.

Mas uma terceira forma de olhar para a pureza de uma função, e talvez a definição mais amplamente aceita, é que uma função pura tem transparência referencial.

Transparência referencial é a afirmação de que uma chamada de função poderia ser substituída pelo seu valor de saída e o comportamento geral do programa não mudaria. Em outras palavras, seria impossível dizer, pela execução do programa, se a chamada de função foi feita ou se o valor de retorno foi embutido no lugar da chamada.

Da perspectiva da transparência referencial, esses dois programas têm comportamento idêntico, já que são construídos com funções puras:

```js
function calculateAverage(nums) {
    var sum = 0;
    for (let num of nums) {
        sum += num;
    }
    return sum / nums.length;
}

var numbers = [1,2,4,7,11,16,22];

var avg = calculateAverage( numbers );

console.log( "The average is:", avg );      // The average is: 9
```

```js
function calculateAverage(nums) {
    var sum = 0;
    for (let num of nums) {
        sum += num;
    }
    return sum / nums.length;
}

var numbers = [1,2,4,7,11,16,22];

var avg = 9;

console.log( "The average is:", avg );      // The average is: 9
```

A única diferença entre esses dois trechos é que no segundo pulamos a chamada `calculateAverage(nums)` e simplesmente embutimos sua saída (`9`). Como o resto do programa se comporta de forma idêntica, `calculateAverage(..)` tem transparência referencial e, portanto, é uma função pura.

### Mentalmente Transparente

A noção de que uma função pura referencialmente transparente *pode ser* substituída pela sua saída não significa que ela *deva literalmente ser* substituída. Muito pelo contrário.

As razões pelas quais construímos funções nos nossos programas em vez de usar constantes mágicas pré-calculadas não são só sobre responder a dados que mudam, mas também sobre legibilidade com abstrações adequadas. A chamada de função para calcular a média daquela lista de números torna aquela parte do programa mais legível do que a linha que apenas atribui o valor explicitamente. Ela conta ao leitor de onde `avg` vem, o que significa, e assim por diante.

O que estamos realmente sugerindo com transparência referencial é que, ao ler um programa, depois que você calculou mentalmente qual é a saída de uma chamada de função pura, você não precisa mais pensar no que aquela chamada exata está fazendo quando a vê no código, especialmente se ela aparece várias vezes.

Esse resultado vira meio que uma declaração `const` mental, que ao ler você pode trocar de forma transparente sem gastar mais energia mental para decifrar.

Espero que a importância dessa característica de uma função pura seja óbvia. Estamos tentando tornar nossos programas mais legíveis. Uma forma de fazer isso é dar menos trabalho ao leitor, oferecendo ajuda para pular as coisas desnecessárias e focar no que é importante.

O leitor não deveria precisar ficar recalculando um resultado que não vai mudar (e não precisa). Se você define uma função pura com transparência referencial, o leitor não vai precisar.

### Não Tão Transparente?

E uma função que tem um efeito colateral, mas cujo efeito colateral nunca é observado nem usado em nenhum outro lugar do programa? Essa função ainda tem transparência referencial?

Aqui está uma:

```js
function calculateAverage(nums) {
    sum = 0;
    for (let num of nums) {
        sum += num;
    }
    return sum / nums.length;
}

var sum;
var numbers = [1,2,4,7,11,16,22];

var avg = calculateAverage( numbers );
```

Você percebeu?

`sum` é uma variável livre externa que `calculateAverage(..)` usa para fazer seu trabalho. Mas, toda vez que chamamos `calculateAverage(..)` com a mesma lista, vamos obter `9` como saída. E este programa não poderia ser distinguido, em termos de comportamento, de um programa que substituísse a chamada `calculateAverage(nums)` pelo valor `9`. Nenhuma outra parte do programa se importa com a variável `sum`, então é um efeito colateral não observado.

Uma causa/efeito colateral que não é observado é como esta árvore:

> Se uma árvore cai na floresta, mas não há ninguém por perto para ouvir, ela ainda faz som?

Pela definição mais estreita de transparência referencial, acho que você teria que dizer que `calculateAverage(..)` ainda é uma função pura. Porém, como estamos tentando evitar uma abordagem estritamente acadêmica em favor de equilibrá-la com pragmatismo, também acho que essa conclusão precisa de mais perspectiva. Vamos explorar.

#### Efeitos de Desempenho

Você geralmente vai encontrar esse tipo de efeito colateral que passa desobservado sendo usado para otimizar o desempenho de uma operação. Por exemplo:

```js
var cache = [];

function specialNumber(n) {
    // if we've already calculated this special number,
    // skip the work and just return it from the cache
    if (cache[n] !== undefined) {
        return cache[n];
    }

    var x = 1, y = 1;

    for (let i = 1; i <= n; i++) {
        x += i % 2;
        y += i % 3;
    }

    cache[n] = (x * y) / (n + 1);

    return cache[n];
}

specialNumber( 6 );             // 4
specialNumber( 42 );            // 22
specialNumber( 1E6 );           // 500001
specialNumber( 987654321 );     // 493827162
```

Esse algoritmo bobo `specialNumber(..)` é determinístico e portanto puro pela definição de que sempre dá a mesma saída para a mesma entrada. Também é puro pela perspectiva da transparência referencial -- substitua qualquer chamada a `specialNumber(42)` por `22` e o resultado final do programa é o mesmo.

Porém, a função precisa fazer bastante trabalho para calcular alguns dos números maiores, especialmente a entrada `987654321`. Se precisássemos obter aquele número especial em particular várias vezes ao longo do programa, o `cache`amento do resultado significa que as chamadas subsequentes são bem mais eficientes.

Não seja tão rápido em supor que você poderia simplesmente rodar o cálculo `specialNumber(987654321)` uma vez e colar manualmente aquele resultado em alguma variável/constante. Programas costumam ser altamente modularizados e escopos globalmente acessíveis normalmente não são o jeito que você quer para compartilhar estado entre essas peças independentes. Ter `specialNumber(..)` fazendo seu próprio cacheamento (mesmo que ele acabe usando uma variável global para isso!) é uma abstração preferível para esse compartilhamento de estado.

O ponto é que, se `specialNumber(..)` é a única parte do programa que acessa e atualiza a causa/efeito colateral `cache`, a perspectiva da transparência referencial se sustenta de forma observável, e isso pode ser visto como uma "trapaça" pragmática aceitável do ideal de função pura.

Mas deveria?

Normalmente, esse tipo de efeito colateral de otimização de desempenho é feito escondendo o cacheamento dos resultados para que eles *não possam* ser observados por nenhuma outra parte do programa. Esse processo é chamado de memoização. Eu sempre penso nessa palavra como "memorização"; não faço ideia se é daí que ela vem, nem de longe, mas com certeza me ajuda a entender melhor o conceito.

Considere:

```js
var specialNumber = (function memoization(){
    var cache = [];

    return function specialNumber(n){
        // if we've already calculated this special number,
        // skip the work and just return it from the cache
        if (cache[n] !== undefined) {
            return cache[n];
        }

        var x = 1, y = 1;

        for (let i = 1; i <= n; i++) {
            x += i % 2;
            y += i % 3;
        }

        cache[n] = (x * y) / (n + 1);

        return cache[n];
    };
})();
```

Nós contivemos as causas/efeitos colaterais `cache` de `specialNumber(..)` dentro do escopo da IIFE `memoization()`, então agora temos certeza de que nenhuma outra parte do programa *pode* observá-los, não apenas que elas *não* os observam.

Essa última frase pode parecer um ponto sutil, mas na verdade acho que pode ser **o ponto mais importante do capítulo inteiro**. Leia de novo.

Lembre-se desta reflexão filosófica:

> Se uma árvore cai na floresta, mas não há ninguém por perto para ouvir, ela ainda faz som?

Seguindo a metáfora, o que quero dizer é: quer o som seja feito ou não, seria melhor se nunca criássemos um cenário em que a árvore possa cair sem estarmos por perto; sempre vamos ouvir o som quando uma árvore cair.

O propósito de reduzir causas/efeitos colaterais não é, por si só, ter um programa em que eles não sejam observados, mas projetar um programa em que menos deles sejam possíveis, porque isso torna o código mais fácil de raciocinar. Um programa com causas/efeitos colaterais que *por acaso* não são observados não é nem de longe tão eficaz nesse objetivo quanto um programa que *não consegue* observá-los.

Se causas/efeitos colaterais podem acontecer, quem escreve e quem lê precisa fazer malabarismo mental com eles. Faça com que não possam acontecer, e tanto quem escreve quanto quem lê vão ter mais confiança sobre o que pode e o que não pode acontecer em qualquer parte.

## Purificando

A primeira e melhor opção ao escrever funções é projetá-las puras desde o início. Mas você vai passar bastante tempo mantendo código existente, em que esse tipo de decisão já foi tomado; você vai esbarrar em muitas funções impuras.

Se possível, refatore a função impura para que ela seja pura. Às vezes você pode simplesmente deslocar os efeitos colaterais para fora da função, para a parte do programa onde a chamada daquela função acontece. O efeito colateral não foi eliminado, mas ficou mais óbvio ao aparecer no local da chamada.

Considere este exemplo trivial:

```js
function addMaxNum(arr) {
    var maxNum = Math.max( ...arr );
    arr.push( maxNum + 1 );
}

var nums = [4,2,7,3];

addMaxNum( nums );

nums;       // [4,2,7,3,8]
```

O array `nums` precisa ser modificado, mas não precisamos esconder esse efeito colateral contendo-o em `addMaxNum(..)`. Vamos mover a mutação `push(..)` para fora, para que `addMaxNum(..)` se torne uma função pura e o efeito colateral fique mais óbvio:

```js
function addMaxNum(arr) {
    var maxNum = Math.max( ...arr );
    return maxNum + 1;
}

var nums = [4,2,7,3];

nums.push(
    addMaxNum( nums )
);

nums;       // [4,2,7,3,8]
```

**Nota:** outra técnica para esse tipo de tarefa poderia ser usar uma estrutura de dados imutável, que veremos no próximo capítulo.

Mas o que você pode fazer se tiver uma função impura em que a refatoração não é tão fácil?

Você precisa descobrir que tipo de causas/efeitos colaterais a função tem. Pode ser que as causas/efeitos venham de variáveis livres lexicais, de mutações por referência ou até de vinculação de `this`. Vamos ver abordagens que tratam cada um desses cenários.

### Contendo Efeitos

Se a natureza das causas/efeitos colaterais em questão for com variáveis livres lexicais, e você tiver a opção de modificar o código ao redor, você pode encapsulá-las usando escopo.

Lembre-se:

```js
var users = {};

function fetchUserData(userId) {
    ajax( `http://some.api/user/${userId}`, function onUserData(user){
        users[userId] = user;
    } );
}
```

Uma opção para purificar este código é criar um wrapper em volta da variável e da função impura. Essencialmente, o wrapper precisa receber como entrada "o universo inteiro" de estado sobre o qual ele pode operar.

```js
function safer_fetchUserData(userId,users) {
    // simple, naive ES6+ shallow object copy, could also
    // be done w/ various libs or frameworks
    users = Object.assign( {}, users );

    fetchUserData( userId );

    // return the copied state
    return users;


    // ***********************

    // original untouched impure function:
    function fetchUserData(userId) {
        ajax(
            `http://some.api/user/${userId}`,
            function onUserData(user){
                users[userId] = user;
            }
        );
    }
}
```

**Atenção:** `safer_fetchUserData(..)` é *mais* pura, mas não é estritamente pura, no sentido de que ainda depende do I/O de fazer uma chamada Ajax. Não há como contornar o fato de que uma chamada Ajax é um efeito colateral impuro, então vamos simplesmente deixar esse detalhe sem tratar.

Tanto `userId` quanto `users` são entrada para a `fetchUserData` original, e `users` também é saída. A `safer_fetchUserData(..)` recebe essas duas entradas e retorna `users`. Para garantir que não estamos criando um efeito colateral no mundo externo quando `users` é mutado, fazemos uma cópia local de `users`.

Essa técnica tem utilidade limitada, principalmente porque, se você não consegue modificar uma função em si para torná-la pura, também não é tão provável que consiga modificar o código ao redor dela. Porém, é útil explorá-la se possível, já que é a mais simples das nossas correções.

Independentemente de essa ser ou não uma técnica prática de refatoração para funções puras, a lição mais importante é que a pureza de uma função só precisa ser superficial. Ou seja, **a pureza de uma função é julgada de fora**, independentemente do que acontece dentro. Enquanto o uso de uma função se comportar de forma pura, ela é pura. Dentro de uma função pura, técnicas impuras podem ser usadas -- com moderação! -- por vários motivos, incluindo o mais comum, desempenho. Não é necessariamente, como dizem, "tartarugas até o infinito".

Mas tome muito cuidado. Qualquer parte do programa que seja impura, mesmo que esteja embrulhada e só seja usada via uma função pura, é uma fonte potencial de bugs e confusão para quem lê o código. O objetivo geral é reduzir efeitos colaterais sempre que possível, não apenas escondê-los.

### Encobrindo Efeitos

Muitas vezes você não vai conseguir modificar o código para encapsular as variáveis livres lexicais dentro do escopo de uma função wrapper. Por exemplo, a função impura pode estar num arquivo de biblioteca de terceiros que você não controla, contendo algo como:

```js
var nums = [];
var smallCount = 0;
var largeCount = 0;

function generateMoreRandoms(count) {
    for (let i = 0; i < count; i++) {
        let num = Math.random();

        if (num >= 0.5) {
            largeCount++;
        }
        else {
            smallCount++;
        }

        nums.push( num );
    }
}
```

A estratégia de força bruta para *colocar em quarentena* as causas/efeitos colaterais ao usar esse utilitário no resto do nosso programa é criar uma função de interface que executa os seguintes passos:

1. Capturar os estados atuais que serão afetados
2. Definir os estados iniciais de entrada
3. Rodar a função impura
4. Capturar os estados de efeito colateral
5. Restaurar os estados originais
6. Retornar os estados capturados de efeito colateral

```js
function safer_generateMoreRandoms(count,initial) {
    // (1) Save original state
    var orig = {
        nums,
        smallCount,
        largeCount
    };

    // (2) Set up initial pre-side effects state
    nums = [...initial.nums];
    smallCount = initial.smallCount;
    largeCount = initial.largeCount;

    // (3) Beware impurity!
    generateMoreRandoms( count );

    // (4) Capture side effect state
    var sides = {
        nums,
        smallCount,
        largeCount
    };

    // (5) Restore original state
    nums = orig.nums;
    smallCount = orig.smallCount;
    largeCount = orig.largeCount;

    // (6) Expose side effect state directly as output
    return sides;
}
```

E para usar `safer_generateMoreRandoms(..)`:

```js
var initialStates = {
    nums: [0.3, 0.4, 0.5],
    smallCount: 2,
    largeCount: 1
};

safer_generateMoreRandoms( 5, initialStates );
// { nums: [0.3,0.4,0.5,0.8510024448959794,0.04206799238...

nums;           // []
smallCount;     // 0
largeCount;     // 0
```

É bastante trabalho manual para evitar algumas causas/efeitos colaterais; seria bem mais fácil se simplesmente não os tivéssemos em primeiro lugar. Mas se não temos escolha, esse esforço extra vale muito a pena para evitar surpresas nos nossos programas.

**Nota:** essa técnica só funciona mesmo quando você está lidando com código síncrono. Código assíncrono não pode ser gerenciado de forma confiável com essa abordagem, porque ela não consegue evitar surpresas se outras partes do programa acessarem/modificarem as variáveis de estado no meio do caminho.

### Evitando Efeitos

Quando a natureza do efeito colateral a ser tratado é uma mutação de um valor de entrada direto (objeto, array etc.) por referência, podemos de novo criar uma função de interface para interagir em vez da função impura original.

Considere:

```js
function handleInactiveUsers(userList,dateCutoff) {
    for (let i = 0; i < userList.length; i++) {
        if (userList[i].lastLogin == null) {
            // remove the user from the list
            userList.splice( i, 1 );
            i--;
        }
        else if (userList[i].lastLogin < dateCutoff) {
            userList[i].inactive = true;
        }
    }
}
```

Tanto o array `userList` em si quanto os objetos dentro dele são mutados. Uma estratégia para se proteger desses efeitos colaterais é fazer primeiro uma cópia profunda (bem, apenas não rasa):

```js
function safer_handleInactiveUsers(userList,dateCutoff) {
    // make a copy of both the list and its user objects
    let copiedUserList = userList.map( function mapper(user){
        // copy a `user` object
        return Object.assign( {}, user );
    } );

    // call the original function with the copy
    handleInactiveUsers( copiedUserList, dateCutoff );

    // expose the mutated list as a direct output
    return copiedUserList;
}
```

O sucesso dessa técnica vai depender da minúcia da *cópia* que você faz do valor. Usar `[...userList]` não funcionaria aqui, já que isso só cria uma cópia rasa do array `userList` em si. Cada elemento do array é um objeto que precisa ser copiado, então precisamos tomar cuidado extra. Claro, se esses objetos tiverem objetos dentro deles (podem ter!), a cópia precisa ser ainda mais robusta.

### `this` Revisitado

Outra variação da causa/efeito colateral por referência é com funções cientes de `this` tendo `this` como entrada implícita. Veja [Capítulo 2, "O Que É This"](ch2.md/#o-que-é-this) para mais informações sobre por que a palavra-chave `this` é problemática para programadores funcionais.

Considere:

```js
var ids = {
    prefix: "_",
    generate() {
        return this.prefix + Math.random();
    }
};
```

Nossa estratégia é parecida com a discussão da seção anterior: criar uma função de interface que force a função `generate()` a usar um contexto `this` previsível:

```js
function safer_generate(context) {
    return ids.generate.call( context );
}

// *********************

safer_generate( { prefix: "foo" } );
// "foo0.8988802158307285"
```

Essas estratégias não são à prova de falhas de jeito nenhum; a proteção mais segura contra causas/efeitos colaterais é não fazê-los. Mas se você está tentando melhorar a legibilidade e o nível de confiança do seu programa, reduzir as causas/efeitos colaterais sempre que possível é um passo enorme adiante.

Essencialmente, não estamos realmente eliminando causas/efeitos colaterais, mas sim contendo-os e limitando-os, para que mais do nosso código seja verificável e confiável. Se depois esbarrarmos em bugs no programa, sabemos que as partes do nosso código que ainda usam causas/efeitos colaterais são os suspeitos mais prováveis.

## Resumo

Efeitos colaterais são prejudiciais à legibilidade e à qualidade do código porque tornam seu código muito mais difícil de entender. Efeitos colaterais também são uma das *causas* mais comuns de bugs em programas, porque é difícil fazer malabarismo com eles. Idempotência é uma estratégia para restringir efeitos colaterais, essencialmente criando operações de uma vez só.

Funções puras são como evitamos melhor os efeitos colaterais. Uma função pura é aquela que sempre retorna a mesma saída dada a mesma entrada, e não tem causas ou efeitos colaterais. Transparência referencial acrescenta que -- mais como exercício mental do que ação literal -- a chamada de uma função pura poderia ser substituída pela sua saída e o programa não teria comportamento alterado.

Refatorar uma função impura para torná-la pura é a opção preferida. Mas se isso não for possível, tente encapsular as causas/efeitos colaterais, ou criar uma interface pura contra eles.

Nenhum programa pode ser totalmente livre de efeitos colaterais. Mas prefira funções puras em tantos lugares quanto for prático. Reúna os efeitos colaterais de funções impuras o máximo possível, para que seja mais fácil identificar e auditar esses suspeitos mais prováveis de bugs quando eles surgirem.
