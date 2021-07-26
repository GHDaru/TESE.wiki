<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=default"></script>
\(E=mc^2\)，$$x_{1,2} = \frac{-b \pm \sqrt{b^2-4ac}}{2b}.$$
Sumário
Introdução
Capítulo 2 e 3 - Representação do espaço de entrada.
Capitulo 4 - Learning bias.
Capítulo 5 e 7 - Algoritmo.
Capítulo 6 - Tudo junto.
Capítulo 8 - Aplicações.

Capítulo 1 - Introdução.
Supervised Learning.
Given an input, generate an required output.
The problem is build a seuquence of instructions to achieve the desired result.

#Capítulo 02
## Perceptron - Algoritmo Primal
Dado um conjunto de pontos ![equation](https://latex.codecogs.com/gif.latex?X\in&space;R^n) e um vetor ![equation](https://latex.codecogs.com/gif.latex?y\in&space;\left&space;\{&space;-1,1&space;\right&space;\}), deseja-se procurar o plano que separa as duas classes.  
O algoritmo primal somente funciona se o conjunto for separável.  
O algoritmo dual procura o plano que maximiza a distância entre as classes, minimizando o erro.  

