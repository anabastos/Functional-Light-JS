# Functional-Light JavaScript

<a href="https://leanpub.com/fljs"><img src="images/marketing/front-cover-small.png" width="20%"></a>

[![Comprar na Leanpub](https://img.shields.io/badge/Buy-Leanpub-yellow.svg)](https://leanpub.com/fljs) [![Comprar na Amazon](https://img.shields.io/badge/Buy-Amazon-yellow.svg)](http://amazon.fljsbook.com)

## Índice

* [Preâmbulo]foreword.md/#preâmbulo
* [Prefácio](preface.md/#prefácio)
* [Capítulo 1: Por que Programação Funcional?]ch1.md/#capítulo-1-por-que-programação-funcional
    * [Visão geral]ch1.md/#de-relance
    * [Confiança]ch1.md/#confiança
    * [Comunicação]ch1.md/#comunicação
    * [Legibilidade]ch1.md/#legibilidade
    * [Perspectiva]ch1.md/#perspectiva
    * [Como encontrar equilíbrio]ch1.md/#como-encontrar-equilíbrio
    * [Recursos]ch1.md/#recursos
* [Capítulo 2: A natureza das funções]ch2.md/#capítulo-2-a-natureza-das-funções
    * [O que é uma função?]ch2.md/#o-que-é-uma-função
    * [Entrada de função]ch2.md/#entrada-de-função
    * [Argumentos nomeados]ch2.md/#argumentos-nomeados
    * [Saída de função]ch2.md/#saída-de-função
    * [Funções de funções]ch2.md/#funções-de-funções
    * [Sintaxe]ch2.md/#sintaxe
    * [O que é `this`?]ch2.md/#o-que-é-this
* [Capítulo 3: Gerenciando entradas de função]ch3.md/#capítulo-3-lidando-com-entradas-de-funções
    * [Um por todos]ch3.md/#todos-por-um
    * [Adaptando argumentos a parâmetros]ch3.md/#adaptando-argumentos-a-parâmetros
    * [Um pouco agora, um pouco depois]ch3.md/#alguns-agora-outros-depois
    * [Um de cada vez]ch3.md/#um-de-cada-vez
    * [A ordem importa]ch3.md/#a-ordem-importa
    * [Sem pontos]ch3.md/#sem-pontos
* [Capítulo 4: Compondo funções]ch4.md/#capítulo-4-compondo-funções
    * [Saída para entrada]ch4.md/#saída-para-entrada
    * [Composição geral]ch4.md/#composição-geral
    * [Composição reordenada]ch4.md/#composição-reordenada
    * [Abstração]ch4.md/#abstração
    * [Revisitando os pontos]ch4.md/#revisitando-os-pontos
* [Capítulo 5: Reduzindo efeitos colaterais]ch5.md/#capítulo-5-reduzindo-efeitos-colaterais
    * [Efeitos do lado de fora, por favor]ch5.md/#efeitos-colaterais-por-favor
    * [Uma vez basta, obrigado]ch5.md/#uma-vez-é-suficiente-obrigado
    * [Pura felicidade]ch5.md/#felicidade-pura
    * [Está lá ou não está]ch5.md/#transparência-ou-não
    * [Purificando]ch5.md/#purificando
* [Capítulo 6: Imutabilidade de valores]ch6.md/#capítulo-6-imutabilidade-de-valores
    * [Imutabilidade de primitivos]ch6.md/#imutabilidade-dos-primitivos
    * [De valor a valor]ch6.md/#de-valor-para-valor
    * [Reatribuição]ch6.md/#reatribuição
    * [Desempenho]ch6.md/#desempenho
    * [Tratamento]ch6.md/#tratamento
* [Capítulo 7: Closure vs. objeto]ch7.md/#capítulo-7-closure-vs-objeto
    * [Na mesma página]ch7.md/#falando-a-mesma-língua
    * [Parecidos]ch7.md/#parecidos
    * [Dois caminhos se separaram numa floresta...]ch7.md/#dois-caminhos-se-separaram-numa-floresta
* [Capítulo 8: Recursão]ch8.md/#capítulo-8-recursão
    * [Definição]ch8.md/#definição
    * [Recursão declarativa]ch8.md/#recursão-declarativa
    * [Pilha]ch8.md/#pilha
    * [Reorganizando a recursão]ch8.md/#reorganizando-a-recursão
* [Capítulo 9: Operações em lista]ch9.md/#capítulo-9-operações-em-lista
    * [Processamento de listas fora da FP]ch9.md/#processamento-de-listas-não-fp
    * [Map]ch9.md/#mapeamento
    * [Filter]ch9.md/#filtragem
    * [Reduce]ch9.md/#redução
    * [Operações avançadas em listas]ch9.md/#operações-em-lista-avançadas
    * [Método vs. função avulsa]ch9.md/#método-vs-utilitário-independente
    * [Procurando listas]ch9.md/#procurando-listas
    * [Fusão]ch9.md/#fusão
    * [Além das listas]ch9.md/#além-das-listas
* [Capítulo 10: Assincronia funcional]ch10.md/#capítulo-10-async-funcional
    * [Tempo como estado]ch10.md/#tempo-como-estado
    * [Eager vs. lazy]ch10.md/#eager-vs-lazy
    * [FP reativa]ch10.md/#fp-reativa
* [Capítulo 11: Juntando tudo]ch11.md/#capítulo-11-juntando-tudo
    * [Preparação]ch11.md/#configuração
    * [Eventos de ações]ch11.md/#eventos-de-ações
    * [Interface do ticker de ações]ch11.md/#ui-do-ticker-de-ações
* [Apêndice A: Transduzindo]apA.md/#apêndice-a-transduzindo
    * [Por quê, primeiro]apA.md/#por-quê-primeiro
    * [Como, em seguida]apA.md/#como-agora
    * [O quê, por fim]apA.md/#o-quê-por-fim
* [Apêndice B: A humilde mônada]apB.md/#apêndice-b-a-humilde-mônada
    * [Tipo]apB.md/#tipo
    * [Interface frouxa]apB.md/#interface-frouxa
    * [Só uma mônada]apB.md/#apenas-uma-mônada
    * [Maybe]apB.md/#maybe
    * [Humilde]apB.md/#humilde
* [Apêndice C: Bibliotecas de FP]apC.md/#apêndice-c-bibliotecas-de-fp
    * [Coisas para investigar]apC.md/#coisas-para-investigar
    * [Ramda]apC.md/#ramda-0230
    * [Lodash/fp]apC.md/#lodashfp-4174
    * [Mori]apC.md/#mori-032
    * [Bônus: FPO]apC.md/#bônus-fpo
    * [Bônus #2: fasy]apC.md/#bônus-2-fasy
