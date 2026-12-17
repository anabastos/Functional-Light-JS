# Functional-Light JavaScript
# Capítulo 1: Por que Programação Funcional?

> Programador funcional: (substantivo) Aquele que dá o nome "x" às variáveis, "f" às funções e "zygohistomorphic prepromorphism" aos padrões de código
>
> James Iry @jamesiry 5/13/15
>
> https://twitter.com/jamesiry/status/598547781515485184

Programação Funcional (FP) não é, de jeito nenhum, um conceito novo. Ela existe praticamente ao longo da história inteira da programação. Porém, e não sei se é justo dizer isso, mas... não pareceu ser um conceito tão mainstream no mundo dos desenvolvedores em geral até, talvez, os últimos anos. Acho que a FP era mais um território de acadêmicos.

Mas isso está mudando. Um movimento de interesse cresce em torno da FP, não só no nível das linguagens, mas até em bibliotecas e frameworks. É bem possível que você esteja lendo este texto porque finalmente percebeu que a FP é algo que não dá mais para ignorar. Ou talvez você seja como eu: já tentou aprender FP várias vezes, mas travou ao tentar atravessar todos os termos e toda a notação matemática.

O propósito deste primeiro capítulo é responder a perguntas como "Por que eu deveria usar o estilo FP no meu código?" e "Como o Functional-Light JavaScript se compara ao que os outros dizem sobre FP?". Depois de prepararmos esse terreno, ao longo do resto do livro vamos destrinchar, peça por peça, as técnicas e os padrões para escrever JS no estilo Functional-Light.

## De relance

Vamos ilustrar rapidamente a ideia de "Functional-Light JavaScript" com um retrato de antes e depois do código. Considere:

```js
var numbers = [4,10,0,27,42,17,15,-6,58];
var faves = [];
var magicNumber = 0;

pickFavoriteNumbers();
calculateMagicNumber();
outputMsg();                // The magic number is: 42

// ***************

function calculateMagicNumber() {
    for (let fave of faves) {
        magicNumber = magicNumber + fave;
    }
}

function pickFavoriteNumbers() {
    for (let num of numbers) {
        if (num >= 10 && num <= 20) {
            faves.push( num );
        }
    }
}

function outputMsg() {
    var msg = `The magic number is: ${magicNumber}`;
    console.log( msg );
}
```

Agora considere um estilo bem diferente que chega exatamente ao mesmo resultado:

```js
var sumOnlyFavorites = FP.compose( [
    FP.filterReducer( FP.gte( 10 ) ),
    FP.filterReducer( FP.lte( 20 ) )
] )( sum );

var printMagicNumber = FP.pipe( [
    FP.reduce( sumOnlyFavorites, 0 ),
    constructMsg,
    console.log
] );

var numbers = [4,10,0,27,42,17,15,-6,58];

printMagicNumber( numbers );        // The magic number is: 42

// ***************

function sum(x,y) { return x + y; }
function constructMsg(v) { return `The magic number is: ${v}`; }
```

Depois que você entender FP e Functional-Light, provavelmente é assim que você vai *ler* e processar mentalmente esse segundo trecho:

> Primeiro criamos uma função chamada `sumOnlyFavorites(..)` que é a combinação de três outras funções. Combinamos dois filtros: um verifica se um valor é maior-ou-igual a 10, e outro, se é menor-ou-igual a 20. Então incluímos o redutor `sum(..)` na composição do transdutor. A função resultante, `sumOnlyFavorites(..)`, é um redutor que verifica se um valor passa nos dois filtros e, se passar, soma o valor a um acumulador.
>
> Depois criamos outra função, `printMagicNumber(..)`, que primeiro reduz uma lista de números usando aquele redutor `sumOnlyFavorites(..)` que acabamos de definir, resultando na soma apenas dos números que passaram nas verificações de *favoritos*. Em seguida, `printMagicNumber(..)` canaliza essa soma final para `constructMsg(..)`, que cria um valor string que por fim vai para `console.log(..)`.

