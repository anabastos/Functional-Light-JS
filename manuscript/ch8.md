# Functional-Light JavaScript
# Capítulo 8: Recursão

Você se divertiu descendo pela nossa toca de coelho de closures/objetos no capítulo anterior? Bem-vindo de volta!

Na página seguinte, vamos pular de cabeça no tema de recursão.

<hr>

*(restante da página intencionalmente deixado em branco)*

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

<div style="page-break-after: always;"></div>

Vamos falar de recursão. Antes de mergulhar, consulte a página anterior para a definição formal.

Piada fraca, eu sei. :)

Recursão é uma daquelas técnicas de programação que a maioria dos devs admite ser muito poderosa, mas que a maioria deles também não gosta de usar. Nesse sentido, eu a colocaria na mesma categoria das expressões regulares. Poderosa, mas confusa, e por isso vista como *não vale o esforço*.

Sou um grande fã de recursão, e você também pode ser! Infelizmente, muitos exemplos de recursão focam em tarefas acadêmicas triviais, como gerar sequências de Fibonacci. Se você precisa desse tipo de número no seu programa -- e, convenhamos, isso não é nada comum! --, provavelmente vai perder o quadro geral.

Na verdade, recursão é uma das formas mais importantes de quem programa em FP evitar laços imperativos e reatribuição, transferindo os detalhes de implementação para a linguagem e o engine. Quando usada corretamente, recursão é poderosamente declarativa para problemas complexos.

Tristemente, a recursão recebe muito menos atenção do que deveria, especialmente em JS, em grande parte por causa de limitações de performance (velocidade e memória) muito reais. Nosso objetivo neste capítulo é cavar mais fundo e encontrar razões práticas para que a recursão tenha papel de destaque no nosso FP.

## Definição

Recursão é quando uma função chama a si mesma, e essa chamada faz o mesmo, e esse ciclo continua até que uma condição de base seja satisfeita e o laço de chamadas se desenrole.

**Atenção:** se você não garantir que uma condição de base seja *eventualmente* satisfeita, a recursão vai rodar para sempre e travar ou congelar seu programa; acertar a condição de base é bem importante!

Mas... essa definição é confusa demais na forma escrita. Dá para melhorar. Considere esta função recursiva:

```js
function foo(x) {
    if (x < 5) return x;
    return foo( x / 2 );
}
```

Vamos visualizar o que acontece com essa função quando chamamos `foo( 16 )`:

<p align="center">
    <img src="images/fig13.png">
</p>

No passo 2, `x / 2` produz `8`, e esse valor é passado como argumento para uma chamada recursiva de `foo(..)`. No passo 3, a mesma coisa: `x / 2` produz `4`, e esse valor é passado como argumento para mais uma chamada de `foo(..)`. Até aí, espero que esteja bem direto.

Mas onde as pessoas costumam se embananar é no passo 4. Assim que satisfazemos a condição de base em que `x` (valor `4`) é `< 5`, não fazemos mais nenhuma chamada recursiva e apenas (na prática) executamos `return 4`. A linha pontilhada retornando `4` nessa figura simplifica o que acontece ali, então vamos destrinchar esse último passo e visualizá-lo como estes três subpassos:

<p align="center">
    <img src="images/fig14.png">
</p>

Depois que a condição de base é satisfeita, o valor retornado desce em cascata de volta por todas as chamadas de função atuais (e portanto pelos `return`s), até que o resultado final é `return`ado para fora.

Outra forma de visualizar essa recursão é considerar as chamadas de função na ordem em que acontecem (o que costuma ser chamado de pilha de chamadas):

<p align="center">
    <img src="images/fig19.png" width="30%">
</p>

Mais sobre a pilha de chamadas ainda neste capítulo.

Outro exemplo de recursão:

```js
function isPrime(num,divisor = 2){
    if (num < 2 || (num > 2 && num % divisor == 0)) {
        return false;
    }
    if (divisor <= Math.sqrt( num )) {
        return isPrime( num, divisor + 1 );
    }

    return true;
}
```

Essa verificação de primos basicamente tenta cada inteiro de `2` até a raiz quadrada do `num` em teste, para ver se algum deles divide o número de forma exata (`%` mod retornando `0`). Se algum dividir, não é primo. Caso contrário, tem que ser primo. O `divisor + 1` usa a recursão para percorrer cada valor possível de `divisor`.

Um dos exemplos mais famosos de recursão é o cálculo de um número de Fibonacci, em que a sequência é definida como:

```txt
fib( 0 ): 0
fib( 1 ): 1
fib( n ):
    fib( n - 2 ) + fib( n - 1 )
```

**Nota:** os primeiros números dessa sequência são: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ... Cada número é a soma dos dois números anteriores da sequência.

A definição de Fibonacci expressa diretamente em código:

```js
function fib(n) {
    if (n <= 1) return n;
    return fib( n - 2 ) + fib( n - 1 );
}
```

