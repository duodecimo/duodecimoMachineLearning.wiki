# Aprendizagem de Máquina

## Tabela de conteúdo:

1. [[Inicio | Inicio]]

1. [[Como utilizar o conjunto de dados CIFAR-10| cifar10Como]]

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

Código de computador são conjuntos de instruções. As instruções são estritas e simples, são operações matemáticas aplicadas a dados numéricos, como por exemplo - "some isto e armazene alí", - "compare estes e decida o que fazer baseado no resultado", - "repita estas operações até que ...", e assim por diante. Não é uma tarefa dificil ensinar uma criança a reconhecer um carro, é só apontar e dar o nome. Mas talvez não seja tão fácil ensinar um computador a fazer o mesmo através de instuções específicas de computador. Estes aspectos seráo aprofundados e discutidos na evolução deste texto. Mas por ora, podemos considerar a dificuldade que teríamos de expressar as propriedades (ou características) dos componentes de um carro que permitissem seu correto reconhecimento e classificação: Tem que ter esta côr, tem que ter esta forma, etc, e ao dizermos isto para alguém que nunca viu um carro, a pessoa chega a conclusão que um bezouro é um carro! Se apenas pensarmos sobre isso veremos que não é uma tarefa fácil. Porque talvez possamos dizer que somos capazes de reconhecer um carro, mas não sabemos bem descrever como o fazemos. Uma das razões pode ser especulada de algumas pesquisas de ponta sobe  o funcionamento do cérebro humano. Estas pesquisas afirmam que nossos cérebros não processam informações com uma única e linear série de operações, mas, ao invés disto, utiliza vária áreas de processamento separadas, algumas bem especializadas em fazer determinados tipos de operações, diferentes de outras. e mais, estas operações às vêzes ocorrem de forma concorrente, e ainda ocorrem tanto em áras concientes como em áras inconcientes de nosso cérebro. Como resultado disto, podemos estar concientemente tentando falar o nome do objeto que avistamos, e de repente, no meio deste pensamento surge do nada a palavra carro, sem termos conciência do que aconteceu para chegarmos a est conclusão. E tudo isto tão rápido, que sem refletir já estamos pensando em outra coisa. Podemos resumir em: Sabemos fazer, mas não sabemos como fazemos!

Cientistas da computação vê tentando várias abordagens para realizar reconhecimento de objetos, no campos mais geral da inteligência artifical. Houve algum sucesso nautilização de segmentação de um objeto em suas características (propriedades), mas com pouco efeito generalizado. É aí que o aprendizado automático tem recebido esfôrço de desenvolvimnto, e tem apresentado alguns resultados promissores. Vamos aprender que um algoritmo de reconhecimento realiza seu trabalho selecionando algumas características. Mas,à medida que evoluem, nós não temos idéia exata de quais são as características selecionadas. Provávelmente, um grande número, e também, uma grande combinação delas. Não nescessáriamente algo evidente como rodas, cantos e parabrisas.

## Separar para classificar

Imagine um gráfico cartesiano (em azul).
Imagine a ocorrência de dois grupos de valores, os pontos verdes e os vermelhos.
[[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation01.png|width=200px|height=200px|align=center|alt=clusters01]]

Então, você traça uma linha preta para separar os dois grupos de valores.
[[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation02.png|width=200px|height=200px|alt=clusters02]]

É preciso girar o sentido da linha separadora para uma posição mais adequada.
[[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation03.png|width=200px|height=200px|align=center|alt=clusters03]]

Você vê que apenas girar não é suficiente para a melhor seperação. Deslocar a linha separadora permite melhor resultado.
[[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation04.png|width=200px|height=200px|align=center|alt=clusters04]]

| Figura 1 | Figura 2 | Figura 3 | Figura 4 |
| :---:    | :---:    | :---:    | :---:    |
| [[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation01.png|width=200px|height=200px|align=center|alt=clusters01]]
 | [[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation02.png|width=200px|height=200px|alt=clusters02]] | [[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation03.png|width=200px|height=200px|align=center|alt=clusters03]] | [[https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/cartesianClustersSeparation04.png|width=200px|height=200px|align=center|alt=clusters04]] |