Todas essas peças em movimento *falam* com um desenvolvedor FP de um jeito que, provavelmente, parece muito estranho para você agora. Este livro vai te ajudar a *falar* esse mesmo tipo de raciocínio, para que ele fique tão legível para você quanto qualquer outro código — se não mais!

Mais alguns comentários rápidos sobre essa comparação de código:

* É provável que, para muitos leitores, o primeiro trecho pareça mais confortável/legível/fácil de manter do que o segundo. Não tem problema nenhum se for esse o caso. Você está exatamente no lugar certo. Tenho certeza de que, se você aguentar até o fim do livro e praticar tudo o que discutirmos, esse segundo trecho vai acabar ficando bem mais natural — talvez até preferível!

* Talvez você tenha feito a tarefa de um jeito bem diferente, ou totalmente diferente, de qualquer um dos trechos apresentados. Também não tem problema. Este livro não vai ser prescritivo, ditando que você deve fazer algo de um jeito específico. O objetivo é ilustrar os prós e contras de vários padrões e te capacitar a tomar essas decisões. No fim do livro, a sua abordagem para a tarefa talvez fique um pouco mais próxima do segundo trecho do que está agora.

* Também é possível que você já seja um desenvolvedor FP experiente, folheando o começo deste livro para ver se tem algo útil para ler. Esse segundo trecho certamente tem partes bem familiares. Mas também aposto que você pensou "Hmmm, eu não teria feito *assim*..." algumas vezes. Tudo bem, e perfeitamente razoável.

    Este não é um livro de FP tradicional e canônico. Às vezes vamos parecer bem heréticos nas nossas abordagens. Buscamos um equilíbrio pragmático entre os benefícios claros e inegáveis da FP e a necessidade de entregar JS viável e fácil de manter sem ter que encarar uma montanha intimidadora de matemática/notação/terminologia. Esta não é *a sua* FP, é o "Functional-Light JavaScript".

Quaisquer que sejam os seus motivos para ler este livro, seja bem-vindo!

## Confiança

Tenho uma premissa bem simples que, de certo modo, sustenta tudo o que faço como professor de desenvolvimento de software (em JavaScript): código em que você não pode confiar é código que você não entende. O contrário também vale: código que você não entende é código em que você não pode confiar. E mais: se você não pode confiar nem entender o seu código, então não pode ter confiança nenhuma de que o código que escreve serve para a tarefa. Você roda o programa e basicamente torce.

O que quero dizer com confiar? Quero dizer que você consegue verificar — lendo e raciocinando, não apenas executando — que entende o que um trecho de código *vai* fazer; você não está só contando com o que ele *deveria* fazer. Mais vezes do que talvez fosse prudente, tendemos a depender da execução de suítes de teste para verificar a correção dos nossos programas. Não quero sugerir que testes sejam ruins. Mas acho que deveríamos almejar entender nosso código bem o suficiente para saber que a suíte de testes vai passar antes de ela rodar.

As técnicas que formam a base da FP foram projetadas com a mentalidade de ter muito mais confiança nos nossos programas só por lê-los. Alguém que entende FP — e que tem disciplina para usá-la diligentemente nos seus programas — vai escrever código que **ela e os outros** conseguem ler e verificar que o programa fará o que querem.

A confiança também aumenta quando usamos técnicas que evitam ou minimizam fontes prováveis de bugs. Talvez esse seja um dos maiores argumentos de venda da FP: programas FP costumam ter menos bugs, e os bugs que existem geralmente ficam em lugares mais óbvios, então são mais fáceis de achar e corrigir. Código FP tende a ser mais resistente a bugs — certamente não à prova de bugs, porém.

Conforme você avança pelo livro, vai começar a desenvolver mais confiança no código que escreve, porque vai usar padrões e práticas já bem comprovados; e vai evitar as causas mais comuns de bugs de programa!

## Comunicação

Por que a Programação Funcional é importante? Para responder, precisamos dar um passo bem maior para trás e falar sobre por que a programação em si é importante.

Pode te surpreender ouvir isso, mas eu não acredito que código seja, primordialmente, um conjunto de instruções para o computador. Na verdade, acho que o fato de o código instruir o computador é quase um acidente feliz.