`fib(..)` chama a si mesma recursivamente duas vezes, o que costuma ser chamado de recursão binária. Falaremos mais sobre recursão binária adiante.

Vamos usar `fib(..)` de várias formas ao longo deste capítulo para ilustrar ideias sobre recursão, mas uma desvantagem dessa forma específica é que há um bocado de trabalho duplicado. `fib(n-1)` e `fib(n-2)` não compartilham nada do seu trabalho entre si, mas se sobrepõem quase completamente, por todo o espaço de inteiros até `0`.

Tocamos brevemente em memoização no [Capítulo 5, "Efeitos de performance"](ch5.md/#efeitos-de-desempenho). Aqui, a memoização permitiria que o `fib(..)` de qualquer número fosse calculado só uma vez, em vez de recalculado muitas vezes. Não vamos aprofundar esse tópico aqui, mas essa ressalva de performance é importante ter em mente com qualquer algoritmo, recursivo ou não.

### Recursão mútua

Quando uma função chama a si mesma, especificamente, isso é chamado de recursão direta. Foi o que vimos na seção anterior com `foo(..)`, `isPrime(..)` e `fib(..)`. Quando duas ou mais funções se chamam mutuamente num ciclo recursivo, isso é chamado de recursão mútua.

Estas duas funções são mutuamente recursivas:

```js
function isOdd(v) {
    if (v === 0) return false;
    return isEven( Math.abs( v ) - 1 );
}

function isEven(v) {
    if (v === 0) return true;
    return isOdd( Math.abs( v ) - 1 );
}
```

Sim, é um jeito bobo de calcular se um número é ímpar ou par. Mas ilustra a ideia de que certos algoritmos podem ser definidos em termos de recursão mútua.

Lembra do `fib(..)` binário recursivo da seção anterior? Poderíamos, em vez disso, tê-lo expressado com recursão mútua:

```js
function fib_(n) {
    if (n == 1) return 1;
    else return fib( n - 2 );
}

function fib(n) {
    if (n == 0) return 0;
    else return fib( n - 1 ) + fib_( n );
}
```

**Nota:** esta implementação mutuamente recursiva de `fib(..)` foi adaptada de uma pesquisa apresentada em ["Fibonacci Numbers Using Mutual Recursion"](https://www.researchgate.net/publication/246180510_Fibonacci_Numbers_Using_Mutual_Recursion).

Embora esses exemplos de recursão mútua sejam meio artificiais, há casos de uso mais complexos em que a recursão mútua pode ser muito útil. Contar o número de folhas numa estrutura de árvore é um exemplo; parsing por descida recursiva (de código-fonte, por um compilador) é outro.

### Por que recursão?

Agora que definimos e ilustramos recursão, vale examinar por que ela é útil.

A razão mais citada para a recursão combinar com o espírito da FP é que ela troca (boa parte do) rastreamento explícito de estado por estado implícito na pilha de chamadas. Normalmente, a recursão é mais útil quando o problema exige ramificação condicional e retrocesso, e gerenciar esse tipo de estado num ambiente puramente iterativo pode ser bem complicado; no mínimo, o código fica altamente imperativo e mais difícil de ler e verificar. Mas rastrear cada nível de ramificação como um escopo próprio na pilha de chamadas costuma limpar bastante a legibilidade do código.

Algoritmos iterativos simples podem ser expressos trivialmente como recursão:

```js
function sum(total,...nums) {
    for (let num of nums) {
        total = total + num;
    }

    return total;
}

// vs

function sum(num1,...nums) {
    if (nums.length == 0) return num1;
    return num1 + sum( ...nums );
}
```

Não é só que o laço `for` é eliminado em favor da pilha de chamadas: as somas parciais incrementais (o estado intermitente de `total`) são rastreadas implicitamente através dos `return`s da pilha de chamadas, em vez de reatribuir `total` a cada iteração. Quem programa em FP costuma preferir evitar reatribuição de variáveis locais quando dá para evitar.

Num algoritmo básico como esse tipo de somatório, a diferença é pequena e sutil. Mas quanto mais sofisticado o seu algoritmo, mais você provavelmente verá o retorno da recursão em vez do rastreamento imperativo de estado.

## Recursão declarativa

Matemáticos usam o símbolo **Σ** como um marcador para representar o somatório de uma lista de números. A razão principal é que fica mais trabalhoso (e menos legível!) quando estão lidando com fórmulas mais complexas e teriam que escrever o somatório à mão, tipo `1 + 3 + 5 + 7 + 9 + ..`. Usar a notação é matemática declarativa!

Recursão é declarativa para algoritmos no mesmo sentido em que **Σ** é declarativo para a matemática. A recursão expressa que existe uma solução para o problema, mas não exige necessariamente que quem lê o código entenda como essa solução funciona. Vamos considerar duas abordagens para achar o maior número par passado como argumento:

```js
function maxEven(...nums) {
    var maxNum = -Infinity;

    for (let num of nums) {
        if (num % 2 == 0 && num > maxNum) {
            maxNum = num;
        }
    }

    if (maxNum !== -Infinity) {
        return maxNum;
    }
}
```

Essa implementação não é particularmente intrincada, mas também não é nada óbvio quais são suas nuances. Quão evidente é que `maxEven()`, `maxEven(1)` e `maxEven(1,13)` retornam todos `undefined`? Fica claro de cara por que o `if` final é necessário?

Vamos considerar, em vez disso, uma abordagem recursiva, para comparar. Poderíamos anotar a recursão assim:

```txt
maxEven( nums ):
    maxEven( nums.0, maxEven( ...nums.1 ) )
```

Em outras palavras, podemos definir o maior par de uma lista de números como o maior par do primeiro número comparado ao maior par do resto dos números. Por exemplo:

```txt
maxEven( 1, 10, 3, 2 ):
    maxEven( 1, maxEven( 10, maxEven( 3, maxEven( 2 ) ) )
```

Para implementar essa definição recursiva em JS, uma abordagem é:

```js
function maxEven(num1,...restNums) {
    var maxRest = restNums.length > 0 ?
            maxEven( ...restNums ) :
            undefined;

    return (num1 % 2 != 0 || num1 < maxRest) ?
        maxRest :
        num1;
}
```

Então que vantagens essa abordagem tem?

Primeiro, a assinatura é um pouco diferente de antes. Eu destaquei `num1` de propósito como nome do primeiro argumento, juntando o resto dos argumentos em `restNums`. Mas por quê? A gente poderia simplesmente ter juntado todos num único array `nums` e depois referenciado `nums[0]`.

Essa assinatura de função é uma dica intencional da definição recursiva. Ela se lê assim:

```txt
maxEven( num1, ...restNums ):
    maxEven( num1, maxEven( ...restNums ) )
```

Você percebe a simetria entre a assinatura e a definição recursiva?

Quando conseguimos deixar a definição recursiva mais evidente já na assinatura da função, melhoramos a declaratividade dela. E se depois conseguimos espelhar a definição recursiva da assinatura no corpo da função, fica ainda melhor.

Mas eu diria que a melhora mais óbvia é que a distração do `for` imperativo some. Toda a lógica de laço fica abstraída na pilha de chamadas recursiva, então esse monte de coisa não polui o código. Aí ficamos livres para focar na lógica de achar um maior par comparando dois números por vez -- que é a parte importante, afinal!

Mentalmente, o que acontece é parecido com quando um matemático usa um somatório **Σ** numa equação maior. Estamos dizendo: "o maior par do resto da lista é calculado por `maxEven(...restNums)`, então vamos simplesmente assumir essa parte e seguir em frente".

Além disso, reforçamos essa noção com a guarda `restNums.length > 0`, porque, se não há mais números a considerar, o resultado natural é que `maxRest` teria que ser `undefined`. Não precisamos dedicar atenção mental extra a essa parte do raciocínio. Essa condição de base (não há mais números a considerar) fica claramente evidente.

Em seguida, voltamos a atenção para comparar `num1` com `maxRest` -- a lógica principal do algoritmo é determinar qual de dois números, se algum, é o maior par. Se `num1` não é par (`num1 % 2 != 0`), ou se é menor que `maxRest`, então `maxRest` *tem* que ser `return`ado, mesmo que seja `undefined`. Caso contrário, `num1` é a resposta.

O que estou defendendo é que esse raciocínio, ao ler uma implementação, é mais direto, com menos nuances ou ruído para nos distrair, do que a abordagem imperativa; é **mais declarativo** do que a versão com laço `for` e `-Infinity`.

**Dica:** vale apontar que outra forma (provavelmente melhor!) de modelar isso, além de iteração manual ou recursão, seria com operações em lista (veja o [Capítulo 9](ch9.md)), usando um `filter(..)` para incluir só os pares e depois um `reduce(..)` para achar o máximo. Usamos esse exemplo apenas para ilustrar a natureza mais declarativa da recursão em relação à iteração manual.

### Recursão em árvore binária

Aqui vai outro exemplo de recursão: calcular a profundidade de uma árvore binária. Na verdade, quase toda operação que você fizer com árvores é implementada mais facilmente com recursão, porque rastrear a pilha manualmente para cima e para baixo é altamente imperativo e propenso a erro.

A profundidade de uma árvore binária é o caminho mais longo para baixo (à esquerda ou à direita) pelos nós da árvore. Outra forma de definir isso é recursivamente -- a profundidade de uma árvore em qualquer nó é 1 (o nó atual) mais a maior das profundidades das subárvores esquerda ou direita:

```txt
depth( node ):
    1 + max( depth( node.left ), depth( node.right ) )
```

Traduzindo isso diretamente para uma função binária recursiva:

```js
function depth(node) {
    if (node) {
        let depthLeft = depth( node.left );
        let depthRight = depth( node.right );
        return 1 + max( depthLeft, depthRight );
    }

    return 0;
}
```

Não vou listar a forma imperativa desse algoritmo, mas confie em mim: é bem mais bagunçada. Essa abordagem recursiva é agradavelmente e graciosamente declarativa. Ela segue a definição recursiva do algoritmo bem de perto, com pouquíssima distração.

Nem todo problema é recursivo de forma limpa. Isso não é nenhuma bala de prata que você deva tentar aplicar em tudo. Mas a recursão pode ser muito eficaz para evoluir a expressão de um problema de mais imperativa para mais declarativa.

## Pilha

Vamos revisitar a recursão `isOdd(..)`/`isEven(..)` de antes:

```js
function isOdd(v) {
    if (v === 0) return false;
    return isEven( Math.abs( v ) - 1 );
}

function isEven(v) {
    if (v === 0) return true;
    return isOdd( Math.abs( v ) - 1 );
}
```

Na maioria dos navegadores, se você tentar isso, vai receber um erro:

```js
isOdd( 33333 );         // RangeError: Maximum call stack size exceeded
```

O que está acontecendo com esse erro? O engine lança esse erro porque está tentando proteger seu programa de esgotar a memória do sistema. Para explicar isso, precisamos dar uma espiada por baixo do capô no que acontece no engine JS quando ocorrem chamadas de função.

Cada chamada de função reserva um pequeno bloco de memória chamado quadro de pilha (stack frame). O quadro de pilha guarda certas informações importantes sobre o estado atual do processamento das instruções numa função, incluindo os valores de quaisquer variáveis. A razão de essa informação precisar ficar na memória (num quadro de pilha) é que a função pode chamar outra função, o que pausa a função atual. Quando a outra função termina, o engine precisa retomar exatamente o estado de quando ela foi pausada.

Quando a segunda chamada de função começa, ela também precisa de um quadro de pilha, o que leva a contagem a 2. Se essa função chamar outra, precisamos de um terceiro quadro. E assim por diante. A palavra "pilha" remete à noção de que, a cada vez que uma função é chamada pela anterior, o próximo quadro é *empilhado* por cima. Quando uma chamada de função termina, seu quadro é desempilhado.

Considere este programa:

```js
function foo() {
    var z = "foo!";
}

function bar() {
    var y = "bar!";
    foo();
}

function baz() {
    var x = "baz!";
    bar();
}

baz();
```

Visualizando os quadros de pilha desse programa passo a passo:

<p align="center">
    <img src="images/fig15.png" width="80%">
</p>

**Nota:** se essas funções não se chamassem, mas fossem apenas chamadas em sequência -- tipo `baz(); bar(); foo();`, em que cada uma termina antes da próxima começar --, os quadros não se empilhariam; cada chamada de função termina e remove seu quadro da pilha antes que o próximo seja adicionado.

Certo, então um pouquinho de memória é necessário para cada chamada de função. Nada demais nas condições normais de um programa, certo? Mas vira um problemão assim que você introduz recursão. Embora você quase certamente nunca empilhe manualmente milhares (ou mesmo centenas!) de chamadas de funções diferentes numa pilha de chamadas, você verá facilmente dezenas de milhares ou mais de chamadas recursivas se empilhando.

O par `isOdd(..)`/`isEven(..)` lança um `RangeError` porque o engine intervém num limite arbitrário quando acha que a pilha de chamadas cresceu demais e deve ser parada. Esse limite provavelmente não se baseia em níveis reais de memória chegando a zero, mas numa previsão do engine de que, se esse tipo de programa ficasse rodando, o uso de memória dispararia. É impossível saber ou provar que um programa vai parar em algum momento, então o engine tem que fazer um chute informado.

Esse limite depende da implementação. A especificação não diz absolutamente nada sobre isso, então não é *obrigatório*. Mas praticamente todos os engines JS têm um limite, porque não ter limite criaria um dispositivo instável e suscetível a código mal escrito ou malicioso. Cada engine, em cada ambiente de dispositivo diferente, vai impor seus próprios limites, então não há como prever ou garantir até onde podemos subir na pilha de chamadas.

O que esse limite significa para nós, como desenvolvedores, é que existe uma limitação prática na utilidade da recursão para resolver problemas com conjuntos de dados de tamanho não trivial. Na verdade, acho que esse tipo de limitação pode ser a maior razão isolada de a recursão ser um cidadão de segunda classe na caixa de ferramentas do desenvolvedor. Lamentavelmente, a recursão é um pensamento posterior, não uma técnica principal.

### Chamadas de cauda

A recursão é muito anterior ao JS, e essas limitações de memória também. Lá nos anos 1960, desenvolvedores queriam usar recursão e esbarravam em limites duros de memória dos seus computadores poderosos, que eram bem menores do que a que temos nos nossos relógios hoje.

Felizmente, naqueles primeiros tempos foi feita uma observação poderosa que ainda hoje dá esperança. A técnica se chama *chamadas de cauda*.

A ideia é que, se uma chamada da função `baz()` para a função `bar()` acontece bem no final da execução de `baz()` -- o que chamamos de chamada de cauda --, o quadro de pilha de `baz()` não é mais necessário. Isso significa que a memória pode ser recuperada ou, melhor ainda, simplesmente reutilizada para lidar com a execução de `bar()`. Visualizando:

<p align="center">
    <img src="images/fig16.png" width="80%">
</p>

Chamadas de cauda não têm relação direta com recursão, a rigor; essa noção vale para qualquer chamada de função. Mas suas pilhas de chamadas manuais e não recursivas dificilmente passam de uns 10 níveis de profundidade na maioria dos casos, então a chance de chamadas de cauda afetarem o consumo de memória do seu programa é bem baixa.

Chamadas de cauda brilham mesmo é no caso da recursão, porque significam que uma pilha recursiva poderia rodar "para sempre", e a única preocupação de performance seria a computação, não limitações fixas de memória. Recursão com chamadas de cauda pode rodar com uso de memória fixo em `O(1)`.

Esse tipo de técnica costuma ser chamado de Otimização de Chamadas de Cauda (TCO), mas é importante distinguir a capacidade de detectar uma chamada de cauda para rodar em espaço fixo de memória das técnicas que otimizam essa abordagem. Tecnicamente, as chamadas de cauda em si não são uma otimização de performance como a maioria das pessoas pensa, já que podem até rodar mais devagar que chamadas normais. TCO é sobre otimizar chamadas de cauda para rodarem com mais eficiência.

### Chamadas de cauda próprias (PTC)

O JavaScript nunca exigiu (nem proibiu) chamadas de cauda, até o ES6. O ES6 manda reconhecer chamadas de cauda de uma forma específica, chamada Proper Tail Calls (PTC), e garante que código na forma PTC vai rodar sem crescimento ilimitado da memória de pilha. Na prática, isso significa que não devemos receber `RangeError`s se seguirmos o PTC.

Primeiro, PTC em JavaScript exige modo estrito. Você já deveria estar usando modo estrito, mas, se não está, aqui vai mais uma razão para já estar usando modo estrito. Eu já mencionei que você já deveria estar usando modo estrito!?

Segundo, uma chamada de cauda *própria* se parece com isto:

```js
return foo( .. );
```

Em outras palavras, a chamada de função é a última coisa a executar na função que a contém, e qualquer valor que ela retorne é explicitamente `return`ado. Assim, o JS tem garantia absoluta de que o quadro de pilha atual não será mais necessário.

Estas *não são* PTC:

```js
foo();
return;

// or

var x = foo( .. );
return x;

// or

return 1 + foo( .. );
```

**Nota:** um engine JS, ou um transpilador esperto, *poderia* fazer alguma reorganização de código para tratar `var x = foo(); return x;` efetivamente como `return foo();`, o que então o tornaria elegível para PTC. Mas isso não é exigido pela especificação.

A parte `1 +` é definitivamente processada *depois* que `foo(..)` termina, então o quadro de pilha tem que continuar existindo.

Porém, isto *é* PTC:

```js
return x ? foo( .. ) : bar( .. );
```

Depois que a condição `x` é calculada, ou `foo(..)` ou `bar(..)` vai rodar, e, em qualquer caso, o valor de retorno sempre será `return`ado de volta. Essa é a forma PTC.

Recursão binária (ou múltipla) -- como mostrado antes, duas (ou mais!) chamadas recursivas feitas em cada nível -- nunca pode ser totalmente PTC como está, porque toda a recursão teria que estar em posição de chamada de cauda para evitar o crescimento da pilha; no máximo, só uma chamada recursiva pode aparecer em posição PTC.

Antes, mostramos um exemplo de refatoração de recursão binária para recursão mútua. Pode ser possível alcançar PTC a partir de um algoritmo com recursão múltipla dividindo cada uma em chamadas de função separadas, em que cada qual é expressa respectivamente em forma PTC. Porém, esse tipo de refatoração intrincada depende muito do cenário e está além do escopo que conseguimos cobrir neste texto.

## Reorganizando a recursão

Se você quer usar recursão, mas seu conjunto de problemas pode crescer o suficiente para, no fim, ultrapassar o limite de pilha do engine JS, vai precisar reorganizar suas chamadas recursivas para aproveitar o PTC (ou evitar chamadas aninhadas por completo). Existem várias estratégias de refatoração que ajudam, mas é claro que há trade-offs a considerar.

Como aviso, tenha sempre em mente que a legibilidade do código é nosso objetivo mais importante de todos. Se a recursão, junto com alguma combinação das estratégias aqui descritas, resultar em código mais difícil de ler/entender, **não use recursão**; encontre outra abordagem mais legível.

### Substituindo a pilha

O principal problema da recursão é o uso de memória: manter os quadros de pilha para rastrear o estado de uma chamada de função enquanto ela despacha para a próxima iteração da chamada recursiva. Se conseguirmos descobrir como reorganizar nosso uso da recursão para que o quadro de pilha não precise ser mantido, então podemos expressar a recursão com PTC e aproveitar o tratamento otimizado de chamadas de cauda do engine JS.

Vamos relembrar o exemplo de somatório de antes:

```js
function sum(num1,...nums) {
    if (nums.length == 0) return num1;
    return num1 + sum( ...nums );
}
```

Isso não está em forma PTC porque, depois que a chamada recursiva a `sum(...nums)` termina, a variável `total` é somada àquele resultado. Então o quadro de pilha tem que ser preservado para acompanhar o resultado parcial `total` enquanto o resto da recursão prossegue.

O ponto-chave para essa estratégia de refatoração é que podemos remover nossa dependência da pilha fazendo a soma *agora* em vez de *depois*, e então passando adiante esse resultado parcial como argumento para a chamada recursiva. Em outras palavras, em vez de manter `total` no quadro de pilha da função atual, empurre-o para o quadro de pilha da próxima chamada recursiva; isso libera o quadro atual para ser removido/reutilizado.

Para começar, poderíamos alterar a assinatura da nossa função `sum(..)` para ter um novo primeiro parâmetro como o resultado parcial:

```js
function sum(result,num1,...nums) {
    // ..
}
```

Agora, devemos pré-calcular a soma de `result` e `num1`, e passar isso adiante:

```js
"use strict";

function sum(result,num1,...nums) {
    result = result + num1;
    if (nums.length == 0) return result;
    return sum( result, ...nums );
}
```

Agora nossa `sum(..)` está em forma PTC! Eba!

Mas o lado ruim é que agora alteramos a assinatura da função, o que deixa seu uso mais estranho. Quem chama tem que passar `0` como primeiro argumento, antes do resto dos números que quer somar:

```js
sum( /*initialResult=*/0, 3, 1, 17, 94, 8 );        // 123
```

Isso é lamentável.

Normalmente, as pessoas resolvem isso dando outro nome à função recursiva de assinatura estranha e depois definindo uma função de interface que esconde a estranheza:

```js
"use strict";

function sumRec(result,num1,...nums) {
    result = result + num1;
    if (nums.length == 0) return result;
    return sumRec( result, ...nums );
}

function sum(...nums) {
    return sumRec( /*initialResult=*/0, ...nums );
}

sum( 3, 1, 17, 94, 8 );                             // 123
```

Melhor. Ainda é lamentável que agora tenhamos criado múltiplas funções em vez de só uma. Às vezes você verá desenvolvedores "escondendo" a função recursiva como função interna, assim:

```js
"use strict";

function sum(...nums) {
    return sumRec( /*initialResult=*/0, ...nums );

    function sumRec(result,num1,...nums) {
        result = result + num1;
        if (nums.length == 0) return result;
        return sumRec( result, ...nums );
    }
}

sum( 3, 1, 17, 94, 8 );                             // 123
```

O lado ruim aqui é que vamos recriar aquela função interna `sumRec(..)` a cada vez que a `sum(..)` externa for chamada. Então podemos voltar a tê-las como funções lado a lado, mas esconder as duas dentro de uma IIFE e expor só a que queremos:

```js
"use strict";

var sum = (function IIFE(){

    return function sum(...nums) {
        return sumRec( /*initialResult=*/0, ...nums );
    }

    function sumRec(result,num1,...nums) {
        result = result + num1;
        if (nums.length == 0) return result;
        return sumRec( result, ...nums );
    }

})();

sum( 3, 1, 17, 94, 8 );                             // 123
```

Certo, temos PTC e temos uma assinatura limpinha para nossa `sum(..)` que não exige que quem chama saiba dos nossos detalhes de implementação. Eba!

Mas... uau, nossa função recursiva simples agora tem muito mais ruído. A legibilidade com certeza piorou. Isso é no mínimo lamentável. Às vezes, é o melhor que dá para fazer.

Felizmente, em alguns outros casos, como este, existe um jeito melhor. Vamos voltar para esta versão:

```js
"use strict";

function sum(result,num1,...nums) {
    result = result + num1;
    if (nums.length == 0) return result;
    return sum( result, ...nums );
}

sum( /*initialResult=*/0, 3, 1, 17, 94, 8 );        // 123
```

O que você pode observar é que `result` é um número igual a `num1`, o que significa que podemos sempre tratar o primeiro número da nossa lista como nosso total corrente; isso inclui até a primeira chamada. Só precisamos renomear esses parâmetros para deixar isso claro:

```js
"use strict";

function sum(num1,num2,...nums) {
    num1 = num1 + num2;
    if (nums.length == 0) return num1;
    return sum( num1, ...nums );
}

sum( 3, 1, 17, 94, 8 );                             // 123
```

Ótimo. Bem melhor, né!? Acho que esse padrão alcança um bom equilíbrio entre declarativo/razoável e performático.

Vamos tentar refatorar com PTC mais uma vez, revisitando nossa `maxEven(..)` de antes (no momento, não PTC). Vamos observar que, de forma parecida com manter a soma como primeiro argumento, podemos ir estreitando a lista de números um de cada vez, mantendo o primeiro argumento como o maior par encontrado até agora.

Para clareza, a estratégia do algoritmo (parecida com o que discutimos antes) que poderíamos usar:

1. Comece comparando os dois primeiros números, `num1` e `num2`.
2. `num1` é par, e `num1` é maior que `num2`? Se sim, mantenha `num1`.
3. Se `num2` for par, mantenha-o (guarde em `num1`).
4. Caso contrário, caia para `undefined` (guarde em `num1`).
5. Se houver mais `nums` a considerar, compare-os recursivamente com `num1`.
6. Por fim, retorne o valor que sobrar em `num1`.

Nosso código pode seguir esses passos quase exatamente:

```js
"use strict";

function maxEven(num1,num2,...nums) {
    num1 =
        (num1 % 2 == 0 && !(maxEven( num2 ) > num1)) ?
            num1 :
            (num2 % 2 == 0 ? num2 : undefined);

    return nums.length == 0 ?
        num1 :
        maxEven( num1, ...nums )
}
```

**Nota:** a primeira chamada de `maxEven(..)` não está em posição PTC, mas, como só passa `num2`, ela só recursa naquele único nível e retorna logo de volta; é só um truque para evitar repetir a lógica do `%`. Sendo assim, essa chamada não aumenta o crescimento da pilha recursiva, nem mais do que se fosse para uma função totalmente diferente. A segunda chamada de `maxEven(..)` é a chamada recursiva legítima e está de fato em posição PTC, o que significa que nossa pilha não vai crescer conforme a recursão avança.

Vale repetir que este exemplo serve apenas para ilustrar a abordagem de mover a recursão para a forma PTC a fim de otimizar o uso da pilha (memória). A forma mais direta de expressar um algoritmo de maior par talvez seja mesmo filtrar a lista `nums` para os pares primeiro e depois fazer um bubbling de máximo ou até um sort.

Admitidamente, refatorar recursão para PTC é um pouco intrusivo na forma declarativa simples, mas ainda dá conta do recado razoavelmente. Infelizmente, alguns tipos de recursão não funcionam bem nem com uma função de interface, então vamos precisar de estratégias diferentes.

### Estilo de passagem de continuação (CPS)

Em JavaScript, a palavra *continuação* costuma designar uma função callback que especifica o(s) próximo(s) passo(s) a executar depois que certa função termina seu trabalho. Organizar o código de forma que cada função receba outra função para executar no final é chamado de Estilo de Passagem de Continuação (CPS).

Algumas formas de recursão não podem, na prática, ser refatoradas para PTC puro, especialmente a recursão múltipla. Lembre da função `fib(..)` de antes e até da forma com recursão mútua que derivamos. Nos dois casos há múltiplas chamadas recursivas, o que efetivamente anula as otimizações de memória do PTC.

Porém, você pode fazer a primeira chamada recursiva e envolver as chamadas recursivas seguintes numa função de continuação para passar para aquela primeira chamada. Mesmo que isso signifique que, no fim, muitas mais funções precisarão ser executadas na pilha, desde que todas elas, continuações incluídas, estejam em forma PTC, o uso de memória da pilha não vai crescer sem limite.

Poderíamos fazer isso com `fib(..)`:

```js
"use strict";

function fib(n,cont = identity) {
    if (n <= 1) return cont( n );
    return fib(
        n - 2,
        n2 => fib(
            n - 1,
            n1 => cont( n2 + n1 )
        )
    );
}
```

Preste muita atenção no que acontece aqui. Primeiro, definimos a função de continuação `cont(..)` com valor padrão sendo nosso [`identity(..)` do Capítulo 3](ch3.md/#um-a-um); lembre que ela simplesmente retorna o que quer que seja passado a ela.

Além disso, não uma, mas duas funções de continuação entram na mistura. A primeira recebe o argumento `n2`, que no fim recebe o cálculo do valor de `fib(n-2)`. A continuação interna seguinte recebe o argumento `n1`, que no fim é o valor de `fib(n-1)`. Quando os dois valores, `n2` e `n1`, são conhecidos, eles podem ser somados (`n2 + n1`), e esse valor é passado para o próximo passo de continuação `cont(..)`.

Talvez isso ajude a organizar mentalmente o que está acontecendo: assim como na discussão anterior, em que passávamos resultados parciais adiante em vez de retorná-los depois da pilha recursiva, fazemos o mesmo aqui, mas cada passo fica envolto numa continuação, que adia seu cálculo. Esse truque nos permite executar múltiplos passos em que cada um está em forma PTC.

Em linguagens estáticas, o CPS costuma ser uma oportunidade para chamadas de cauda que o compilador consegue identificar automaticamente e para as quais consegue reorganizar o código recursivo, a fim de aproveitá-las. Infelizmente, isso não se aplica muito bem à natureza do JS.

Em JavaScript, você provavelmente vai precisar escrever a forma CPS na mão. Ela é mais desengonçada, sem dúvida; a forma declarativa parecida com notação com certeza ficou ofuscada. Mas, no geral, essa forma ainda é mais declarativa que a implementação imperativa com laço `for`.

**Atenção:** uma ressalva importante é que, no CPS, criar as funções de continuação internas extras ainda consome memória, mas de um tipo diferente. Em vez de empilhar quadros de pilha, as closures apenas consomem memória livre (normalmente, do heap). Os engines não parecem aplicar os limites de `RangeError` nesses casos, mas isso não significa que seu uso de memória seja fixo em escala.

### Trampolins

Enquanto o CPS cria continuações e as passa adiante, outra técnica para aliviar a pressão de memória se chama trampolins. Nesse estilo de código, continuações parecidas com as do CPS são criadas, mas, em vez de passadas, são retornadas superficialmente.

Em vez de funções chamando funções, a pilha nunca passa da profundidade um, porque cada função apenas retorna a próxima função que deveria ser chamada. Um laço simplesmente continua executando cada função retornada até não haver mais funções para rodar.

Uma vantagem dos trampolins é que você não fica limitado a ambientes que suportam PTC; outra é que cada chamada de função é normal, não otimizada por PTC, então pode rodar mais rápido.

Vamos esboçar um utilitário `trampoline(..)`:

```js
function trampoline(fn) {
    return function trampolined(...args) {
        var result = fn( ...args );

        while (typeof result == "function") {
            result = result();
        }

        return result;
    };
}
```

Enquanto uma função for retornada, o laço continua, executando essa função, capturando seu retorno e checando seu tipo. Quando volta algo que não é função, o trampolim assume que a chamada de funções terminou e simplesmente devolve o valor.

Como cada continuação precisa retornar outra continuação, vamos precisar usar o truque anterior de passar adiante o resultado parcial como argumento. Veja como poderíamos usar esse utilitário com nosso exemplo anterior de somatório de uma lista de números:

```js
var sum = trampoline(
    function sum(num1,num2,...nums) {
        num1 = num1 + num2;
        if (nums.length == 0) return num1;
        return () => sum( num1, ...nums );
    }
);

var xs = [];
for (let i=0; i<20000; i++) {
    xs.push( i );
}

sum( ...xs );                   // 199990000
```

O lado ruim é que um trampolim exige que você envolva sua função recursiva na função condutora do trampolim; além disso, assim como no CPS, closures são criadas para cada continuação. Porém, diferente do CPS, cada função de continuação retornada roda e termina na hora, então o engine não precisa acumular uma quantidade crescente de memória de closures enquanto a profundidade da pilha de chamadas do problema é esgotada.

Além da performance de execução e de memória, a vantagem dos trampolins sobre o CPS é que eles são menos intrusivos na forma declarativa de recursão, no sentido de que você não precisa mudar a assinatura da função para receber um argumento de função de continuação. Trampolins não são ideais, mas podem ser eficazes no seu malabarismo entre código imperativo com laços e recursão declarativa.

## Resumo

Recursão é quando uma função chama a si mesma recursivamente. Heh. Uma definição recursiva de recursão. Sacou!?

Recursão direta é uma função que faz pelo menos uma chamada a si mesma e continua despachando para si até satisfazer uma condição de base. Recursão múltipla (como a recursão binária) é quando uma função chama a si mesma várias vezes. Recursão mútua é quando duas ou mais funções fazem um laço recursivo chamando umas às outras *mutuamente*.

O lado bom da recursão é que ela é mais declarativa e, portanto, costuma ser mais legível. O lado ruim normalmente é a performance, mas mais ainda as restrições de memória do que a velocidade de execução.

Chamadas de cauda aliviam a pressão de memória reutilizando/descartando quadros de pilha. O JavaScript exige modo estrito e chamadas de cauda próprias (PTC) para aproveitar essa "otimização". Existem várias técnicas que podemos misturar e combinar para refatorar uma função recursiva não PTC para a forma PTC, ou pelo menos evitar as restrições de memória achatando a pilha.

Lembre-se: a recursão deve ser usada para deixar o código mais legível. Se você usar mal ou abusar da recursão, a legibilidade vai acabar pior que a da forma imperativa. Não faça isso!
