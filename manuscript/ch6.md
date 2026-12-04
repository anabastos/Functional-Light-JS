# Functional-Light JavaScript
# Capítulo 6: Imutabilidade de Valores

No [Capítulo 5](ch5.md), falamos sobre a importância de reduzir causas/efeitos colaterais: as formas pelas quais o estado da sua aplicação pode mudar inesperadamente e causar surpresas (bugs). Quanto menos lugares tivermos com esse tipo de mina terrestre, mais confiança teremos no nosso código e mais legível ele será. O tema deste capítulo segue diretamente desse mesmo esforço.

Se a idempotência de estilo de programação é sobre definir uma operação de mudança de valor de modo que ela só possa afetar o estado uma vez, agora voltamos nossa atenção para o objetivo de reduzir o número de ocorrências de mudança de uma para zero.

Vamos explorar agora a imutabilidade de valores: a noção de que, nos nossos programas, usamos apenas valores que não podem ser mudados.

## Imutabilidade dos Primitivos

Valores dos tipos primitivos (`number`, `string`, `boolean`, `null` e `undefined`) já são imutáveis; não há nada que você possa fazer para mudá-los:

```js
// invalid, and also makes no sense
2 = 2.5;
```

Porém, o JS tem um comportamento peculiar que parece permitir mutar esses valores de tipo primitivo: o "boxing". Quando você acessa uma propriedade em certos valores de tipo primitivo — especificamente `number`, `string` e `boolean` —, por baixo dos panos o JS automaticamente embrulha (também conhecido como "boxeia") o valor no seu equivalente objeto (`Number`, `String` e `Boolean`, respectivamente).

Considere:

```js
var x = 2;

x.length = 4;

x;              // 2
x.length;       // undefined
```

Números normalmente não têm uma propriedade `length` disponível, então a atribuição `x.length = 4` está tentando adicionar uma nova propriedade, e isso falha silenciosamente (ou é ignorado/descartado, dependendo do seu ponto de vista); `x` continua guardando o número primitivo simples `2`.

Mas o fato de o JS permitir que a instrução `x.length = 4` sequer rode pode parecer preocupante, nem que seja pela confusão potencial para quem lê. A boa notícia é que, se você usar o modo estrito (`"use strict";`), uma instrução dessas lança um erro.

E se você tentar mutar a representação em objeto explicitamente boxeada desse valor?

```js
var x = new Number( 2 );

// works fine
x.length = 4;
```

O `x` deste trecho guarda uma referência a um objeto, então propriedades personalizadas podem ser adicionadas e alteradas sem problema.

A imutabilidade de primitivos simples como `number`s provavelmente parece bem óbvia. Mas e quanto a valores `string`? Desenvolvedores JS têm um equívoco muito comum de que strings são como arrays e portanto podem ser mudadas. A própria sintaxe do JS até sugere que elas são "parecidas com arrays", com o operador de acesso `[ ]`. No entanto, strings também são imutáveis:

```js
var s = "hello";

s[1];               // "e"

s[1] = "E";
s.length = 10;

s;                  // "hello"
```

Apesar de poder acessar `s[1]` como se fosse um array, strings em JS não são arrays de verdade. `s[1] = "E"` e `s.length = 10` falham silenciosamente, assim como `x.length = 4` falhou antes. No modo estrito, essas atribuições falham, porque tanto a propriedade `1` quanto a propriedade `length` são somente leitura nesse valor `string` primitivo.

Curiosamente, até o valor do objeto `String` boxeado vai se comportar (quase sempre) como imutável, já que lança erros no modo estrito se você alterar propriedades existentes:

```js
"use strict";

var s = new String( "hello" );

s[1] = "E";         // error
s.length = 10;      // error

s[42] = "?";        // OK

s;                  // "hello"
```

## De Valor para Valor

Vamos destrinchar essa ideia ao longo do capítulo, mas só para começar com um entendimento claro: imutabilidade de valores não significa que não podemos ter valores mudando ao longo do nosso programa. Um programa sem mudança de estado não é nada interessante! Também não significa que nossas variáveis não possam guardar valores diferentes. Esses são todos equívocos comuns sobre imutabilidade de valores.

Imutabilidade de valores significa que *quando* precisamos mudar o estado do nosso programa, temos que criar e acompanhar um novo valor em vez de mutar um valor existente.

Por exemplo:

```js
function addValue(arr) {
    var newArr = [ ...arr, 4 ];
    return newArr;
}

addValue( [1,2,3] );    // [1,2,3,4]
```