Acredito muito firmemente que o papel bem mais importante do código é ser um meio de comunicação com outros seres humanos.

Você provavelmente sabe por experiência que grande parte do seu tempo "programando" é, na verdade, gasta lendo código que já existe. Pouquíssimos de nós têm o privilégio de passar todo o tempo, ou a maior parte dele, simplesmente produzindo código novo e nunca lidando com código que outros (ou nós mesmos no passado) escreveram.

É amplamente estimado que desenvolvedores gastam 70% do tempo de manutenção de código lendo para entendê-lo. Isso abre os olhos. 70%. Não é à toa que a média global de linhas de código escritas por dia por um programador seja em torno de 10. Passamos até 7 horas do dia só lendo o código para descobrir onde essas 10 linhas devem ir!

Precisamos focar muito mais na legibilidade do nosso código. E, aliás, legibilidade não é só menos caracteres. Na verdade, o que mais impacta a legibilidade é a familiaridade.<a href="#user-content-footnote-1"><sup>1</sup></a>

Se vamos dedicar tempo a fazer código mais legível e compreensível, a FP é central nesse esforço. Os princípios da FP são bem estabelecidos, profundamente estudados e validados, e comprovadamente verificáveis. Tirar tempo para aprender e empregar esses princípios de FP vai, no fim, levar a um código mais prontamente e reconhecidamente familiar para você e para os outros. O aumento da familiaridade com o código, e a rapidez desse reconhecimento, vão melhorar a legibilidade do código.

Por exemplo, depois que você aprender o que `map(..)` faz, vai conseguir identificar e entender quase instantaneamente quando vir isso em qualquer programa. Mas, toda vez que você vê um laço `for`, vai ter que ler o laço inteiro para entendê-lo. A sintaxe do laço `for` pode ser familiar, mas a substância do que ele faz não é; ela tem que ser *lida*, toda vez.

Tendo mais código reconhecível de relance, e assim gastando menos tempo descobrindo o que o código faz, nossa atenção fica livre para pensar nos níveis mais altos da lógica do programa; é isso o que realmente importa e que mais precisa da nossa atenção, de qualquer forma.

A FP (pelo menos, sem toda a terminologia pesando em cima) é uma das ferramentas mais eficazes para criar código legível. *É por isso* que ela é tão importante.

## Legibilidade

Legibilidade não é uma característica binária. É um fator humano em grande parte subjetivo, que descreve a nossa relação com o código. E ele vai variar naturalmente com o tempo, à medida que nossas habilidades e nosso entendimento evoluem. Já passei por efeitos parecidos com os da figura a seguir, e, pelo que ouço, muitas outras pessoas com quem conversei também.

<p align="center">
    <img src="images/fig17.png" width="50%">
</p>

Talvez você se pegue passando por efeitos parecidos enquanto trabalha pelo livro. Mas anime-se: se você aguentar até o fim, a curva volta a subir!

*Imperativo* descreve o código que a maioria de nós provavelmente já escreve naturalmente; ele foca em instruir o computador com precisão sobre *como* fazer algo. Código declarativo — o tipo que vamos aprender a escrever, que adere aos princípios de FP — é o código que foca mais em descrever *qual* resultado.

Vamos revisitar os dois trechos de código apresentados antes neste capítulo.

O primeiro trecho é imperativo, focado quase que inteiramente em *como* executar as tarefas; ele está cheio de instruções `if`, laços `for`, variáveis temporárias, reatribuições, mutações de valores, chamadas de função com efeitos colaterais e fluxo de dados implícito entre funções. Você certamente *consegue* percorrer a lógica dele para ver como os números fluem e mudam até o estado final, mas não é nem um pouco claro ou direto.

O segundo trecho é mais declarativo; ele dispensa a maioria dessas técnicas imperativas que citei. Repare que não há condicionais explícitos, laços, efeitos colaterais, reatribuições ou mutações; em vez disso, ele emprega padrões conhecidos (no mundo da FP, pelo menos!) e confiáveis, como filtragem, redução, transdução e composição. O foco se desloca do *como* de baixo nível para o *qual* resultado de nível mais alto.

