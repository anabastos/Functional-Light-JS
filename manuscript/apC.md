# Functional-Light JavaScript
# Apêndice C: Bibliotecas de FP

Se você vem lendo este livro do começo ao fim, pare um minuto e olhe para trás, para ver o quanto avançou desde o [Capítulo 1](ch1.md). Foi uma bela jornada. Espero que você tenha aprendido bastante e ganhado insight sobre como pensar de forma funcional nos seus próprios programas.

Quero encerrar este livro deixando alguns ponteiros rápidos para trabalhar com as bibliotecas de FP comuns e populares. Não é uma documentação exaustiva de cada uma, mas um olhar rápido sobre as coisas das quais você deve estar ciente conforme se aventura além do "Functional-Light" e entra numa FP mais ampla.

Sempre que possível, recomendo que você *não* reinvente a roda. Se encontrar uma biblioteca de FP que atenda às suas necessidades, use-a. Só use os utilitários auxiliares ad hoc deste livro — ou invente os seus! — se não achar um método de biblioteca adequado para a sua circunstância.

## Coisas para investigar

Vamos ampliar a [lista de bibliotecas de FP que você deveria conhecer, do Capítulo 1](ch1.md/#bibliotecas). Não vamos cobrir todas (há muita sobreposição), mas aqui estão as que provavelmente deveriam estar no seu radar:

* [Ramda](http://ramdajs.com): utilitários gerais de FP
* [Sanctuary](https://github.com/sanctuary-js/sanctuary): companheira da Ramda para tipos de FP
* [lodash/fp](https://github.com/lodash/lodash/wiki/FP-Guide): utilitários gerais de FP
* [functional.js](http://functionaljs.com/): utilitários gerais de FP
* [Immutable](https://github.com/facebook/immutable-js): estruturas de dados imutáveis
* [Mori](https://github.com/swannodette/mori): estruturas de dados imutáveis (inspiradas em ClojureScript)
* [Seamless-Immutable](https://github.com/rtfeldman/seamless-immutable): auxiliares para dados imutáveis
* [transducers-js](https://github.com/cognitect-labs/transducers-js): transdutores
* [monet.js](https://github.com/monet/monet.js): tipos monádicos

Existem dezenas de outras boas bibliotecas que não estão nesta lista. O fato de não estar na minha lista aqui não significa que não seja boa, nem esta lista é um endosso específico. É só um olhar rápido sobre o panorama de FP em JavaScript. Uma lista bem maior de recursos de FP pode ser [encontrada aqui](https://github.com/stoeffel/awesome-fp-js).

Um recurso extremamente importante para o mundo da FP — não é uma biblioteca, é mais uma enciclopédia! — é o [Fantasy Land](https://github.com/fantasyland/fantasy-land) (também conhecido como FL).

Definitivamente não é uma leitura leve para os fracos de coração. É um roteiro completo e detalhado de toda a FP como ela é interpretada em JavaScript. O FL virou um padrão de fato ao qual as bibliotecas de FP em JavaScript aderem, para garantir a máxima interoperabilidade.

O Fantasy Land é praticamente o oposto exato do "Functional-Light". É a abordagem sem freios e sem restrições para FP em JavaScript. Dito isso, conforme você se aventurar além deste livro, é provável que o FL esteja nesse caminho para você. Eu recomendo que você o coloque nos favoritos e volte a ele depois de pelo menos seis meses de prática no mundo real com os conceitos deste livro.

## Ramda (0.23.0)

Da [documentação da Ramda](http://ramdajs.com/):

> As funções da Ramda são currificadas automaticamente.
>
> Os parâmetros das funções da Ramda são organizados para deixar o currying conveniente. Os dados sobre os quais se opera geralmente são fornecidos por último.

Acho essa decisão de design uma das forças da Ramda. Também é importante notar que a forma de currying da Ramda (como na maioria das bibliotecas, ao que parece) é o ["currying frouxo" de que falamos no Capítulo 3](ch3.md/#user-content-loosecurry).

O [último exemplo do Capítulo 3](ch3.md/#user-content-finalshortlong) — lembra de definir um utilitário point-free `printIf(..)`? — pode ser feito com a Ramda assim:

```js
function output(msg) {
    console.log( msg );
}

function isShortEnough(str) {
    return str.length <= 5;
}

var isLongEnough = R.complement( isShortEnough );

var printIf = R.partial( R.flip( R.when ), [output] );

var msg1 = "Hello";
var msg2 = msg1 + " World";

printIf( isShortEnough, msg1 );            // Hello
printIf( isShortEnough, msg2 );

printIf( isLongEnough, msg1 );
printIf( isLongEnough, msg2 );            // Hello World
```

Algumas diferenças em relação à [abordagem do Capítulo 3](ch3.md/#user-content-finalshortlong):

* Usamos `R.complement(..)` em vez de `not(..)` para criar uma função negadora `isLongEnough(..)` em torno de `isShortEnough(..)`.

* Usamos `R.flip(..)` em vez de `reverseArgs(..)`. É importante notar que `R.flip(..)` só troca os dois primeiros argumentos, enquanto `reverseArgs(..)` inverte todos. Neste caso, `flip(..)` é mais conveniente para nós, então não precisamos de `partialRight(..)` nem desse tipo de malabarismo.

* `R.partial(..)` recebe todos os seus argumentos seguintes (além da função) como um único array.

* Como a Ramda usa currying frouxo, não precisamos de `R.uncurryN(..)` para obter um `printIf(..)` que aceite os dois argumentos. Se precisássemos, seria algo como `R.uncurryN( 2, .. )` em volta da chamada `R.partial(..)`; mas isso não é necessário.

A Ramda é uma biblioteca muito popular e poderosa. É um ótimo ponto de partida se você está praticando a adição de FP à sua base de código.

## Lodash/fp (4.17.4)

O Lodash é uma das bibliotecas mais populares de todo o ecossistema JS. Eles publicam uma versão "amigável a FP" da API como ["lodash/fp"](https://github.com/lodash/lodash/wiki/FP-Guide).

No [Capítulo 9, vimos como compor operações em lista independentes](ch9.md/#compondo-utilitários-independentes) (`map(..)`, `filter(..)` e `reduce(..)`). Veja como poderíamos fazer isso com o "lodash/fp":

```js
var sum = (x,y) => x + y;
var double = x => x * 2;
var isOdd = x => x % 2 == 1;

fp.compose( [
    fp.reduce( sum )( 0 ),
    fp.map( double ),
    fp.filter( isOdd )
] )
( [1,2,3,4,5] );                    // 18
```

Em vez do prefixo de namespace mais familiar `_.`, o "lodash/fp" define seus métodos com `fp.` como prefixo de namespace. Acho isso um diferenciador útil, e em geral mais agradável aos meus olhos do que `_.` de qualquer forma!

Observe que `fp.compose(..)` (também conhecido como `_.flowRight(..)` no lodash propriamente dito) recebe um array de funções em vez de argumentos individuais.

Não dá para superar a estabilidade, o suporte amplo da comunidade e a performance do lodash. É uma aposta sólida para suas explorações de FP.

## Mori (0.3.2)

No [Capítulo 6](ch6.md), já demos uma olhada rápida na biblioteca Immutable.js, provavelmente a mais conhecida para estruturas de dados imutáveis.

Vamos ver outra biblioteca popular: [Mori](https://github.com/swannodette/mori). A Mori foi projetada com uma abordagem diferente (aparentemente mais parecida com FP) de API: ela usa funções independentes em vez de métodos diretamente nos valores.

```js
var state = mori.vector( 1, 2, 3, 4 );

var newState = mori.assoc(
    mori.into( state, Array.from( {length: 39} ) ),
    42,
    "meaning of life"
);

state === newState;                        // false

mori.get( state, 2 );                    // 3
mori.get( state, 42 );                    // undefined

mori.get( newState, 2 );                // 3
mori.get( newState, 42 );                // "meaning of life"

mori.toJs( newState ).slice( 1, 3 );    // [2,3]
```

Algumas coisas interessantes a destacar sobre a Mori neste exemplo:

* Estamos usando um `vector` em vez de uma `list` (como se poderia supor), principalmente porque a documentação diz que ele se comporta mais como esperamos que os arrays de JS se comportem.

* Não podemos simplesmente definir aleatoriamente uma posição além do fim do vetor como fazemos com arrays de JS; isso lança uma exceção. Então temos que primeiro "crescer" o vetor usando `mori.into(..)` com um array do tamanho adequado de slots extras que queremos. Uma vez que temos um vetor com 43 slots (4 + 39), podemos definir o slot final (posição `42`) com o valor `"meaning of life"` usando o método `mori.assoc(..)`.

* O passo intermediário de criar um vetor maior com `mori.into(..)` e depois criar outro a partir dele com `mori.assoc(..)` pode parecer ineficiente. Mas a beleza das estruturas de dados imutáveis é que não há clonagem acontecendo aqui. Cada vez que uma "mudança" é feita, a nova estrutura de dados apenas registra a diferença em relação ao estado anterior.

A Mori é fortemente inspirada em ClojureScript. A API dela vai soar bem familiar se você tem experiência (ou trabalha atualmente!) com essa linguagem. Como não tenho essa experiência, acho os nomes dos métodos um pouco estranhos de acostumar.

Mas eu gosto muito do design de funções independentes em vez de métodos nos valores. A Mori também tem algumas funções que retornam automaticamente arrays de JS comuns, o que é uma conveniência e tanto.

## Bônus: FPO

No [Capítulo 2, apresentamos um padrão](ch2.md/#argumentos-nomeados) para lidar com argumentos chamado "argumentos nomeados", que em JS significa usar um objeto no ponto de chamada para mapear propriedades para parâmetros desestruturados da função:

```js
function foo( {x,y} = {} ) {
    console.log( x, y );
}

foo( {
    y: 3
} );                    // undefined 3
```

Depois, no [Capítulo 3, falamos sobre estender](ch3.md/#a-ordem-importa) nossas ideias de currying e aplicação parcial para funcionar com argumentos nomeados, assim:

```js
function foo({ x, y, z } = {}) {
    console.log( `x:${x} y:${y} z:${z}` );
}

var f1 = curryProps( foo, 3 );

f1( {y: 2} )( {x: 1} )( {z: 3} );
```

Um grande benefício desse estilo é poder passar argumentos (mesmo com currying ou aplicação parcial!) em qualquer ordem, sem precisar do malabarismo de parâmetros ao estilo `reverseArgs(..)`. Outro é poder omitir um argumento opcional simplesmente não o especificando, em vez de passar um placeholder feio.

Na minha jornada aprendendo FP, eu me frustrava com frequência com essas duas irritações de funções com argumentos posicionais tradicionais; por isso passei a valorizar muito o estilo de argumentos nomeados para resolver essas questões.

Um dia, eu estava matutando sobre esse estilo de codificação FP e me perguntei como seria se uma biblioteca de FP inteira tivesse todos os seus métodos de API expostos nesse estilo. Comecei a experimentar, mostrei esses experimentos para algumas pessoas da comunidade de FP e recebi um retorno positivo.

A partir desses experimentos, eventualmente nasceu a biblioteca [FPO](https://github.com/getify/fpo) (pronuncia-se "eff-poh"); FPO significa FP-with-Objects, caso você esteja se perguntando.

Da documentação:

```js
// Ramda's `reduce(..)`
R.reduce(
    (acc,v) => acc + v,
    0,
    [3,7,9]
);  // 19

// FPO named-argument method style
FPO.reduce({
    arr: [3,7,9],
    fn: ({acc,v}) => acc + v
}); // 19
```

Nas implementações tradicionais de `reduce(..)` em bibliotecas (como a Ramda), o parâmetro do valor inicial fica no meio e não é opcional. O método `reduce(..)` da FPO aceita os argumentos em qualquer ordem, e você pode omitir o valor inicial opcional se quiser.

Como na maioria das outras bibliotecas de FP, os métodos de API da FPO são currificados de forma frouxa automaticamente, então você pode não só fornecer os argumentos em qualquer ordem, mas também especializar a função fornecendo os argumentos ao longo de várias chamadas:

```js
var f = FPO.reduce({ arr: [3,7,9] });

// later

f({ fn: ({acc,v}) => acc + v });    // 19
```

Por fim, todos os métodos de API da FPO também são expostos usando o estilo tradicional de argumentos posicionais — você vai ver que todos são muito parecidos com os da Ramda e de outras bibliotecas — sob o namespace `FPO.std.*`:

```js
FPO.std.reduce(
    (acc,v) => acc + v,
    undefined,
    [3,7,9]
);  // 19
```

Se a forma de argumentos nomeados da FPO para FP te agradar, talvez dê uma olhada na biblioteca e veja o que você acha. Ela tem uma suíte de testes completa e a maior parte da funcionalidade de FP que você esperaria, incluindo tudo o que cobrimos neste texto para te colocar de pé e andando com Functional-Light JavaScript!

## Bônus #2: fasy

As iterações de FP (`map(..)`, `filter(..)` etc.) são quase sempre modeladas como operações síncronas, o que significa que percorremos ansiosamente todos os passos da iteração imediatamente. Aliás, outros padrões de FP como composição e até transdução também são iterações, e também são modelados exatamente assim.

Mas o que acontece se um ou mais passos de uma iteração precisarem ser concluídos de forma assíncrona? Você pode pular para a conclusão de que Observables (veja o [Capítulo 10](ch10.md/#observables)) é a resposta natural, mas não é o que precisamos.

Deixe-me ilustrar rapidamente.

Imagine que você tem uma lista de URLs que representam imagens que quer carregar em uma página web. A busca das imagens é assíncrona, obviamente. Então isso não vai funcionar bem como você espera:

```js
var imageURLs = [
    "https://some.tld/image1.png",
    "https://other.tld/image2.png",
    "https://various.tld/image3.png"
];

var images = imageURLs.map( fetchImage );
```

O array `images` não vai conter as imagens. Dependendo do comportamento de `fetchImage(..)`, provavelmente ele retorna uma promise para o objeto da imagem assim que o download termina. Então `images` agora seria uma lista de promises.

Claro, você poderia então usar `Promise.all(..)` para esperar todas essas promises resolverem e depois desembrulhar um array com os resultados dos objetos de imagem quando a coisa terminar:

```js
Promise.all( images )
.then(function allImages(imgObjs){
    // ..
});
```

Infelizmente, esse "truque" só funciona se você for executar todos os passos assíncronos concorrentemente (em vez de serialmente, um após o outro), e só se a operação for uma chamada `map(..)` como mostrado. Se você quer assincronia serial, ou se quer, por exemplo, fazer um `filter(..)` concorrente, isso não vai funcionar direito; é possível, mas é mais bagunçado.

E algumas operações naturalmente exigem assincronia serial, como por exemplo um `reduce(..)` assíncrono, que claramente precisa funcionar da esquerda para a direita, um de cada vez; esses passos não podem ser executados concorrentemente e ainda fazer a operação ter algum sentido.

Como eu disse, Observables (veja o [Capítulo 10](ch10.md/#observables)) não é a resposta para esse tipo de tarefa. O motivo é que a coordenação de assincronia de um Observable acontece entre operações separadas, não entre passos/iterações em um único nível de operação.

Outra forma de visualizar essa distinção é que Observables suportam "assincronia vertical", enquanto o que estou falando seria "assincronia horizontal".

Considere:

```js
var obsv = Rx.Observable.from( [1,2,3,4,5] );

obsv
.map( x => x * 2 )
.delay( 100 )        // <-- vertical asynchrony
.map( x => x + 1 )
.subscribe( v => console.log );
// {after 100 ms}
// 3
// 5
// 7
// 9
// 11
```

Se por algum motivo eu quisesse garantir que houvesse um atraso de 100 ms entre o momento em que `1` foi processado pelo primeiro `map(..)` e o momento em que `2` foi processado, isso seria a "assincronia horizontal" a que me refiro. Não existe exatamente um jeito limpo de modelar isso.

E claro, estou usando um atraso arbitrário nessa descrição, mas na prática seria mais provavelmente assincronia serial como um reduce assíncrono, em que cada passo daquela iteração de redução pode levar algum tempo antes de terminar e deixar o próximo passo ser processado.

Então, como damos suporte a iteração serial e concorrente em operações assíncronas?

**fasy** (pronuncia-se como "Tracy", mas com um "f") é uma pequena biblioteca utilitária que construí para dar suporte exatamente a esse tipo de tarefa. Você pode encontrar mais informações sobre ela [aqui](https://github.com/getify/fasy).

Para ilustrar **fasy**, vamos comparar um `map(..)` concorrente com um `map(..)` serial:

```js
FA.concurrent.map( fetchImage, imageURLs )
.then( function allImages(imgObjs){
    // ..
} );

FA.serial.map( fetchImage, imageURLs )
.then( function allImages(imgObjs){
    // ..
} );
```

Em ambos os casos, o handler `then(..)` só será invocado depois que todas as buscas tiverem terminado completamente. A diferença é se as buscas vão todas começar concorrentemente (ou seja, "em paralelo") ou sair uma de cada vez.

Seu instinto pode ser que o concorrente seria sempre preferível, e embora isso possa ser comum, não é sempre o caso.

Por exemplo, e se `fetchImage(..)` mantiver um cache de imagens buscadas e verificar o cache antes de fazer a requisição de rede de verdade? E se, além disso, a lista de `imageURLs` puder ter duplicatas? Você certamente iria querer que a primeira busca de uma URL de imagem terminasse (e populasse o cache) antes de fazer a verificação da URL duplicada mais adiante na lista.

De novo, inevitavelmente haverá casos em que assincronia concorrente ou serial será necessária. Reduções assíncronas serão sempre seriais, enquanto mapeamentos assíncronos provavelmente tenderão a ser mais concorrentes, mas também podem precisar ser seriais em alguns casos. É por isso que **fasy** suporta todas essas opções.

Junto com Observables, **fasy** vai te ajudar a estender mais padrões e princípios de FP para suas operações assíncronas.

## Resumo

JavaScript não foi particularmente projetado como uma linguagem de FP. No entanto, ele tem o suficiente dos fundamentos (como valores de função, closures etc.) para que possamos torná-lo amigável a FP. E as bibliotecas que examinamos aqui vão te ajudar nisso.

Armado com os conceitos deste livro, você está pronto para encarar código do mundo real. Encontre uma biblioteca de FP boa e confortável e mergulhe. Pratique, pratique, pratique!

Então... é isso. Compartilhei o que eu tenho para você, por enquanto. Por meio deste, eu oficialmente te certifico como programador "Functional-Light JavaScript"! É hora de encerrar este "capítulo" da nossa história de aprender FP juntos. Mas minha jornada de aprendizado continua; espero que a sua também continue!
