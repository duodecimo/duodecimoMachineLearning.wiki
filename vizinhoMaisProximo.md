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


[[retornar ao inicio| Inicio]]