Em vez de mexer com uma instrução `if` para testar um número, delegamos isso a um utilitário FP bem conhecido, como `gte(..)` (maior-ou-igual-a), e então focamos na tarefa mais importante: combinar esse filtro com outro filtro e uma função de soma.

Além disso, o fluxo de dados pelo segundo programa é explícito:

1. Uma lista de números entra em `printMagicNumber(..)`.
2. Um de cada vez, esses números são processados por `sumOnlyFavorites(..)`, resultando em um único número total, só com os tipos de número favoritos.
3. Esse total é convertido em uma string de mensagem com `constructMsg(..)`.
4. A string de mensagem é impressa no console com `console.log(..)`.

Você ainda pode achar essa abordagem convoluta, e o trecho imperativo mais fácil de entender. Você está muito mais acostumado com ele; a familiaridade tem uma influência profunda nos nossos julgamentos de legibilidade. No fim do livro, porém, você terá internalizado os benefícios da abordagem declarativa do segundo trecho, e essa familiaridade vai dar vida à legibilidade dele.

Sei que pedir para você acreditar nisso neste ponto é um ato de fé.

É preciso bem mais esforço, e às vezes mais código, para melhorar a legibilidade como estou sugerindo, e para minimizar ou eliminar muitos dos erros que levam a bugs. Honestamente, quando comecei a escrever este livro, eu jamais teria conseguido escrever (ou mesmo entender direito!) aquele segundo trecho. Conforme agora estou mais adiantado na minha jornada de aprendizado, ele ficou mais natural e confortável.

Se você espera que a refatoração para FP, como uma bala de prata mágica, transforme rapidamente seu código em algo mais gracioso, elegante, esperto, resiliente e conciso — que isso venha fácil no curto prazo —, infelizmente essa não é uma expectativa realista.

A FP é um jeito bem diferente de pensar sobre como o código deve ser estruturado, para tornar o fluxo de dados muito mais óbvio e ajudar o seu leitor a acompanhar o seu raciocínio. Vai levar tempo. Esse esforço vale muito a pena, mas pode ser uma jornada árdua.

Ainda costumo precisar de várias tentativas para refatorar um trecho de código imperativo em FP mais declarativa antes de chegar a algo claro o suficiente para eu entender depois. Descobri que converter para FP é um processo iterativo lento, e não uma virada binária rápida de um paradigma para outro.

Também aplico o teste do "ensinar depois" a cada pedaço de código que escrevo. Depois de escrever um trecho de código, deixo ele quieto por algumas horas ou dias, volto e tento lê-lo com olhos frescos, fingindo que preciso ensiná-lo ou explicá-lo para outra pessoa. Normalmente, nas primeiras passadas, ele está embaralhado e confuso, então ajusto e repito!

Não estou tentando desanimar você. Eu realmente quero que você atravesse esse mato. Fico feliz por ter feito isso. Finalmente começo a ver a curva se inclinando para cima, na direção de uma legibilidade melhor. O esforço valeu a pena. Também vai valer para você.

## Perspectiva

A maioria dos outros textos sobre FP parece adotar uma abordagem de cima para baixo, mas vamos na direção oposta: trabalhando de baixo para cima, vamos destrinchar os princípios fundamentais básicos que, acredito, os FPers formais admitiriam ser o andaime de tudo o que fazem. Mas, na maior parte do tempo, vamos nos manter a uma distância segura da maior parte da terminologia intimidante ou da notação matemática que tão facilmente frustra quem está aprendendo.

Acredito que importa menos como você chama uma coisa e mais que você entenda o que ela é e como funciona. Isso não quer dizer que terminologia compartilhada não tenha importância — sem dúvida ela facilita a comunicação entre profissionais experientes. Mas, para quem está aprendendo, descobri que ela pode distrair.

Então este livro vai tentar focar mais nos conceitos básicos e menos no enfeite sofisticado. Isso não quer dizer que não haverá terminologia; vai haver, com certeza. Mas não se enrole demais nas palavras sofisticadas. Onde for necessário, olhe além delas, para as ideias.