Repare que não mudamos o array que `arr` referencia, mas criamos um novo array (`newArr`) que contém os valores existentes mais o novo valor `4`.

Analise `addValue(..)` com base no que discutimos no [Capítulo 5](ch5.md) sobre causas/efeitos colaterais. Ela é pura? Tem transparência referencial? Dado o mesmo array, ela sempre produz a mesma saída? Está livre tanto de causas colaterais quanto de efeitos colaterais? **Sim.**

Imagine que o array `[1,2,3]` representa uma sequência de dados de algumas operações anteriores e que o guardamos em alguma variável. Esse é o nosso estado atual. Se quisermos calcular qual é o próximo estado da nossa aplicação, chamamos `addValue(..)`. Mas queremos que esse ato de calcular o próximo estado seja direto e explícito. Então a operação `addValue(..)` recebe uma entrada direta, retorna uma saída direta e evita o efeito colateral de mutar o array original que `arr` referencia.

Isso significa que podemos calcular o novo estado `[1,2,3,4]` e estar totalmente no controle dessa transição de estados. Nenhuma outra parte do nosso programa pode nos levar inesperadamente a esse estado antes da hora, ou a um estado totalmente diferente, como `[1,2,3,5]`. Sendo disciplinados com nossos valores e tratando-os como imutáveis, reduzimos drasticamente a superfície de surpresa, tornando nossos programas mais fáceis de ler, de raciocinar e, em última análise, de confiar.

O array que `arr` referencia é, na verdade, mutável. Nós simplesmente escolhemos não mutá-lo, então praticamos o espírito da imutabilidade de valores.

Podemos usar a estratégia de copiar em vez de mutar para objetos também. Considere:

```js
function updateLastLogin(user) {
    var newUserRecord = Object.assign( {}, user );
    newUserRecord.lastLogin = Date.now();
    return newUserRecord;
}

var user = {
    // ..
};

user = updateLastLogin( user );
```

### Não Local

Valores não primitivos são mantidos por referência e, quando passados como argumentos, o que é copiado é a referência, não o valor em si.

Se você tem um objeto ou array em uma parte do programa e o passa para uma função que está em outra parte do programa, essa função agora pode afetar o valor através dessa cópia da referência, mutando-o de maneiras possivelmente inesperadas.

Em outras palavras, se passados como argumentos, valores não primitivos se tornam não locais. Potencialmente o programa inteiro precisa ser considerado para entender se tal valor vai ser mudado ou não.

Considere:

```js
var arr = [1,2,3];

foo( arr );

console.log( arr[0] );
```

Aparentemente, você espera que `arr[0]` continue sendo o valor `1`. Mas será? Você não sabe, porque `foo(..)` *pode* mutar o array usando a cópia da referência que você passou para ela.

Já vimos um truque no capítulo anterior para evitar esse tipo de surpresa:

```js
var arr = [1,2,3];

foo( [...arr] );         // ha! a copy!

console.log( arr[0] );      // 1
```

Daqui a pouco veremos outra estratégia para nos proteger de um valor ser mutado debaixo dos nossos pés inesperadamente.

## Reatribuição

Como você descreveria o que é uma "constante"? Pense nisso por um momento antes de seguir para o próximo parágrafo.

<p align="center">
    * * * *
</p>

Alguns de vocês podem ter imaginado descrições como "um valor que não pode mudar", "uma variável que não pode ser alterada" ou algo parecido. Todas estão mais ou menos no bairro certo, mas não exatamente na casa certa. A definição precisa que devemos usar para uma constante é: uma variável que não pode ser reatribuída.

Esse preciosismo é realmente importante, porque deixa claro que uma constante não tem nada a ver com o valor, a não ser dizer que, seja qual for o valor que uma constante guarda, essa variável não pode ser reatribuída a nenhum outro valor. Mas isso não diz nada sobre a natureza do valor em si.

Considere:

```js
var x = 2;
```

Como discutimos antes, o valor `2` é um primitivo inalterável (imutável). Se eu mudar esse código para:

```js
const x = 2;
```

A presença da palavra-chave `const`, conhecida familiarmente como "declaração de constante", na verdade não faz absolutamente nada para mudar a natureza do `2`; ele já é inalterável, e sempre será.

É verdade que esta linha posterior vai falhar com um erro:

```js
// try to change `x`, fingers crossed!
x = 3;      // Error!
```

Mas, de novo, não estamos mudando nada no valor. Estamos tentando reatribuir a variável `x`. Os valores envolvidos são quase incidentais.

