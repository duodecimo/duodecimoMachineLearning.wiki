[[retornar ao inicio| Inicio]]


# O algoritmo do vizinho mais próximo


## Sobre o algoritmo do vizinho mais próximo


O algoritmo do vizinho mais próximo, chamado também de nn (nearest neighbourg, em inglês) vai ser o primeiro a ser apresentado. Vamos construir um programa destinado a classificar imagens. O nn não apresenta desempenho razoável para realizar classificação de imagens. Não quer dizer que seja inútil, na verdade, pode ter uso prático com bons resultados em outras atividades.
A vantagem de começar por ele é que as operações que ele realiza nos dados das imagens são de  baixa complexidade. Desta forma, o nn vai nos permitir introduzir código para obter os dados de imagens a partir de arquivos, e código capaz de operar nestas grandes quantidades de dados. É um primeiro passo para aprender a desenvolver algoritmos mais eficientes, como redes neurais convolucionais.

## Imagens digitais

Imagens são armazenadas em um computador como um conjunto de pixels. Uma das maneiras mais simples de armazenar imagens digitais coloridas utiliza a forma RGB (red, green e blue, do inglês). Cada pixel é um ponto da imagem, representando uma cor. Todas as cores são obtidas variando a intensidade de vermelho, verde e azul. Uma cor portanto é codificada através de tres numeros inteiros, que variam de 0 a 255, e que determinam o peso de cada uma das tres cores citadas.

Observe uma imagem: | Ao ser digitalizada, se transforma em uma fila de bytes:
---------------------------------------------- | --------------------------------------------------------
![2001](https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/2001Monkey.png) |  ![bytes](https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/filaDeBytes.png)

* Quando uma pessoa vê uma imagem, percebe cores, formas, identifica objetos.
* Quando um programa de computador _vê_ uma imagem, tem diante de sí uma sequência de números.
* Creio que podemos afirmar que pessoas e programas de computador vêm imagens de forma diferente.

Mas, o que realmente importa, não é como cada um observa e processa a imagem, mas sim, se é possível que um programa de computador possa obter resultados semelhantes, ao observar e processar uma imagem, dos resultados e obtidos por uma pessoa.

Construimos programas de aprendizagem de máquina considerando que a resposta a esta pergunta teórica é sim.
Podemos considerar que, se obtivermos resultados semelhantes, a teoria está correta. Provávelmente o próprio Alan Turing concordaria com isso!

Como programas de computadores de aprendizagem de máquina têm sido bem sucedidos, ás vezes com resultados melhores do que as pessoas, em tarefas como classificar images, vamos entender isso como evidência de que, da mesma forma que pessoas percebem cores, formas, e identificam objetos em imagens, algo semelhante ocorre quando um programa de computador _vê_ os números de uma imagem digital.

Comparabilidade é uma propriedade matemática que permite tomar decisões operando valores. Podemos aplicar lógica em dados se eles são comparáveis. Vamos esperar que, assim como uma pessoa vê semelhanças e diferenças ao comparar duas imagens, um programa de computador possa perceber as mesmas semelhanças e diferenças comparando os números digitalizados das mesmas duas imagens.

O que vai portanto determinar os algoritmos que vamos usar em aprendizagem de máquina são as operações matemáticas que vamos aplicar aos números, aos valores.

## Um pouco mais sobre digitalização de imagens

Mencionamos acima que se utilizam mais de uma maneira de codificar as cores das imagens. Além disto, tuiliza-se mais de uma forma para codificar a posição dos pixels de uma imagem digitalizada.

Uma ordem natural seria armazenar os pixels da esquerda para direita, de cima para baixo. Mas outras são utilizadas.

As imagens da base de dados Cifar-10 que vamos utilizar aquí em nosso exemplo armazenam os pixels em uma ordem um pouco diferente. Isso precisa ser considerado se vamos construir um algoritmo para reproduzir a imagem na tela de um computador. E vai ser, quando formos cuidar disto.

O que queremos estabelecer aquí é outra coisa. Ao aplicar operações matemáticas em dados de duas ou mais imagens diferenças não é nescessário que os dados estejam na ordem natural, apenas é nescessários que estejam em ordens semelhantes. Comutatividade (a+b = b+a), associatividade (a+(b+c) = ((a+b)+c), e outras propridades são úteis para explicar estas manobras com exatidão, mas explicá-las foge ao escopo da obra aquí.

## A proposta do algoritmo nn

Ao comparar duas imagens, o algoritmo nn pretende obter algo chamado de distancia entre elas.
A distância vai ser a soma de todas as diferenças entre os pixels nas mesmas posições das imagens.

Uma imagem de 32x32 pixels na forma RGB, possui 32x32x3 bytes, totalizando 3071 bytes.

Suponha que temos imagens disponíveis em dois conjuntos de imagens distintos, um de teste (TE) e outro de treino (TR).

Vamos considerar duas imagens diferentes, retiradas de cada um destes conjuntos,

![TE e TR](https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/TeTr.png)

Vamos representar a sequência dos pixels de cada uma das imagens como (n = 2071 no caso) :

![Pixels de TE](https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/SeqPte.png)
e
![Pixels de TR](https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/SeqPtr.png)

A distância utilizada pelo nn vai ser:![Distancia Te Tr](https://github.com/duodecimo/duodecimoMachineLearning/blob/master/images/SumSeqTeTr.png)



[[retornar ao inicio| Inicio]]