Chamo a prática menos formal deste livro de "Functional-Light Programming" porque acho que onde o formalismo da FP de verdade sofre é no fato de poder ser bem esmagador se você já não estiver acostumado com pensamento formal. Não estou só chutando; esta é a minha história pessoal. Mesmo depois de ensinar FP e escrever este livro, ainda posso dizer que o formalismo dos termos e da notação em FP é muito, muito difícil para mim de processar. Tentei, tentei, e não consigo passar por boa parte dele.

Conheço muitos FPers que acreditam que o formalismo em si ajuda o aprendizado. Mas acho que existe claramente um penhasco onde isso só se torna verdade depois que você alcança certo conforto com o formalismo. Se você já tem formação em matemática ou até alguma experiência com certas variantes de CS, isso pode vir mais naturalmente. Mas alguns de nós não têm, e, por mais que tentemos, o formalismo continua atrapalhando.

Então este livro apresenta os conceitos sobre os quais acredito que a FP é construída, mas chega a eles te dando um empurrão por baixo para escalar o penhasco, em vez de gritar condescendentemente lá de cima, mandando você descobrir sozinho como escalar no caminho.

## Como encontrar equilíbrio

Se você está no mundo da programação há bastante tempo, provavelmente já ouviu a expressão "YAGNI": "You Ain't Gonna Need It" (você não vai precisar disso). Esse princípio vem principalmente da programação extrema e ressalta o alto risco e o custo de construir uma feature antes de ela ser necessária.

Às vezes adivinhamos que vamos precisar de uma feature no futuro, construímos agora acreditando que será mais fácil fazê-lo enquanto construímos outras coisas, e depois percebemos que adivinhamos errado e a feature não era necessária, ou precisava ser bem diferente. Outras vezes adivinhamos certo, mas construímos a feature cedo demais e consumimos tempo das features que são genuinamente necessárias agora; pagamos um custo de oportunidade diluindo nossa energia.

YAGNI nos desafia a lembrar: mesmo que pareça contraintuitivo numa situação, muitas vezes devemos adiar a construção de algo até que ele seja necessário no presente. Tendemos a exagerar nossas estimativas mentais do custo futuro de refatoração para adicioná-lo depois, quando for necessário. As chances são de que não será tão difícil fazer depois quanto supomos.

Aplicando isso à programação funcional, eu faria esta advertência: haverá muitos padrões interessantes e envolventes discutidos neste texto, mas só porque você acha um padrão empolgante de aplicar, isso não significa necessariamente que seja apropriado fazê-lo em determinada parte do seu código.

É aqui que vou divergir de muitos FPers formais: só porque você *pode* aplicar FP a algo não significa que você *deve* aplicar FP a isso. Além disso, há muitas maneiras de fatiar um problema e, mesmo que você tenha aprendido uma abordagem mais sofisticada e mais "à prova de futuro" para manutenção e extensibilidade, um padrão FP mais simples pode ser mais que suficiente naquele ponto.

Em geral, recomendo buscar equilíbrio no que você codifica e ser conservador na aplicação de conceitos de FP enquanto você pega o jeito. Use o princípio YAGNI por padrão para decidir se determinado padrão ou abstração vai ajudar aquela parte do código a ficar mais legível ou se está apenas introduzindo uma sofisticação esperta que não é (ainda) justificada.

> Lembrete: qualquer ponto de extensibilidade que nunca é usado não é só esforço desperdiçado, é provável que também atrapalhe você
>
> Jeremy D. Miller @jeremydmiller 2/20/15
>
> https://twitter.com/jeremydmiller/status/568797862441586688

Lembre-se: cada linha de código que você escreve tem um custo de leitura associado. Esse leitor pode ser outro membro da equipe, ou até você mesmo no futuro. Nenhum desses leitores vai ficar impressionado com uma sofisticação desnecessariamente esperta, exagerada só para exibir a sua proeza em FP.

O melhor código é o mais legível no futuro, porque ele encontra exatamente o equilíbrio certo entre o que pode/deve ser (idealismo) e o que precisa ser (pragmatismo).

## Recursos

Recorri a muitos recursos diferentes para conseguir compor este texto. Acredito que você também possa se beneficiar deles, então quis reservar um momento para apontá-los.

