# Duodécimo Aprendizagem de Máquina

## Tabela de conteúdo:

1. [[Home | Casa]]

1. [[Como utilizar o conjunto de dados CIFAR-10| cifar10Howto]]

1. [[O algoritmo nearest neighbourg (vizinho mais próximo)| nnNeighbourg]]


## Introdução


Aprendizagem de máquina, também chamada de aprendizagem automática, de acordo com Arthur Samuel em 1959, dota "computadores com a habilidade de aprender sem terem sido específicamente programados." [[[1]]](https://en.wikipedia.org/wiki/Machine_learning)

Andrew NG parece preferir dizer sem terem sido **aparentemente** específicmante programamdos. [[[2]]]
(https://pt.coursera.org/learn/machine-learning), [[[3]]](http://www.andrewng.org/)

## Classificando objetos

Olhe por exemplo uma criança pequena. Alguém aponta um objeto para ela e diz algo como: "Olhe, um au-au!", ou então, - "Alí, um carro!", e assim por diante. Algum tempo depois, a criança começa a mencionar o nome dos objetos quando os vê. A criança aprendeu o nome dos objetos e é capaz de classificá-los com sucesso até certo ponto.

Alguns aspectos do processo de aprendizagem podem ser destacados:

+ Alguém apenas precisa mostrar e rotular (informar o nome) do objeto.
+ Não é necessário ensinar quais as características que do objeto que devem ser usadas na classificação, funciona mesmo assim (carros possuem rodas, cachorros possuem olhos e boca, ...).
+ A crainça consegue com relativo sucesso classificar objetos diferentes da mesma classe (várias marcas e modelos de carro, com tamanho, forma e cores diferentes, ainda são reconhecidos como carro, cachorros diferentes, de raça, de aparência diferente, ainda são reconhecidos como cachorros).

## Podem computadores classificar objetos a partir de imagens?

Código de computador são conjuntos de instruções. As instruções são claras e simples, são operações matemáticas aplicadas a dados numéricos, como por exemplo: The instructions are very strict, they are operations applyed on numerical data, like, - "add those and put it there", - "compare those and decide what to do based on the result", - "repeat this operations until ...", and so on. It is an easy task to teach to a child how to recocnize a car, one just points and label. But maybe it is not so easy to teach a computer to do the same thing expressing specific computer language instructions. This will be discussed in a more profound way further in our classes. One can try to express properties of a car components that can leads to its correct recognition, like, it must have whells, a shape of some form ... just thinking about it will show how hard this task is. Maybe we can say we know to recognize a car, but, we don't know how we do it. Some outbreak brain functioning theories states that our brains have speciallized areas to proccess stuff, and several of this areas are out of the concient parts of our brains. So, we can do it (by receiving in our sentient part of the brain results of processings done in our brain inconcient), but we don't know how we do it.

Computer scientists have try to take several approaches to perform object recognition, in the most general field of artificial intelligence. There has been some success in characteristics segmentation, but with poor generalization effects. There is where automatic learning has recently deserving special efforts, and has given some promising results. We will see that a recognition algorithm does it works by automatically selecting some characteristics, but, as they evolve, we have no idea what characteristics it is selecting. Usually, a huge amount, and also, a huge blend of them, not necessarily something as evident as wheels, corners and wiind shields.