Para provar que `const` não tem nada a ver com a natureza do valor, considere:

```js
const x = [ 2 ];
```

O array é uma constante? **Não.** `x` é uma constante porque não pode ser reatribuída. Mas esta linha posterior é totalmente OK:

```js
x[0] = 3;
```

Por quê? Porque o array continua totalmente mutável, mesmo que `x` seja uma constante.

A confusão em torno de `const` e "constante" tratarem só de atribuições e não de semântica de valor é uma história longa e suja. Parece que um alto grau de desenvolvedores em praticamente toda linguagem que tem um `const` tropeça nos mesmos tipos de confusão. O Java, aliás, descontinuou `const` e introduziu uma nova palavra-chave, `final`, ao menos em parte para se afastar da confusão sobre a semântica de "constante".

Deixando de lado as distrações da confusão, que importância o `const` tem para o programador funcional, se não for para ter qualquer coisa a ver com a criação de um valor imutável?

### Intenção

O uso de `const` diz ao leitor do seu código que *aquela* variável não será reatribuída. Como sinal de intenção, `const` é frequentemente muito elogiado como uma adição bem-vinda ao JavaScript e uma melhoria universal na legibilidade do código.

Na minha opinião, isso é quase todo hype; não há muita substância nessas afirmações. Eu vejo só o mais fraco dos benefícios em sinalizar sua intenção dessa forma. E quando você compara isso com décadas de precedentes de confusão sobre ele implicar imutabilidade de valor, não acho que `const` chega perto de se pagar.

Para reforçar minha afirmação, vamos considerar escopo. `const` cria uma variável de escopo de bloco, o que significa que a variável só existe naquele bloco localizado:

```js
// lots of code

{
    const x = 2;

    // a few lines of code
}

// lots of code
```

Tipicamente, considera-se que blocos são mais bem projetados para ter só algumas linhas. Se você tem blocos com mais de, digamos, 10 linhas, a maioria dos desenvolvedores vai te aconselhar a refatorar. Então `const x = 2` só se aplica a essas próximas nove linhas de código, no máximo.

Nenhuma outra parte do programa pode jamais afetar a atribuição de `x`. **Ponto final.**

Minha afirmação é que o programa tem basicamente a mesma magnitude de legibilidade que este:

```js
// lots of code

{
    let x = 2;

    // a few lines of code
}

// lots of code
```

Se você olhar as próximas linhas de código depois de `let x = 2;`, vai conseguir ver facilmente que `x` de fato *não* é reatribuído. Para mim isso é um **sinal muito mais forte** — na verdade, não reatribuí-lo! — do que o uso de alguma declaração `const` confusível dizendo "não vou reatribuí-lo".

Além disso, vamos considerar o que este código provavelmente comunica ao leitor num primeiro olhar:

```js
const magicNums = [1,2,3,4];
```

Não é pelo menos possível (provável?) que quem lê seu código assuma (erradamente) que sua intenção é nunca mutar o array? Isso me parece uma inferência razoável. Imagine a confusão se depois você de fato permitir que o valor do array referenciado por `magicNums` seja mutado. Será que isso não os surpreenderia?

Pior, e se você mutar `magicNums` de propósito de alguma forma que não seja óbvia para o leitor? Mais adiante no código, ele vê um uso de `magicNums` e assume (de novo, erradamente) que ainda é `[1,2,3,4]`, porque leu sua intenção como "não vou mudar isso".

Eu acho que você deveria usar `var` ou `let` para declarar variáveis que guardam valores que você pretende mutar. Acho que isso é, na verdade, um **sinal bem mais claro** da sua intenção do que usar `const`.

Mas os problemas com `const` não param por aí. Lembra que afirmamos no início do capítulo que tratar valores como imutáveis significa que, quando nosso estado precisa mudar, temos que criar um novo valor em vez de mutá-lo? O que você vai fazer com esse novo array depois de criá-lo? Se você declarou sua referência a ele usando `const`, você não pode reatribuí-la.

```js
const magicNums = [1,2,3,4];

// later:
magicNums = magicNums.concat( 42 );  // oops, can't reassign!
```

Então... e agora?

Sob essa luz, vejo o `const` como algo que na verdade torna nosso esforço de aderir a FP mais difícil, não mais fácil. Minha conclusão: `const` não é lá tão útil. Ele cria confusão desnecessária e nos restringe de formas inconvenientes. Eu só uso `const` para constantes simples como:

