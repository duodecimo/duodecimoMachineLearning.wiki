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

Comparabilidade é uma propriedade matemática que permite tomar decisões operando valores.



[[retornar ao inicio| Inicio]]