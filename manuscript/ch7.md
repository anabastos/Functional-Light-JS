# Functional-Light JavaScript
# Capítulo 7: Closure vs. Objeto

Há alguns anos, Anton van Straaten criou o que virou um [koan](https://www.merriam-webster.com/dictionary/koan) bastante famoso e muito citado, para ilustrar — e provocar — uma tensão importante entre closure e objetos:

> O venerável mestre Qc Na caminhava com seu aluno, Anton. Esperando
> puxar o mestre para uma discussão, Anton disse: "Mestre, ouvi dizer que
> objetos são uma coisa muito boa — isso é verdade?" Qc Na olhou para o
> aluno com pena e respondeu: "Aluno tolo — objetos não passam de closures
> de gente pobre."
>
> Repreendido, Anton despediu-se do mestre e voltou para sua cela,
> decidido a estudar closures. Leu com atenção toda a série de artigos
> "Lambda: The Ultimate..." e seus primos, e implementou um pequeno
> interpretador Scheme com um sistema de objetos baseado em closure.
> Aprendeu muito, e ansiava por contar ao mestre sobre seu progresso.
>
> No passeio seguinte com Qc Na, Anton tentou impressionar o mestre
> dizendo: "Mestre, estudei a questão com diligência, e agora entendo
> que objetos são de fato closures de gente pobre." Qc Na respondeu
> acertando Anton com o bastão, dizendo: "Quando você vai aprender?
> Closures são um objeto de gente pobre." Naquele momento, Anton
> alcançou a iluminação.
>
> -- Anton van Straaten 6/4/2003
>
> http://people.csail.mit.edu/gregs/ll1-discuss-archive-html/msg03277.html

A postagem original, apesar de breve, tem mais contexto sobre a origem e as motivações, e eu recomendo fortemente que você leia o post para preparar direito o seu estado de espírito antes de encarar este capítulo.

Muitas pessoas que observei lendo esse koan dão um sorrisinho pela esperteza da piada e seguem em frente sem que isso mude muito o jeito de pensar delas. Mas o propósito de um koan (na perspectiva do zen-budismo) é cutucar o leitor a lutar com as verdades contraditórias que estão ali dentro. Então, volte e leia de novo. Agora leia mais uma vez.

Então qual é? Uma closure é um objeto de gente pobre, ou um objeto é uma closure de gente pobre? Ou nenhum dos dois? Ou os dois? A conclusão é só que closures e objetos são, de alguma forma, equivalentes?

E o que isso tem a ver com programação funcional? Puxe uma cadeira e fique matutando um tempo. Este capítulo vai ser um desvio interessante — uma excursão, se preferir.

## Falando a mesma língua

Primeiro, vamos garantir que todos estejamos falando a mesma língua quando nos referimos a closures e objetos. Obviamente estamos no contexto de como o JavaScript lida com esses dois mecanismos, e falando especificamente de closure de função simples (veja [Capítulo 2, "Mantendo o escopo"](ch2.md/#mantendo-o-escopo)) e de objetos simples (coleções de pares chave-valor).

Para fins de registro, aqui vai uma ilustração de uma closure de função simples:

```js
function outer() {
    var one = 1;
    var two = 2;

    return function inner(){
        return one + two;
    };
}

var three = outer();

three();            // 3
```

E uma ilustração de um objeto simples:

```js
var obj = {
    one: 1,
    two: 2
};

function three(outer) {
    return outer.one + outer.two;
}

three( obj );       // 3
```

Muita gente evoca um monte de coisas extras quando você menciona "closure", como callbacks assíncronos ou até o padrão de módulo com encapsulamento e ocultação de informação. Da mesma forma, "objeto" traz à cabeça classes, `this`, protótipos e toda uma penca de outras utilidades e padrões.

Ao longo do caminho, vamos tratar com cuidado as partes desse contexto externo que importam, mas por ora tente se ater só às interpretações mais simples de "closure" e "objeto" como ilustradas aqui; isso vai deixar nossa exploração bem menos confusa.

## Parecidos

Pode não ser óbvio como closures e objetos se relacionam. Então vamos explorar primeiro as semelhanças entre eles.

Para enquadrar esta discussão, deixe-me afirmar rapidamente duas coisas:

1. Uma linguagem de programação sem closures pode simulá-las com objetos.
2. Uma linguagem de programação sem objetos pode simulá-los com closures.

Em outras palavras, podemos pensar em closures e objetos como duas representações diferentes de uma mesma coisa.

### Estado

Considere este código de antes:

```js
function outer() {
    var one = 1;
    var two = 2;

    return function inner(){
        return one + two;
    };
}

var obj = {
    one: 1,
    two: 2
};
```

Tanto o escopo fechado por `inner()` quanto o objeto `obj` contêm dois elementos de estado: `one` com valor `1` e `two` com valor `2`. Sintática e mecanicamente, essas representações de estado são diferentes. Mas, conceitualmente, elas são bem parecidas.

Na verdade, é bem direto representar um objeto como uma closure, ou uma closure como um objeto. Vá em frente, tente você mesmo:

```js
var point = {
    x: 10,
    y: 12,
    z: 14
};
```

Você chegou a algo assim?

```js
function outer() {
    var x = 10;
    var y = 12;
    var z = 14;

    return function inner(){
        return [x,y,z];
    }
};

var point = outer();
```

**Nota:** A função `inner()` cria e retorna um novo array (ou seja, um objeto!) a cada chamada. Isso porque o JS não nos dá nenhuma capacidade de `return` de múltiplos valores sem encapsulá-los num objeto. Tecnicamente isso não viola nossa tarefa de objeto-como-closure, porque é só um detalhe de implementação de expor/transportar valores; o rastreamento de estado em si continua sem objeto. Com desestruturação de array no ES6+, dá para ignorar declarativamente esse array intermediário temporário do outro lado: `var [x,y,z] = point()`. Da perspectiva da ergonomia para o desenvolvedor, os valores são armazenados individualmente e rastreados via closure em vez de objetos.

E se tivermos objetos aninhados?

```js
var person = {
    name: "Kyle Simpson",
    address: {
        street: "123 Easy St",
        city: "JS'ville",
        state: "ES"
    }
};
```

Poderíamos representar esse mesmo tipo de estado com closures aninhadas:

```js
function outer() {
    var name = "Kyle Simpson";
    return middle();

    // ********************

    function middle() {
        var street = "123 Easy St";
        var city = "JS'ville";
        var state = "ES";

        return function inner(){
            return [name,street,city,state];
        };
    }
}

var person = outer();
```

Vamos praticar o caminho inverso, de closure para objeto:

```js
function point(x1,y1) {
    return function distFromPoint(x2,y2){
        return Math.sqrt(
            Math.pow( x2 - x1, 2 ) +
            Math.pow( y2 - y1, 2 )
        );
    };
}

var pointDistance = point( 1, 1 );

pointDistance( 4, 5 );      // 5
```

`distFromPoint(..)` fecha sobre `x1` e `y1`, mas poderíamos em vez disso passar esses valores explicitamente como um objeto:

```js
function pointDistance(point,x2,y2) {
    return Math.sqrt(
        Math.pow( x2 - point.x1, 2 ) +
        Math.pow( y2 - point.y1, 2 )
    );
};

pointDistance(
    { x1: 1, y1: 1 },
    4,  // x2
    5   // y2
);
// 5
```

O estado do objeto `point` passado explicitamente substitui a closure que mantinha aquele estado implicitamente.

### Comportamento também!

Não é só que objetos e closures representam formas de expressar coleções de estado, mas também que podem incluir comportamento via funções/métodos. Juntar dados com seu comportamento tem um nome chique: encapsulamento.

Considere:

```js
function person(name,age) {
    return happyBirthday(){
        age++;
        console.log(
            `Happy ${age}th Birthday, ${name}!`
        );
    }
}

var birthdayBoy = person( "Kyle", 36 );

birthdayBoy();          // Happy 37th Birthday, Kyle!
```

A função interna `happyBirthday()` tem closure sobre `name` e `age`, de modo que a funcionalidade ali dentro fica junto do estado.

Podemos alcançar essa mesma capacidade com uma vinculação `this` a um objeto:

```js
var birthdayBoy = {
    name: "Kyle",
    age: 36,
    happyBirthday() {
        this.age++;
        console.log(
            `Happy ${this.age}th Birthday, ${this.name}!`
        );
    }
};

birthdayBoy.happyBirthday();
// Happy 37th Birthday, Kyle!
```

Continuamos expressando o encapsulamento dos dados de estado com a função `happyBirthday()`, só que com um objeto em vez de uma closure. E não precisamos passar explicitamente um objeto para uma função (como nos exemplos anteriores); a vinculação `this` do JavaScript cria facilmente uma vinculação implícita.

Outra forma de analisar essa relação: uma closure associa uma única função a um conjunto de estado, enquanto um objeto que guarda o mesmo estado pode ter qualquer número de funções para operar sobre ele.

Na verdade, você até poderia expor múltiplos métodos com uma única closure como interface. Considere um objeto tradicional com dois métodos:

```js
var person = {
    firstName: "Kyle",
    lastName: "Simpson",
    first() {
        return this.firstName;
    },
    last() {
        return this.lastName;
    }
}

person.first() + " " + person.last();
// Kyle Simpson
```

Usando só closure, sem objetos, poderíamos representar esse programa como:

```js
function createPerson(firstName,lastName) {
    return API;

    // ********************

    function API(methodName) {
        switch (methodName) {
            case "first":
                return first();
                break;
            case "last":
                return last();
                break;
        };
    }

    function first() {
        return firstName;
    }

    function last() {
        return lastName;
    }
}

var person = createPerson( "Kyle", "Simpson" );

person( "first" ) + " " + person( "last" );
// Kyle Simpson
```

Embora esses programas pareçam e soem um pouco diferentes em questão de ergonomia, eles são na verdade só variações de implementação do mesmo comportamento de programa.

### (Im)mutabilidade

Muita gente pensa de cara que closures e objetos se comportam de forma diferente em relação à mutabilidade; closures protegem da mutação externa, objetos não. Mas acontece que as duas formas têm comportamento de mutação idêntico.

Isso porque o que nos importa, como discutimos no [Capítulo 6](ch6.md), é a mutabilidade do **valor**, e isso é característica do próprio valor, independentemente de onde ou como ele é atribuído:

```js
function outer() {
    var x = 1;
    var y = [2,3];

    return function inner(){
        return [ x, y[0], y[1] ];
    };
}

var xyPublic = {
    x: 1,
    y: [2,3]
};
```

O valor guardado na variável lexical `x` dentro de `outer()` é imutável — lembre-se, primitivos como `2` são, por definição, imutáveis. Mas o valor referenciado por `y`, um array, é definitivamente mutável. Exatamente o mesmo vale para as propriedades `x` e `y` em `xyPublic`.

Podemos reforçar o ponto de que objetos e closures não têm relação nenhuma com a mutabilidade, observando que `y` é ele mesmo um array, e portanto precisamos quebrar este exemplo ainda mais:

```js
function outer() {
    var x = 1;
    return middle();

    // ********************

    function middle() {
        var y0 = 2;
        var y1 = 3;

        return function inner(){
            return [ x, y0, y1 ];
        };
    }
}

var xyPublic = {
    x: 1,
    y: {
        0: 2,
        1: 3
    }
};
```

Se você pensar nisso como "tartarugas (ou seja, objetos) até o fim", no nível mais baixo todos os dados de estado são primitivos, e todos os primitivos são imutáveis em valor.

Represente esse estado com objetos aninhados ou com closures aninhadas, os valores mantidos são todos imutáveis.

### Isomorfos

O termo "isomorfo" é jogado por aí o tempo todo no JavaScript hoje em dia, e normalmente é usado para se referir a código que pode ser usado/compartilhado tanto no servidor quanto no navegador. Escrevi um post de blog há um tempo atrás chamando de bobagem esse uso da palavra "isomorfo", que na verdade tem um significado explícito e importante que está sendo ofuscado.

Aqui vão algumas seleções de um trecho daquele post:

> O que significa isomorfo? Bom, poderíamos falar disso em termos matemáticos, ou sociológicos, ou biológicos. A noção geral de isomorfismo é que você tem duas coisas parecidas em estrutura, mas não iguais.
>
> Em todos esses usos, o isomorfismo se diferencia da igualdade assim: dois valores são iguais se são exatamente idênticos em todos os sentidos, mas são isomorfos se são representados de forma diferente e ainda assim têm uma relação de mapeamento um-para-um, bidirecional.
>
> Em outras palavras, duas coisas A e B seriam isomorfas se você pudesse mapear (converter) de A para B e depois voltar para A com o mapeamento inverso.

Lembre-se de que no [Capítulo 2, "Revisão rápida de matemática"](ch2.md/#uma-rápida-revisão-de-matemática), discutimos a definição matemática de função como um mapeamento entre entradas e saídas. Apontamos que isso tecnicamente se chama morfismo. Um isomorfismo é um caso especial de morfismo bijetivo (ou seja, de duas vias), que exige não só que o mapeamento possa ir em qualquer das duas direções, mas também que o comportamento seja idêntico em qualquer das formas.

Mas em vez de pensar em números, vamos relacionar isomorfismo com código. Citando de novo meu post de blog:

> [M]as o que seria JS isomorfo, se tal coisa existisse? Bem, poderia ser que você tenha um conjunto de código JS convertido em outro conjunto de código JS, e que (importante) você pudesse converter do último de volta para o primeiro, se quisesse.

Como afirmamos antes com nossos exemplos de closures-como-objetos e objetos-como-closures, essas alternâncias representativas vão para os dois lados. Nesse aspecto, eles são isomorfos uns dos outros.

Simplificando: closures e objetos são representações isomorfas de estado (e da funcionalidade associada a ele).

Da próxima vez que ouvir alguém dizer "X é isomorfo a Y", o que a pessoa quer dizer é: "X e Y podem ser convertidos de um para o outro em qualquer direção, sem perder informação."

### Por baixo do capô

Então, podemos pensar em objetos como uma representação isomorfa de closures da perspectiva do código que poderíamos escrever. Mas também podemos observar que um sistema de closures poderia de fato ser implementado — e provavelmente é — com objetos!

Pense assim: no código a seguir, como o JS está rastreando a variável `x` para que `inner()` continue a referenciá-la, muito depois de `outer()` já ter rodado?

```js
function outer() {
    var x = 1;

    return function inner(){
        return x;
    };
}
```

Poderíamos imaginar que o escopo — o conjunto de todas as variáveis definidas — de `outer()` é implementado como um objeto com propriedades. Então, conceitualmente, em algum lugar da memória, existe algo como:

```js
scopeOfOuter = {
    x: 1
};
```

E então, para a função `inner()`, quando é criada, ela recebe um objeto de escopo (vazio) chamado `scopeOfInner`, que é ligado via seu `[[Prototype]]` ao objeto `scopeOfOuter`, mais ou menos assim:

```js
scopeOfInner = {};
Object.setPrototypeOf( scopeOfInner, scopeOfOuter );
```

Depois, dentro de `inner()`, quando ela faz referência à variável lexical `x`, na verdade é mais parecido com:

```js
return scopeOfInner.x;
```

`scopeOfInner` não tem uma propriedade `x`, mas seu `[[Prototype]]` está ligado a `scopeOfOuter`, que tem uma propriedade `x`. Acessar `scopeOfOuter.x` via delegação de protótipo resulta no valor `1` sendo retornado.

Desse jeito, dá para ver mais ou menos por que o escopo de `outer()` é preservado (via closure) mesmo depois de ela terminar: porque o objeto `scopeOfInner` está ligado ao objeto `scopeOfOuter`, mantendo assim aquele objeto e suas propriedades vivos e bem.

Bom, isso é tudo conceitual. Não estou dizendo literalmente que o motor do JS usa objetos e protótipos. Mas é inteiramente plausível que ele *poderia* funcionar de forma parecida.

Muitas linguagens de fato implementam closures via objetos. E outras implementam objetos em termos de closures. Mas vamos deixar o leitor usar a imaginação sobre como isso funcionaria.

## Dois caminhos se separaram numa floresta...

Então closures e objetos são equivalentes, certo? Não exatamente. Aposto que eles são mais parecidos do que você pensava antes de começar este capítulo, mas ainda têm diferenças importantes.

Essas diferenças não devem ser vistas como fraquezas ou argumentos contra o uso; essa é a perspectiva errada. Devem ser vistas como características e vantagens que tornam um ou outro mais adequado (e legível!) para uma tarefa específica.

### Mutabilidade estrutural

Conceitualmente, a estrutura de uma closure não é mutável.

Em outras palavras, você nunca pode adicionar ou remover estado de uma closure. Closure é uma característica de onde as variáveis são declaradas (fixado em tempo de autoria/compilação), e não é sensível a nenhuma condição de execução — assumindo que você use modo estrito e/ou evite trapaças como `eval(..)`, é claro!

**Nota:** O motor do JS poderia tecnicamente podar uma closure para eliminar variáveis em seu escopo que não vão mais ser usadas, mas essa é uma otimização avançada e transparente para o desenvolvedor. Se o motor realmente faz esse tipo de otimização, acho que é mais seguro o desenvolvedor assumir que a closure é por escopo e não por variável. Se você não quer que ela continue por aí, não feche sobre ela!

Já os objetos, por padrão, são bem mutáveis. Você pode livremente adicionar ou remover (`delete`) propriedades/índices de um objeto, desde que esse objeto não tenha sido congelado (`Object.freeze(..)`).

Pode ser uma vantagem do código conseguir rastrear mais (ou menos!) estado dependendo das condições de execução do programa.

Por exemplo, vamos imaginar o rastreamento de eventos de teclado num jogo. Quase certamente você vai pensar em usar um array para isso:

```js
function trackEvent(evt,keypresses = []) {
    return [ ...keypresses, evt ];
}

var keypresses = trackEvent( newEvent1 );

keypresses = trackEvent( newEvent2, keypresses );
```

**Nota:** Você percebeu por que eu não fiz `push(..)` direto em `keypresses`? Porque em FP geralmente queremos tratar arrays como estruturas de dados imutáveis que podem ser recriadas e acrescentadas, mas não mudadas diretamente. Trocamos o mal dos efeitos colaterais por uma reatribuição explícita (mais sobre isso adiante).

Embora não estejamos mudando a estrutura do array, poderíamos, se quiséssemos. Mais sobre isso num instante.

Mas um array não é a única forma de rastrear essa "lista" crescente de objetos `evt`. Poderíamos usar closure:

```js
function trackEvent(evt,keypresses = () => []) {
    return function newKeypresses() {
        return [ ...keypresses(), evt ];
    };
}

var keypresses = trackEvent( newEvent1 );

keypresses = trackEvent( newEvent2, keypresses );
```

Você percebe o que está acontecendo aqui?

Cada vez que adicionamos um novo evento à "lista", criamos uma nova closure em volta da função `keypresses()` existente (a closure), que captura o `evt` atual. Quando chamamos a função `keypresses()`, ela vai chamar sucessivamente todas as funções aninhadas, montando um array intermediário com todos os objetos `evt` fechados individualmente. De novo, a closure é o mecanismo que rastreia todo o estado; o array que você vê é só um detalhe de implementação de precisar de um jeito de retornar múltiplos valores de uma função.

Então qual das duas é mais adequada à nossa tarefa? Sem surpresa, a abordagem com array provavelmente é bem mais apropriada. A imutabilidade estrutural da closure significa que nossa única opção é embrulhar mais closure em volta dela. Objetos são extensíveis por padrão, então podemos simplesmente crescer o array conforme a necessidade.

A propósito, mesmo eu apresentando essa (im)mutabilidade estrutural como uma diferença clara entre closure e objeto, o jeito como estamos usando o objeto como valor imutável é na verdade mais parecido do que diferente.

Criar um novo array a cada adição ao array é tratar o array como estruturalmente imutável, o que é conceitualmente simétrico à closure ser estruturalmente imutável por design.

### Privacidade

Provavelmente uma das primeiras diferenças em que você pensa ao analisar closure vs. objeto é que a closure oferece "privacidade" de estado através de escopo lexical aninhado, enquanto objetos expõem tudo como propriedades públicas. Essa privacidade tem um nome chique: ocultação de informação.

Considere a ocultação via closure lexical:

```js
function outer() {
    var x = 1;

    return function inner(){
        return x;
    };
}

var xHidden = outer();

xHidden();          // 1
```

Agora o mesmo estado em público:

```js
var xPublic = {
    x: 1
};

xPublic.x;          // 1
```

Há algumas diferenças óbvias em torno de princípios gerais de engenharia de software — pense em abstração, no padrão de módulo com APIs públicas e privadas, etc. — mas vamos tentar restringir nossa discussão à perspectiva da FP; este é, afinal, um livro sobre programação funcional!

#### Visibilidade

Pode parecer que a capacidade de ocultar informação é uma característica desejável do rastreamento de estado, mas acredito que o praticante de FP argumentaria o contrário.

Uma das vantagens de gerenciar estado como propriedades públicas num objeto é que fica mais fácil enumerar (e iterar!) todos os dados do seu estado. Imagine que você quisesse processar cada evento de teclado (do exemplo anterior) para salvá-lo num banco de dados, usando um utilitário como:

```js
function recordKeypress(keypressEvt) {
    // database utility
    DB.store( "keypress-events", keypressEvt );
}
```

Se você já tem um array — apenas um objeto com propriedades públicas nomeadas numericamente — isso é bem direto com um utilitário nativo de array do JS, `forEach(..)`:

```js
keypresses.forEach( recordKeypress );
```

Mas se a lista de eventos de teclado está escondida dentro da closure, você vai ter que expor um utilitário na API pública da closure, com acesso privilegiado aos dados ocultos.

Por exemplo, podemos dar ao nosso exemplo de `keypresses` com closure o seu próprio `forEach`, como os arrays nativos têm:

```js
function trackEvent(
    evt,
    keypresses = {
        list() { return []; },
        forEach() {}
    }
) {
    return {
        list() {
            return [ ...keypresses.list(), evt ];
        },
        forEach(fn) {
            keypresses.forEach( fn );
            fn( evt );
        }
    };
}

// ..

keypresses.list();      // [ evt, evt, .. ]

keypresses.forEach( recordKeypress );
```

A visibilidade dos dados de estado de um objeto torna o uso mais direto, enquanto a closure esconde o estado e nos faz trabalhar mais para processá-lo.

#### Controle de mudança

Se a variável lexical `x` está escondida dentro de uma closure, o único código com liberdade para reatribuí-la também está dentro dessa closure; é impossível modificar `x` de fora.

Como vimos no [Capítulo 6](ch6.md), esse fato por si só melhora a legibilidade do código, reduzindo a superfície que o leitor precisa considerar para prever o comportamento de qualquer variável.

A proximidade local da reatribuição lexical é um grande motivo pelo qual não acho `const` uma feature tão útil. Escopos (e portanto closures) devem em geral ser bem pequenos, e isso significa que haverá só algumas linhas de código capazes de afetar a reatribuição. No `outer()` acima, podemos inspecionar rapidamente e ver que nenhuma linha reatribui `x`, então para todos os efeitos ela está agindo como uma constante.

Esse tipo de garantia contribui fortemente para nossa confiança na pureza de uma função, por exemplo.

Por outro lado, `xPublic.x` é uma propriedade pública, e qualquer parte do programa que obtenha uma referência a `xPublic` tem a capacidade, por padrão, de reatribuir `xPublic.x` para algum outro valor. São muitas linhas de código a considerar!

É por isso que no [Capítulo 6, olhamos `Object.freeze(..)`](ch6.md/#está-congelando-aqui) como um meio rápido e sujo de tornar todas as propriedades de um objeto somente leitura (`writable: false`), para que não possam ser reatribuídas de forma imprevisível.

Infelizmente, `Object.freeze(..)` é tanto tudo-ou-nada quanto irreversível.

Com closure, você tem algum código com o privilégio de mudar, e o resto do programa fica restrito. Quando você congela um objeto, nenhuma parte do código vai conseguir reatribuir. Além disso, uma vez que um objeto está congelado, ele não pode ser descongelado, então as propriedades continuam somente leitura pela duração do programa.

Em lugares onde quero permitir reatribuição mas restringir sua superfície, closures são uma forma mais conveniente e flexível que objetos. Em lugares onde não quero reatribuição nenhuma, um objeto congelado é bem mais conveniente do que repetir declarações `const` por toda a função.

Muitos praticantes de FP adotam uma posição linha-dura sobre reatribuição: não deve ser usada. Eles tendem a usar `const` para tornar todas as variáveis de closure somente leitura, e usam `Object.freeze(..)` ou estruturas de dados totalmente imutáveis para impedir reatribuição de propriedades. Além disso, tentam reduzir a quantidade de variáveis e propriedades declaradas/rastreadas explicitamente sempre que possível, preferindo transferência de valor — cadeias de funções, valor de `return` passado como argumento, etc. — em vez de armazenamento intermediário de valores.

Este livro é sobre programação "Functional-Light" em JavaScript, e este é um daqueles casos em que eu divirjo da turma mais ortodoxa da FP.

Acho que reatribuição de variável pode ser bastante útil, e, quando usada apropriadamente, bastante legível na sua explicitude. Com certeza tem sido minha experiência que depurar é bem mais fácil quando você pode inserir um `debugger` ou um breakpoint, ou acompanhar uma watch expression.

### Clonando estado

Como aprendemos no [Capítulo 6](ch6.md), uma das melhores formas de impedir que efeitos colaterais corroam a previsibilidade do nosso código é garantir que tratemos todos os valores de estado como imutáveis, independentemente de eles serem de fato imutáveis (congelados) ou não.

Se você não estiver usando uma biblioteca feita para fornecer estruturas de dados imutáveis sofisticadas, a abordagem mais simples resolve: duplique seus objetos/arrays a cada vez antes de fazer uma mudança.

Arrays são fáceis de clonar superficialmente — é só usar o espalhamento `...` de array:

```js
var a = [ 1, 2, 3 ];

var b = [...a];
b.push( 4 );

a;          // [1,2,3]
b;          // [1,2,3,4]
```

Objetos também podem ser clonados superficialmente com relativa facilidade:

```js
var o = {
    x: 1,
    y: 2
};

// in ES2018+, using object spread:
var p = { ...o };
p.y = 3;

// in ES6/ES2015+:
var p = Object.assign( {}, o );
p.y = 3;
```

Se os valores num objeto/array forem eles mesmos não primitivos (objetos/arrays), para conseguir clonagem profunda você vai ter que percorrer cada camada manualmente para clonar cada objeto aninhado. Caso contrário, você terá cópias de referências compartilhadas para esses sub-objetos, e isso provavelmente vai causar estrago na lógica do seu programa.

Você percebeu que essa clonagem só é possível porque todos esses valores de estado são visíveis e portanto podem ser facilmente copiados? E um conjunto de estado embrulhado numa closure; como você clonaria esse estado?

Isso é bem mais tedioso. Essencialmente, você teria que fazer algo parecido com nosso método `forEach` personalizado de antes: fornecer, dentro de cada camada da closure, uma função com o privilégio de extrair/copiar os valores ocultos, criando novas closures equivalentes pelo caminho.

Embora isso seja teoricamente possível — outro exercício para o leitor! — é bem menos prático de implementar do que você provavelmente vai conseguir justificar em qualquer programa real.

Objetos têm uma vantagem clara quando se trata de representar estado que precisamos conseguir clonar.

### Desempenho

Um motivo pelo qual objetos podem ser preferidos a closures, de uma perspectiva de implementação, é que em JavaScript objetos costumam ser mais leves em termos de memória e até de computação.

Mas cuidado com isso como afirmação geral: há um monte de coisas que você pode fazer com objetos que vão apagar qualquer ganho de desempenho que você talvez consiga ao ignorar closure e migrar para rastreamento de estado baseado em objeto.

Vamos considerar um cenário com as duas implementações. Primeiro, a implementação em estilo closure:

```js
function StudentRecord(name,major,gpa) {
    return function printStudent(){
        return `${name}, Major: ${major}, GPA: ${gpa.toFixed(1)}`;
    };
}

var student = StudentRecord( "Kyle Simpson", "CS", 4 );

// later

student();
// Kyle Simpson, Major: CS, GPA: 4.0
```

A função interna `printStudent()` fecha sobre três variáveis: `name`, `major` e `gpa`. Ela mantém esse estado onde quer que a gente transfira uma referência para essa função — que chamamos de `student()` neste exemplo.

Agora a abordagem com objeto (e `this`):

```js
function StudentRecord(){
    return `${this.name}, Major: ${this.major}, \
GPA: ${this.gpa.toFixed(1)}`;
}

var student = StudentRecord.bind( {
    name: "Kyle Simpson",
    major: "CS",
    gpa: 4
} );

// later

student();
// Kyle Simpson, Major: CS, GPA: 4.0
```

A função `student()` — tecnicamente chamada de "bound function" (função vinculada) — tem uma referência `this` firmemente ligada ao objeto literal que passamos, de modo que qualquer chamada posterior a `student()` usa aquele objeto como seu `this`, e assim consegue acessar seu estado encapsulado.

As duas implementações têm o mesmo resultado: uma função com estado preservado. Mas e o desempenho? Que diferenças haverá?

**Nota:** Julgar desempenho de um trecho de código JS com precisão e de forma acionável é uma empreitada bem complicada. Não vamos entrar em todos os detalhes aqui, mas recomendo ler *You Don't Know JS: Async & Performance*, especificamente o Capítulo 6, "Benchmarking & Tuning", para mais detalhes.

Se você estivesse escrevendo uma biblioteca que cria um pareamento de estado com sua função — seja a chamada a `StudentRecord(..)` no primeiro trecho ou a chamada a `StudentRecord.bind(..)` no segundo —, provavelmente se importaria mais com o desempenho dessas duas. Inspecionando o código, vemos que a primeira precisa criar uma nova expressão de função a cada vez. A segunda usa `bind(..)`, cujas implicações não são tão óbvias.

Um jeito de pensar no que `bind(..)` faz por baixo dos panos é que ele cria uma closure sobre uma função, assim:

```js
function bind(orinFn,thisObj) {
    return function boundFn(...args) {
        return origFn.apply( thisObj, args );
    };
}

var student = bind( StudentRecord, { name: "Kyle.." } );
```

Desse modo, parece que as duas implementações do nosso cenário criam uma closure, então o desempenho provavelmente é mais ou menos o mesmo.

No entanto, o utilitário nativo `bind(..)` não precisa de fato criar uma closure para realizar a tarefa. Ele simplesmente cria uma função e define manualmente seu `this` interno para o objeto especificado. Essa é potencialmente uma operação mais eficiente do que se fôssemos fazer a closure por conta própria.

O tipo de economia de desempenho de que estamos falando aqui é minúsculo em uma operação individual. Mas se o caminho crítico da sua biblioteca faz isso centenas ou milhares de vezes ou mais, essa economia pode se acumular rápido. Muitas bibliotecas — Bluebird é um exemplo — acabaram otimizando ao remover closures e adotar objetos, exatamente por esse meio.

Fora o caso de uso de biblioteca, o pareamento do estado com sua função costuma acontecer relativamente poucas vezes no caminho crítico de uma aplicação. Em contraste, tipicamente o uso da função+estado — chamar `student()` em qualquer dos trechos — é mais comum.

Se esse for o caso em alguma situação do seu código, você provavelmente deveria se importar mais com o desempenho da última do que da primeira.

Funções vinculadas tiveram historicamente um desempenho bem ruim em geral, mas ultimamente têm sido bem mais otimizadas pelos motores de JS. Se você fez benchmark dessas variações uns dois anos atrás, é inteiramente possível que obtivesse resultados diferentes repetindo o mesmo teste com os motores mais recentes.

Hoje é provável que uma função vinculada tenha desempenho no mínimo tão bom, se não melhor, quanto a função equivalente com closure. Então esse é mais um ponto a favor de objetos em relação a closures.

Só quero reiterar: essas observações de desempenho não são absolutas, e determinar o que é melhor para um dado cenário é bem complexo. Não saia aplicando por aí o que você ouviu de outros ou até o que viu em algum projeto anterior. Examine com cuidado se objetos ou closures são apropriadamente eficientes para a tarefa.

## Resumo

A verdade deste capítulo não pode ser escrita. É preciso ler este capítulo para encontrar a sua verdade.

----

Inventar alguma sabedoria zen aqui foi minha tentativa de ser engraçadinho. Mas você merece um resumo decente da mensagem deste capítulo.

Objetos e closures são isomorfos entre si, o que significa que podem ser usados de forma mais ou menos intercambiável para representar estado e comportamento no seu programa.

A representação como closure tem certos benefícios, como controle de mudança granular e privacidade automática. A representação como objeto tem outros benefícios, como clonagem de estado mais fácil.

O praticante de FP que pensa criticamente deve ser capaz de conceber qualquer segmento de estado e comportamento do programa com qualquer das duas representações, e escolher a representação mais apropriada para a tarefa em questão.