```js
const PI = 3.141592;
```

O valor `3.141592` já é imutável, e eu estou sinalizando claramente: "este `PI` sempre será usado como marcador substituto para este valor literal". Para mim, é para isso que o `const` serve. E, para ser franco, eu não uso muitas dessas declarações no meu código típico.

Já escrevi e vi muito JavaScript, e simplesmente acho que é um problema imaginário achar que muitos dos nossos bugs vêm de reatribuição acidental.

Uma das razões pelas quais programadores funcionais favorecem tanto `const` e evitam reatribuição é o raciocínio equacional. Embora esse tópico esteja mais relacionado a outras linguagens que o JS e vá além do que vamos abordar aqui, é um ponto válido. Porém, prefiro a visão pragmática à mais acadêmica.

Por exemplo, descobri que o uso moderado de reatribuição de variáveis pode ser útil para simplificar a descrição de estados intermediários de computação. Quando um valor passa por múltiplas coerções de tipo ou outras transformações, em geral não quero inventar novos nomes de variável para cada representação:

```js
var a = "420";

// later

a = Number( a );

// later

a = [ a ];
```

Se, depois de mudar de `"420"` para `420`, o valor original `"420"` não é mais necessário, então acho mais legível reatribuir `a` do que inventar um novo nome de variável como `aNum`.

O que realmente deveria nos preocupar mais não é se nossas variáveis são reatribuídas, mas **se nossos valores são mutados**. Por quê? Porque valores são portáteis; atribuições lexicais não são. Você pode passar um array para uma função, e ele pode ser mudado sem você perceber. Mas uma reatribuição nunca vai ser causada inesperadamente por alguma outra parte do seu programa.

### Está Congelando Aqui

Existe uma forma barata e simples de transformar um objeto/array/função mutável em um "valor imutável" (mais ou menos):

```js
var x = Object.freeze( [2] );
```

O utilitário `Object.freeze(..)` percorre todas as propriedades/índices de um objeto/array e as marca como somente leitura, então elas não podem ser reatribuídas. É meio como declarar propriedades com um `const`, na verdade! `Object.freeze(..)` também marca as propriedades como não reconfiguráveis e marca o objeto/array em si como não extensível (nenhuma propriedade nova pode ser adicionada). Na prática, ele torna o nível superior do objeto imutável.

Só o nível superior, no entanto. Cuidado!

```js
var x = Object.freeze( [ 2, 3, [4, 5] ] );

// not allowed:
x[0] = 42;

// oops, still allowed:
x[2][0] = 42;
```

`Object.freeze(..)` oferece imutabilidade rasa e ingênua. Você vai ter que percorrer toda a estrutura de objeto/array manualmente e aplicar `Object.freeze(..)` a cada subobjeto/subarray se quiser um valor profundamente imutável.

Mas, em contraste com `const`, que pode te confundir levando você a pensar que está obtendo um valor imutável quando não está, `Object.freeze(..)` *de fato* te dá um valor imutável.

Lembra do exemplo de proteção de antes:

```js
var arr = Object.freeze( [1,2,3] );

foo( arr );

console.log( arr[0] );          // 1
```

Agora `arr[0]` é bastante confiavelmente `1`.

Isso é tão importante porque torna o raciocínio sobre nosso código muito mais fácil quando sabemos que podemos confiar que um valor não muda ao ser passado para algum lugar que não vemos nem controlamos.

## Desempenho

Sempre que começamos a criar novos valores (arrays, objetos etc.) em vez de mutar os existentes, a próxima pergunta óbvia é: o que isso significa para o desempenho?

Se temos que realocar um novo array a cada vez que precisamos adicionar algo a ele, isso não só consome tempo de CPU e memória extra; os valores antigos (se não forem mais referenciados) também estão sendo coletados pelo garbage collector. Mais queima de CPU ainda.

Esse é um trade-off aceitável? Depende. Nenhuma discussão ou otimização de desempenho de código deveria acontecer **sem contexto.**

Se você tem uma única mudança de estado que acontece uma vez (ou mesmo algumas vezes) na vida inteira do programa, jogar fora um array/objeto antigo por um novo quase certamente não é uma preocupação. A rotatividade da qual estamos falando será tão pequena — provavelmente meros microssegundos, no máximo — que não terá efeito prático no desempenho da sua aplicação. Comparado aos minutos ou horas que você economiza não tendo que rastrear e corrigir um bug relacionado a mutação inesperada de valor, nem há competição aqui.

