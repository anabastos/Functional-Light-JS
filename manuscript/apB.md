# Functional-Light JavaScript
# Apêndice B: A humilde mônada

Vou começar este apêndice admitindo logo de cara: eu não sabia quase nada sobre o que era uma mônada antes de começar a escrever este apêndice. E foram muitos erros até chegar em algo que fizesse sentido. Se você não acredita em mim, dá uma olhada no histórico de commits deste apêndice no [repositório do livro no Github](https://github.com/getify/Functional-Light-JS)!

Incluí o tema das mônadas neste livro porque ele faz parte da jornada que todo desenvolvedor vai encontrar ao aprender FP — assim como eu encontrei escrevendo este livro.

Estamos basicamente terminando o livro com um vislumbre rápido de mônadas, enquanto quase toda a literatura de FP praticamente começa com elas! Na minha programação "Functional-Light", eu quase nunca sinto necessidade de pensar explicitamente em termos de mônadas, e é por isso que este material é mais um bônus do que parte do núcleo. Mas isso não quer dizer que mônadas não sejam úteis ou pouco comuns — são muito.

Rola por aí uma piadinha no mundo do FP em JavaScript de que praticamente todo mundo tem que escrever seu próprio tutorial ou post de blog sobre o que é uma mônada, como se só escrever sobre isso já fosse um rito de passagem. Ao longo dos anos, mônadas já foram retratadas como burritos, cebolas e todo tipo de abstração conceitual maluca. Espero que não tenha nada dessa besteira aqui!

> Uma mônada é só um monoide na categoria dos endofuntores.

Começamos o prefácio com esta citação, então parece apropriado voltarmos a ela aqui. Mas não, não vamos falar de monoides, endofuntores ou teoria das categorias. Essa citação não é só condescendente, é totalmente inútil.

Minha única esperança sobre o que você vai tirar desta discussão é que você deixe de ter medo do termo mônada e do conceito — eu tive por anos! — e que consiga reconhecê-las quando as vir. Talvez, só talvez, você até use uma de vez em quando.

## Tipo

Existe uma área gigantesca de interesse em FP da qual basicamente passamos longe o livro inteiro: a teoria dos tipos. Não vou entrar muito fundo em teoria dos tipos, porque, sendo bem sincero, não tenho qualificação para isso. E você não ia aproveitar nem se eu tivesse.

Mas o que eu vou dizer é que uma mônada é, basicamente, um tipo de valor.

O número `42` tem um tipo de valor (number!) que traz consigo certas características e capacidades nas quais confiamos. A string `"42"` pode parecer muito parecida, mas tem um propósito diferente no nosso programa.

Na programação orientada a objetos, quando você tem um conjunto de dados (até um único valor discreto) e tem algum comportamento que quer empacotar junto com ele, você cria um objeto/classe para representar esse "tipo". As instâncias passam a ser membros desse tipo. Essa prática costuma atender pelo nome de "estruturas de dados".

Vou usar a noção de estrutura de dados de forma bem solta aqui, e afirmar que pode ser útil num programa definir um conjunto de comportamentos e restrições para um certo valor, e empacotar tudo isso junto com o valor numa única abstração. Assim, conforme trabalhamos com um ou mais desses tipos de valor no programa, os comportamentos vêm de graça junto e tornam o trabalho mais conveniente. E por conveniente eu quero dizer mais declarativo e mais acessível para quem lê o seu código!

Uma mônada é uma estrutura de dados. É um tipo. É um conjunto de comportamentos projetados especificamente para tornar previsível o trabalho com um valor.

Lembra que no [Capítulo 9 falamos sobre functors](ch9.md/#uma-palavra-functors): um valor junto com um utilitário parecido com `map` para realizar uma operação em todos os seus membros de dados constituintes. Uma mônada é um functor que inclui um comportamento adicional.

## Interface frouxa

Na verdade, uma mônada não é um único tipo de dado; é mais como uma coleção relacionada de tipos de dados. É meio que uma interface implementada de formas diferentes conforme as necessidades de valores diferentes. Cada implementação é um tipo diferente de mônada.

Por exemplo, você pode ler sobre a "Identity Monad", a "IO Monad", a "Maybe Monad", a "Either Monad" ou uma porção de outras. Cada uma delas tem o comportamento básico de mônada definido, mas estende ou sobrescreve as interações de acordo com os casos de uso de cada tipo diferente de mônada.

Mas é um pouco mais que uma interface, porque não é só a presença de certos métodos de API que faz um objeto ser uma mônada. Existe um certo conjunto de garantias sobre a interação desses métodos que é necessário para ser monádico. Essas invariantes bem conhecidas são essenciais para que o uso de mônadas melhore a legibilidade por familiaridade; sem elas, é só uma estrutura de dados ad hoc que precisa ser lida por inteiro para que o leitor a entenda.

Aliás, nem sequer existe um único acordo unificado sobre os nomes desses métodos monádicos, do jeito que uma interface de verdade exigiria; uma mônada é mais como uma interface frouxa. Tem gente que chama um certo método de `bind(..)`, tem gente que chama de `chain(..)`, tem gente que chama de `flatMap(..)`, e por aí vai.

Então uma mônada é uma estrutura de dados do tipo objeto, com métodos suficientes (de praticamente qualquer nome ou tipo) que satisfaçam no mínimo os requisitos comportamentais centrais da definição de mônada. Cada tipo de mônada tem um tipo diferente de extensão acima do mínimo. Mas, como todas têm uma sobreposição de comportamento, usar dois tipos diferentes de mônada juntos continua sendo direto e previsível.

É nesse sentido que mônadas são meio que uma interface.

## Apenas uma mônada

Uma mônada primitiva básica que está por baixo de muitas outras mônadas que você vai encontrar se chama Just. É *só* um embrulho monádico simples para qualquer valor comum (ou seja, não vazio).

Como uma mônada é um tipo, você talvez pense que a gente fosse definir `Just` como uma classe a ser instanciada. É uma forma válida de fazer, mas ela introduz problemas de vinculação de `this` nos métodos com os quais eu não quero me preocupar; então vou ficar com uma abordagem de função simples.

Eis uma implementação básica:

```js
function Just(val) {
    return { map, chain, ap, inspect };

    // *********************

    function map(fn) { return Just( fn( val ) ); }

    // aka: bind, flatMap
    function chain(fn) { return fn( val ); }

    function ap(anotherMonad) { return anotherMonad.map( val ); }

    function inspect() {
        return `Just(${ val })`;
    }
}
```

**Nota:** O método `inspect(..)` está incluído aqui só para fins de demonstração. Ele não tem papel direto no sentido monádico.

Você vai notar que, seja qual for o valor de `val` que uma instância de `Just(..)` carregue, ele nunca muda. Todos os métodos da mônada criam novas instâncias de mônada em vez de mutar o valor da mônada em si.

Não se preocupe se a maior parte disso não fizer sentido agora. Não vamos nos obcecar demais com os detalhes nem com a matemática/teoria por trás do design da mônada. Em vez disso, vamos focar mais em ilustrar o que dá para fazer com elas.

### Trabalhando com métodos de mônada

Todas as instâncias de mônada terão os métodos `map(..)`, `chain(..)` (também chamado de `bind(..)` ou `flatMap(..)`) e `ap(..)`. O propósito desses métodos e do comportamento deles é fornecer uma forma padronizada de múltiplas instâncias de mônada interagirem entre si.

Vamos ver primeiro a função monádica `map(..)`. Assim como `map(..)` num array (veja o [Capítulo 9](ch9.md/#mapeamento)), que chama uma função de mapeamento com o(s) seu(s) valor(es) e produz um novo array, o `map(..)` de uma mônada chama uma função de mapeamento com o valor da mônada, e o que quer que seja retornado é embrulhado numa nova instância da mônada Just:

```js
var A = Just( 10 );
var B = A.map( v => v * 2 );

B.inspect();                // Just(20)
```

O `chain(..)` monádico faz mais ou menos a mesma coisa que `map(..)`, mas aí ele meio que desembrulha o valor resultante da nova mônada. Só que, em vez de pensar informalmente em "desembrulhar" uma mônada, a explicação mais formal seria que `chain(..)` achata a mônada. Considere:

```js
var A = Just( 10 );
var eleven = A.chain( v => v + 1 );

eleven;                     // 11
typeof eleven;              // "number"
```

`eleven` é o número primitivo `11` de verdade, não uma mônada carregando esse valor.

Para ligar esse método `chain(..)` conceitualmente ao que já aprendemos, vamos apontar que muitas implementações de mônada dão a esse método o nome de `flatMap(..)`. Agora, lembre do que o [`flatMap(..)` do Capítulo 9](ch9.md/#user-content-flatmap) faz (em comparação com `map(..)`) com um array:

```js
var x = [3];

map( v => [v,v+1], x );         // [[3,4]]
flatMap( v => [v,v+1], x );     // [3,4]
```

Viu a diferença? A função de mapeamento `v => [v,v+1]` resulta num array `[3,4]`, que acaba na primeira posição única do array externo, então obtemos `[[3,4]]`. Já `flatMap(..)` achata o array interno para dentro do array externo, então obtemos apenas `[3,4]`.

É o mesmo tipo de coisa que acontece com o `chain(..)` de uma mônada (frequentemente chamado de `flatMap(..)`). Em vez de obter uma mônada carregando o valor, como `map(..)` faz, `chain(..)` achata adicionalmente a mônada no valor subjacente. Na verdade, em vez de criar essa mônada intermediária só para achatá-la imediatamente, `chain(..)` costuma ser implementado de forma mais performática, pegando um atalho e nem criando a mônada. De um jeito ou de outro, o resultado final é o mesmo.

Uma forma de ilustrar `chain(..)` desse modo é em combinação com o utilitário `identity(..)` (veja o [Capítulo 3](ch3.md/#um-a-um)), para efetivamente extrair um valor de uma mônada:

```js
var identity = v => v;

A.chain( identity );        // 10
```

`A.chain(..)` chama `identity(..)` com o valor em `A`, e o que quer que `identity(..)` retorne (`10` neste caso) simplesmente sai direto, sem nenhuma mônada no meio. Em outras palavras, daquele trecho anterior de `Just(..)`, a gente nem precisaria incluir o auxiliar opcional `inspect(..)`, já que `chain(identity)` cumpre o mesmo objetivo; ele existe puramente para facilitar a depuração enquanto aprendemos mônadas.

Neste ponto, espero que tanto `map(..)` quanto `chain(..)` pareçam razoavelmente sensatos para você.

Em contrapartida, o método `ap(..)` de uma mônada provavelmente vai ser bem menos intuitivo à primeira vista. Vai parecer uma contorção estranha de interação, mas há um raciocínio profundo e importante por trás do design. Vamos gastar um tempinho destrinchando.

`ap(..)` pega o valor embrulhado numa mônada e o "aplica" a outra mônada usando o `map(..)` dessa outra mônada. Beleza, até aqui tudo bem.

Só que `map(..)` sempre espera uma função. Isso significa que a mônada sobre a qual você chama `ap(..)` precisa de fato conter uma função como seu valor, para passar ao `map(..)` da outra mônada.

Confuso? Pois é, não é bem o que você talvez esperasse. Vamos tentar esclarecer rapidamente, mas já espere que essas coisas fiquem meio nebulosas por um tempo, até você ter muito mais contato e prática com mônadas.

Vamos definir `A` como uma mônada que contém um valor `10`, e `B` como uma mônada que contém o valor `3`:

```js
var A = Just( 10 );
var B = Just( 3 );

A.inspect();                // Just(10)
B.inspect();                // Just(3)
```

Agora, como poderíamos criar uma nova mônada em que os valores `10` e `3` tivessem sido somados, digamos via uma função `sum(..)`? Acontece que `ap(..)` pode ajudar.

Para usar `ap(..)`, dissemos que primeiro precisamos construir uma mônada que carregue uma função. Mais especificamente, precisamos de uma que carregue uma função que ela mesma carregue (lembre via closure) o valor em `A`. Deixe isso assentar por um instante.

Para fazer uma mônada a partir de `A` que carregue uma função contendo um valor, chamamos `A.map(..)`, passando a ela uma função currificada que "lembra" o valor extraído (veja o [Capítulo 3](ch3.md/#um-de-cada-vez)) como seu primeiro argumento. Vamos chamar essa nova mônada contendo função de `C`:

```js
function sum(x,y) { return x + y; }

var C = A.map( curry( sum ) );

C.inspect();
// Just(function curried...)
```

Pense em como isso funciona. A função currificada `sum(..)` espera dois valores para fazer seu trabalho, e damos a ela o primeiro desses valores fazendo `A.map(..)` extrair `10` e passá-lo adiante. `C` agora carrega a função que lembra `10` via closure.

Agora, para fazer o segundo valor (`3` dentro de `B`) chegar até a função currificada que espera em `C`:

```js
var D = C.ap( B );

D.inspect();                // Just(13)
```

O valor `10` saiu de `C`, e `3` saiu de `B`, e `sum(..)` somou os dois em `13` e embrulhou isso na mônada `D`. Vamos juntar os dois passos para você ver a conexão entre eles com mais clareza:

```js
var D = A.map( curry( sum ) ).ap( B );

D.inspect();                // Just(13)
```

Para ilustrar com o que `ap(..)` está nos ajudando, poderíamos ter alcançado o mesmo resultado assim:

```js
var D = B.map( A.chain( curry( sum ) ) );

D.inspect();                // Just(13);
```

E isso, claro, é só uma composição (veja o [Capítulo 4](ch4.md)):

```js
var D = compose( B.map, A.chain, curry )( sum );

D.inspect();                // Just(13)
```

Legal, né!?

Se o *como* desta discussão sobre métodos de mônada ainda estiver obscuro, volte e releia. Se o *porquê* estiver fugidio, só vá levando. Mônadas confundem os desenvolvedores com tanta facilidade que é *simplesmente* assim!

## Maybe

É muito comum em material de FP cobrir mônadas bem conhecidas como Maybe. Na verdade, a mônada Maybe é um pareamento específico de duas outras mônadas mais simples: Just e Nothing.

Já vimos Just; Nothing é uma mônada que carrega um valor vazio. Maybe é uma mônada que carrega ou um Just ou um Nothing.

Eis uma implementação mínima de Maybe:

```js
var Maybe = { Just, Nothing, of/* aka: unit, pure */: Just };

function Just(val) { /* .. */ }

function Nothing() {
    return { map: Nothing, chain: Nothing, ap: Nothing, inspect };

    // *********************

    function inspect() {
        return "Nothing";
    }
}
```

**Nota:** `Maybe.of(..)` (às vezes chamado de `unit(..)` ou `pure(..)`) é um apelido de conveniência para `Just(..)`.

Ao contrário das instâncias de `Just()`, as instâncias de `Nothing()` têm definições no-op para todos os métodos monádicos. Então, se uma instância de mônada dessas aparecer em qualquer operação monádica, o efeito é basicamente um curto-circuito em que nada acontece. Repare que aqui não há imposição nenhuma do que "vazio" significa — o seu código decide isso. Mais sobre isso depois.

Em Maybe, se um valor não é vazio, ele é representado por uma instância de `Just(..)`; se é vazio, é representado por uma instância de `Nothing()`.

Mas a importância desse tipo de representação de mônada é que, tendo uma instância de `Just(..)` ou uma instância de `Nothing()`, usamos os métodos da API do mesmo jeito.

O poder da abstração Maybe é encapsular essa dualidade comportamento/no-op implicitamente.

### Maybes diferentes

Muitas implementações de uma mônada Maybe em JavaScript incluem uma checagem (geralmente no `map(..)`) para ver se o valor é `null`/`undefined`, e pulam o comportamento se for. De fato, Maybe é propagandeada como valiosa justamente porque meio que dá curto-circuito automaticamente no comportamento dela por meio da checagem de valor vazio encapsulada.

Eis como Maybe costuma ser ilustrada:

```js
// instead of unsafe `console.log( someObj.something.else.entirely )`:

Maybe.of( someObj )
.map( prop( "something" ) )
.map( prop( "else" ) )
.map( prop( "entirely" ) )
.map( console.log );
```

Em outras palavras, se em algum ponto da cadeia obtivermos um valor `null`/`undefined`, a Maybe magicamente muda para o modo no-op — agora ela é uma instância da mônada `Nothing()`! — e para de fazer qualquer coisa pelo resto da cadeia. Isso torna o acesso a propriedade aninhada seguro contra exceções de JS se alguma propriedade estiver faltando/vazia. Isso é legal, e uma abstração bem útil, sem dúvida!

Mas... ***essa abordagem de Maybe não é uma mônada pura.***

O espírito central de uma mônada diz que ela precisa ser válida para todos os valores e não pode inspecionar o valor de jeito nenhum — nem mesmo uma checagem de null. Então essas outras implementações estão cortando caminho em nome da conveniência. Não é o fim do mundo, mas, quando o assunto é aprender algo, você provavelmente deveria aprendê-lo na forma mais pura primeiro, antes de sair dobrando as regras.

A implementação de Maybe que eu apresentei antes difere das outras Maybes principalmente por não ter a checagem de vazio dentro dela. Além disso, apresentamos `Maybe` apenas como um pareamento solto de `Just(..)`/`Nothing()`.

Então espera aí. Se não ganhamos o curto-circuito automático, por que Maybe é útil?!? Parece que esse é o ponto inteiro dela.

Não tenha medo! Podemos simplesmente fornecer a checagem de vazio externamente, e o resto do comportamento de curto-circuito da mônada Maybe vai funcionar que é uma beleza. Eis como você poderia fazer o acesso a propriedade aninhada (`someObj.something.else.entirely`) de antes, mas de forma mais "correta":

```js
function isEmpty(val) {
    return val === null || val === undefined;
}

var safeProp = curry( function safeProp(prop,obj){
    if (isEmpty( obj[prop] )) return Maybe.Nothing();
    return Maybe.of( obj[prop] );
} );

Maybe.of( someObj )
.chain( safeProp( "something" ) )
.chain( safeProp( "else" ) )
.chain( safeProp( "entirely" ) )
.map( console.log );
```

Fizemos um `safeProp(..)` que faz a checagem de vazio, e escolhe ou uma instância da mônada `Nothing()` se for o caso, ou embrulha o valor numa instância de `Just(..)` (via `Maybe.of(..)`). Depois, em vez de `map(..)`, usamos `chain(..)`, que sabe "desembrulhar" a mônada que `safeProp(..)` retorna.

Obtemos o mesmo curto-circuito da cadeia ao encontrar um valor vazio. Só não embutimos essa lógica dentro da Maybe.

O benefício da mônada, e de Maybe especificamente, é que nossos métodos `map(..)` e `chain(..)` têm uma interação consistente e previsível, independentemente de qual tipo de mônada voltar. Isso é bem legal!

## Humilde

Agora que entendemos um pouco mais de Maybe e do que ela faz, vou dar uma pequena reviravolta nela — e adicionar um pouco de humor autodepreciativo à nossa discussão — inventando a mônada Maybe+Humilde. Tecnicamente, `MaybeHumble(..)` não é uma mônada em si, mas uma função fábrica que produz uma instância da mônada Maybe.

Humilde é um wrapper de estrutura de dados assumidamente artificial que usa Maybe para acompanhar o status de um número `egoLevel`. Especificamente, instâncias de mônada produzidas por `MaybeHumble(..)` só operam de forma afirmativa se o valor de nível de ego delas for baixo o bastante (menor que `42`!) para ser considerado humilde; caso contrário, é um no-op `Nothing()`. Isso deve soar muito com Maybe; é bem parecido!

Eis a função fábrica da nossa mônada Maybe+Humilde:

```js
function MaybeHumble(egoLevel) {
    // accept anything other than a number that's 42 or higher
    return !(Number( egoLevel ) >= 42) ?
        Maybe.of( egoLevel ) :
        Maybe.Nothing();
}
```

Você vai notar que essa função fábrica é meio que como `safeProp(..)`, no sentido de que usa uma condição para decidir se deve escolher a parte `Just(..)` ou a parte `Nothing()` da Maybe.

Vamos ilustrar um uso básico:

```js
var bob = MaybeHumble( 45 );
var alice = MaybeHumble( 39 );

bob.inspect();              // Nothing
alice.inspect();            // Just(39)
```

E se a Alice ganhar um prêmio importante e agora ficar um pouquinho mais orgulhosa de si?

```js
function winAward(ego) {
    return MaybeHumble( ego + 3 );
}

alice = alice.chain( winAward );
alice.inspect();            // Nothing
```

A chamada `MaybeHumble( 39 + 3 )` cria uma instância da mônada `Nothing()` para retornar da chamada `chain(..)`, então agora a Alice não se qualifica mais como humilde.

Agora, vamos usar algumas mônadas juntas:

```js
var bob = MaybeHumble( 41 );
var alice = MaybeHumble( 39 );

var teamMembers = curry( function teamMembers(ego1,ego2){
    console.log( `Our humble team's egos: ${ego1} ${ego2}` );
} );

bob.map( teamMembers ).ap( alice );
// Our humble team's egos: 41 39
```

Recordando o uso de `ap(..)` de antes, agora podemos explicar como este código funciona.

Como `teamMembers(..)` é currificada, a chamada `bob.map(..)` passa o nível de ego do `bob` (`41`) e cria uma instância de mônada com a função restante embrulhada. Chamar `ap(alice)` n*essa* mônada chama `alice.map(..)` e passa a ela a função da mônada. O efeito é que os valores numéricos das mônadas `bob` e `alice` foram fornecidos à função `teamMembers(..)`, imprimindo a mensagem como mostrado.

Só que, se uma das mônadas ou as duas forem na verdade instâncias de `Nothing()` (porque o nível de ego delas era alto demais):

```js
var frank = MaybeHumble( 45 );

bob.map( teamMembers ).ap( frank );
// ..no output..

frank.map( teamMembers ).ap( bob );
// ..no output..
```

`teamMembers(..)` nunca é chamada (e nenhuma mensagem é impressa), porque `frank` é uma instância de `Nothing()`. Esse é o poder da mônada Maybe, e a nossa fábrica `MaybeHumble(..)` nos permite selecionar com base no nível de ego. Legal!

### Humildade

Mais um exemplo para ilustrar os comportamentos da nossa estrutura de dados Maybe+Humilde:

```js
function introduction() {
    console.log( "I'm just a learner like you! :)" );
}

var egoChange = curry( function egoChange(amount,concept,egoLevel) {
    console.log( `${amount > 0 ? "Learned" : "Shared"} ${concept}.` );
    return MaybeHumble( egoLevel + amount );
} );

var learn = egoChange( 3 );

var learner = MaybeHumble( 35 );

learner
.chain( learn( "closures" ) )
.chain( learn( "side effects" ) )
.chain( learn( "recursion" ) )
.chain( learn( "map/reduce" ) )
.map( introduction );
// Learned closures.
// Learned side effects.
// Learned recursion.
// ..nothing else..
```

Infelizmente, o processo de aprendizado parece ter sido interrompido. É que eu descobri que aprender um monte de coisas sem compartilhar com os outros infla demais o seu ego e não faz bem para as suas habilidades.

Vamos tentar uma abordagem melhor de aprendizado:

```js
var share = egoChange( -2 );

learner
.chain( learn( "closures" ) )
.chain( share( "closures" ) )
.chain( learn( "side effects" ) )
.chain( share( "side effects" ) )
.chain( learn( "recursion" ) )
.chain( share( "recursion" ) )
.chain( learn( "map/reduce" ) )
.chain( share( "map/reduce" ) )
.map( introduction );
// Learned closures.
// Shared closures.
// Learned side effects.
// Shared side effects.
// Learned recursion.
// Shared recursion.
// Learned map/reduce.
// Shared map/reduce.
// I'm just a learner like you! :)
```

Compartilhar enquanto aprende. Essa é a melhor forma de aprender mais e aprender melhor.

## Resumo

Afinal, o que é uma mônada? Uma mônada é um tipo de valor, uma interface, uma estrutura de dados do tipo objeto com comportamentos encapsulados.

Mas nenhuma dessas definições é particularmente útil. Eis uma tentativa de algo melhor: **uma mônada é como você organiza comportamento em torno de um valor de forma mais declarativa.**

Como tudo o mais neste livro, use mônadas onde elas forem úteis, mas não as use só porque todo mundo fala delas em FP. Mônadas não são uma bala de prata universal, mas oferecem alguma utilidade quando usadas com moderação.