### Livros

Alguns livros de FP/JavaScript que você definitivamente deveria ler:

* [Professor Frisby's Mostly Adequate Guide to Functional Programming](https://drboolean.gitbooks.io/mostly-adequate-guide/content/ch1.html) de [Brian Lonsdorf](https://twitter.com/drboolean)
* [JavaScript Allongé](https://leanpub.com/javascriptallongesix) de [Reg Braithwaite](https://twitter.com/raganwald)
* [Functional JavaScript](http://shop.oreilly.com/product/0636920028857.do) de [Michael Fogus](https://twitter.com/fogus)

### Blogs/sites

Alguns outros autores e conteúdos que você deveria conferir:

* [Fun Fun Function Videos](https://www.youtube.com/watch?v=BMUiFMZr7vk) de [Mattias P Johansson](https://twitter.com/mpjme)
* [Awesome FP JS](https://github.com/stoeffel/awesome-fp-js)
* [Kris Jenkins](http://blog.jenkster.com/2015/12/what-is-functional-programming.html)
* [Eric Elliott](https://medium.com/@_ericelliott)
* [James A Forbes](https://james-forbes.com/)
* [James Longster](https://github.com/jlongster)
* [André Staltz](http://staltz.com/)
* [Functional Programming Jargon](https://github.com/hemanth/functional-programming-jargon#functional-programming-jargon)
* [Functional Programming Exercises](https://github.com/InceptionCode/Functional-Programming-Exercises)

### Bibliotecas

Os trechos de código deste livro, em grande parte, não dependem de bibliotecas. Cada operação que descobrirmos, vamos derivar como implementá-la em JavaScript autônomo e puro. Porém, conforme você começar a construir mais do seu código real com FP, logo vai querer uma biblioteca que ofereça versões otimizadas e altamente confiáveis desses utilitários comumente aceitos.

Aliás, você precisa consultar a documentação das funções de biblioteca que usar para garantir que sabe como elas funcionam. Haverá muitas semelhanças, em muitas delas, com o código que construímos neste texto, mas sem dúvida haverá algumas diferenças, até entre bibliotecas populares.

Aqui estão algumas bibliotecas FP populares para JavaScript que são um ótimo ponto de partida para a sua exploração:

* [Ramda](http://ramdajs.com)
* [lodash/fp](https://github.com/lodash/lodash/wiki/FP-Guide)
* [functional.js](http://functionaljs.com/)
* [Immutable.js](https://github.com/facebook/immutable-js)

[O Apêndice C examina essas bibliotecas com mais profundidade](apC.md/#coisas-para-investigar), e outras também.

## Resumo

Você pode ter vários motivos para começar a ler este livro, e expectativas diferentes sobre o que vai tirar dele. Este capítulo explicou por que quero que você leia o livro e o que quero que você tire da jornada. Ele também te ajuda a explicar para os outros (como seus colegas desenvolvedores) por que eles deveriam vir junto na jornada!

Programação funcional é sobre escrever código baseado em princípios comprovados, para ganharmos um nível de confiança e segurança sobre o código que escrevemos e lemos. Não deveríamos nos contentar em escrever código que *esperamos* ansiosamente que funcione e depois soltar um suspiro de alívio quando a suíte de testes passa. Deveríamos *saber* o que ele vai fazer antes de rodá-lo, e deveríamos ter absoluta confiança de que comunicamos todas essas ideias no nosso código para o benefício dos outros leitores (incluindo nós mesmos no futuro).

Esse é o coração do Functional-Light JavaScript. O objetivo é aprender a nos comunicar efetivamente com o nosso código, sem ter que sufocar sob montanhas de notação ou terminologia para chegar lá.

A jornada para aprender programação funcional começa com o entendimento profundo da natureza do que é uma função. É disso que tratamos no próximo capítulo.

----

<a name="footnote-1"><sup>1</sup></a>Buse, Raymond P. L., e Westley R. Weimer. “Learning a Metric for Code Readability.” IEEE Transactions on Software Engineering, IEEE Press, julho de 2010, dl.acm.org/citation.cfm?id=1850615.