Por outro lado, se tal operação for ocorrer com frequência, ou acontecer especificamente num *caminho crítico* da sua aplicação, então desempenho — considere tanto desempenho quanto memória! — é uma preocupação totalmente válida.

Pense numa estrutura de dados especializada que é como um array, mas na qual você quer poder fazer mudanças e ter cada mudança se comportando implicitamente como se o resultado fosse um novo array. Como você faria isso sem de fato criar um novo array a cada vez? Uma estrutura de dados de array especial assim poderia guardar o valor original e depois acompanhar cada mudança feita como um delta em relação à versão anterior.

Internamente, ela poderia ser como uma árvore de lista encadeada de referências a objetos, onde cada nó da árvore representa uma mutação do valor original. Na verdade, isso é conceitualmente parecido com o funcionamento do controle de versão **Git**.

<p align="center">
    <img src="images/fig18.png" width="33%">
</p>

Nesta ilustração conceitual, um array original `[3,6,1,0]` primeiro recebe a mutação do valor `4` atribuída à posição `0` (resultando em `[4,6,1,0]`), depois `1` é atribuído à posição `3` (agora `[4,6,1,1]`) e, por fim, `2` é atribuído à posição `4` (resultado: `[4,6,1,1,2]`). A ideia central é que, em cada mutação, só a mudança em relação à versão anterior é registrada, e não uma duplicação de toda a estrutura de dados original. Essa abordagem é bem mais eficiente em memória e em desempenho de CPU, de modo geral.

Imagine usar essa estrutura de dados especializada hipotética assim:

```js
var state = specialArray( 4, 6, 1, 1 );

var newState = state.set( 4, 2 );

state === newState;                 // false

state.get( 2 );                     // 1
state.get( 4 );                     // undefined

newState.get( 2 );                  // 1
newState.get( 4 );                  // 2

newState.slice( 2, 5 );             // [1,1,2]
```

A estrutura de dados `specialArray(..)` manteria internamente o registro de cada operação de mutação (como `set(..)`) como um *diff*, então não precisaria realocar memória para os valores originais (`4`, `6`, `1` e `1`) só para adicionar o valor `2` ao fim da lista. Mas, importantemente, `state` e `newState` apontam para versões (ou visões) diferentes do valor do array, então **a semântica de imutabilidade de valores é preservada.**

