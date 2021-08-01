<script type="text/javascript"
        src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.0/MathJax.js?config=TeX-AMS_CHTML"></script>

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
References:
[40] Fisher
[124] Arthur Samuel reinforcmrnt lrarning
[122] Rosenblatt perceptron
[151][152] Solomoloff inductive inference
First Reference Tom Mitchell book [99]
Vapnick paper [19]
Vapnick book [159]



# Capítulo 02
## Perceptron - Algoritmo Primal
f(x) = <w,x> + b
Dado um conjunto de pontos ![equation](https://latex.codecogs.com/gif.latex?X\in&space;R^n) e um vetor ![equation](https://latex.codecogs.com/gif.latex?y\in&space;\left&space;\{&space;-1,1&space;\right&space;\}), deseja-se procurar o plano que separa as duas classes.  
O algoritmo primal somente funciona se o conjunto for separável.  
O algoritmo dual procura o plano que maximiza a distância entre as classes, minimizando o erro.
w = sum(alphaiyixi
h(x) pag 33
Fisher and multiclass discrimination   
Linear regression <w,x> + b
L(w,b) = Loss funciton = sum((yl - <w,xi> - b)^2)
Ridge Regression 
for not full rank X'X+lambdaIn)^-1X'y
Widrow-Hoff Algorithm pág 38 --> penalised loss function
References  
[98]Papert e minsky perceptron book
[35] Duda Hart book [16] more recent 
pocket algorithm Gallant [47] 
Simple Fisher Description in [35] 
Adatron [4] 
ridge alg. Hoerl kennard [63] 
widrow hoff [179] 

## Chapter 03 Learning in Feature Space
(x1,..,xn) --> phi(x1)...phi(xn)
Example: f = Cm1m2/r^2 if ln(f) --> 
slide examples: https://www.cs.rochester.edu/~stefanko/Teaching/09CS446/SVM-ICML01-tutorial.pdf
f(x) = <w,phi(x)>+b
### Kernel Function 
K(x,z) = <phi(x),phi(z)>
Mercer's Theorem  
K is symmetric 
RKHS - reproducing Kernel Hilbert Space
Kernel proprieties
Some Kernels  
Polinomial  
exponential  
GAussian  
References  
Radial Basis Function Network Pogio and Girosi [116]
Text Features Joachins [67] Dumains [36]
Learn Kernel from the data Jaakkola [65] and cristianini [31] 
Amari and Wu alter Geometry [3] 

## Capítulo 04 Generalisation 
Vapnik and Chervonenkis VC  
### Probably Aproximately Correct Learning  
Assumption: data training and testind is iid  
Num samples necessary for given error
References  
vc [162]  book [157]  
pac Valiant [155]
Blummer [18] vc results
Computational Learning Theory, online, query and unsupervised learning  
good introduction statiscal analysis for pattern recognition Devroye [33]  
VC generated statistical learning theory Vapnik [159], articles [182, 164, 165] easy [169] recent [5] 
colt conference  
fat-shattering 

## Capítulo 05 Optimization
References  
Olvi Mangasarian 84, 85 e 87  
Bennert quadratic to pattern recognition  

## Capítulo 06 SVM


  

# Capítulo 05 Generalization

### Youtube References  
link | Observation
https://www.youtube.com/watch?v=_PwhiWxHK8o | Introdução MitOpenCourseware
https://www.youtube.com/watch?v=Qc5IyLW_hns | StatQuest