Inventar suas próprias estruturas de dados otimizadas para desempenho é um desafio interessante. Mas, pragmaticamente, você provavelmente deveria usar uma biblioteca que já faça isso bem. Uma ótima opção é [Immutable.js](http://facebook.github.io/immutable-js), que fornece uma variedade de estruturas de dados, incluindo `List` (como array) e `Map` (como objeto).

Considere o exemplo anterior de `specialArray`, mas usando `Immutable.List`:

```js
var state = Immutable.List.of( 4, 6, 1, 1 );

var newState = state.set( 4, 2 );

state === newState;                 // false

state.get( 2 );                     // 1
state.get( 4 );                     // undefined

newState.get( 2 );                  // 1
newState.get( 4 );                  // 2

newState.toArray().slice( 2, 5 );   // [1,1,2]
```

Uma biblioteca poderosa como Immutable.js emprega otimizações de desempenho sofisticadas. Lidar com todos os detalhes e casos extremos manualmente, sem uma biblioteca dessas, seria bem difícil.

Quando as mudanças num valor são poucas ou infrequentes e o desempenho é menos preocupante, eu recomendaria a solução mais leve: ficar com o `Object.freeze(..)` nativo, como discutimos antes.

## Tratamento

E se recebermos um valor na nossa função e não tivermos certeza se ele é mutável ou imutável? Alguma vez é OK simplesmente tentar mutá-lo? **Não.** Como afirmamos no início deste capítulo, devemos tratar todos os valores recebidos como imutáveis — para evitar efeitos colaterais e permanecer puros — independentemente de serem ou não.

Lembra deste exemplo de antes:

```js
function updateLastLogin(user) {
    var newUserRecord = Object.assign( {}, user );
    newUserRecord.lastLogin = Date.now();
    return newUserRecord;
}
```

Esta implementação trata `user` como um valor que não deve ser mutado; se ele *é* imutável ou não é irrelevante para a leitura desta parte do código. Compare com esta implementação:

```js
function updateLastLogin(user) {
    user.lastLogin = Date.now();
    return user;
}
```

Essa versão é muito mais fácil de escrever, e até tem melhor desempenho. Mas essa abordagem não só torna `updateLastLogin(..)` impura, como também muta um valor de um jeito que complica tanto a leitura deste código quanto os lugares onde ele é usado.

**Devemos tratar `user` como imutável**, sempre, porque neste ponto da leitura do código não sabemos de onde o valor vem, nem que problemas potenciais podemos causar se o mutarmos.

Bons exemplos dessa abordagem podem ser vistos em vários métodos nativos do array em JS, como `concat(..)` e `slice(..)`:

```js
var arr = [1,2,3,4,5];

var arr2 = arr.concat( 6 );

arr;                    // [1,2,3,4,5]
arr2;                   // [1,2,3,4,5,6]

var arr3 = arr2.slice( 1 );

arr2;                   // [1,2,3,4,5,6]
arr3;                   // [2,3,4,5,6]
```

Outros métodos do protótipo de array que tratam a instância do valor como imutável e retornam um novo array em vez de mutar: `map(..)` e `filter(..)`. Os utilitários `reduce(..)`/`reduceRight(..)` também evitam mutar a instância, embora por padrão não retornem um novo array.

Infelizmente, por razões históricas, vários outros métodos de array são mutadores impuros da sua instância: `splice(..)`, `pop(..)`, `push(..)`, `shift(..)`, `unshift(..)`, `reverse(..)`, `sort(..)` e `fill(..)`.

Não se deve ver como *proibido* usar esse tipo de utilitário, como alguns afirmam. Por razões como otimização de desempenho, às vezes você vai querer usá-los. Mas você nunca deve usar um método desses num valor de array que já não seja local para a função em que você está trabalhando, para evitar criar um efeito colateral em alguma outra parte remota do código.

<a name="hiddenmutation"></a>

Lembra de uma das implementações de [`compose(..)` do Capítulo 4](ch4.md/#user-content-generalcompose):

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
```

O parâmetro de agrupamento `...fns` cria um novo array local a partir dos argumentos passados, então não é um array sobre o qual poderíamos criar um efeito colateral externo. Seria razoável, então, assumir que é seguro mutá-lo localmente. Mas a pegadinha sutil aqui é que o `composed(..)` interno, que fecha sobre `fns`, não é "local" nesse sentido.

Considere esta versão diferente, que não faz cópia:

```js
function compose(...fns) {
    return function composed(result){
        while (fns.length > 0) {
            // take the last function off the end of the list
            // and execute it
            result = fns.pop()( result );
        }

        return result;
    };
}

var f = compose( x => x / 3, x => x + 1, x => x * 2 );

f( 4 );     // 3

f( 4 );     // 4 <-- uh oh!
```

O segundo uso de `f(..)` aqui não estava correto, já que mutamos aquele `fns` durante a primeira chamada, o que afetou quaisquer usos subsequentes. Dependendo das circunstâncias, fazer uma cópia do array como `list = [...fns]` pode ser necessário ou não. Mas acho mais seguro assumir que você precisa — mesmo que só por questões de legibilidade! — a menos que você consiga provar que não precisa, em vez do contrário.

Seja disciplinado e sempre trate *valores recebidos* como imutáveis, sejam eles ou não. Esse esforço vai melhorar a legibilidade e a confiabilidade do seu código.

## Resumo

Imutabilidade de valores não é sobre valores que não mudam. É sobre criar e acompanhar novos valores conforme o estado do programa muda, em vez de mutar valores existentes. Essa abordagem leva a mais confiança na leitura do código, porque limitamos os lugares onde nosso estado pode mudar de formas que não vemos nem esperamos prontamente.

Declarações `const` (constantes) são comumente confundidas com sua capacidade de sinalizar intenção e impor imutabilidade. Na realidade, `const` basicamente não tem nada a ver com imutabilidade de valores, e seu uso provavelmente vai criar mais confusão do que resolve. Em vez disso, `Object.freeze(..)` fornece uma boa forma nativa de definir imutabilidade rasa de valor num array ou objeto. Em muitos casos, isso será suficiente.

Para partes do programa sensíveis a desempenho, ou em casos onde as mudanças acontecem com frequência, criar um novo array ou objeto (especialmente se ele contém muitos dados) é indesejável, tanto por questões de processamento quanto de memória. Nesses casos, usar estruturas de dados imutáveis de uma biblioteca como **Immutable.js** provavelmente é a melhor ideia.

A importância da imutabilidade de valores para a legibilidade do código está menos na incapacidade de mudar um valor e mais na disciplina de tratar um valor como imutável.
