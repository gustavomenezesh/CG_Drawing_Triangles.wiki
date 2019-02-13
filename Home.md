# Projeto de Introdução à Computação Gráfica 
## Desenvolvido por Gustavo Menezes(Matrícula: 20180136414) e Danilo Henrique(Matrícula: 20170140478)

### Introdução
Este projeto tem  como objetivo desenhar triângulos a partir da rasterização de linhas e para isso foi necessário a implementação de quatro metódos: PutPixel(), DrawLine(), DrawTriangle() e InterpolaCor().

# PutPixel()
Neste primeiro metódo iremos manipular um framebuffer simulado pelo Professor através de um ponteiro(FBptr), onde ele o alocou preenchendo todas suas posições com 0: 


    FBptr = new unsigned char[IMAGE_WIDTH * IMAGE_HEIGHT * 5];
	for (unsigned int i = 0; i < IMAGE_WIDTH * IMAGE_HEIGHT ; i++)
	{
		FBptr[i*4]   = 0;
		FBptr[i*4+1] = 0;
		FBptr[i*4+2] = 0;
		FBptr[i*4+3] = 255;
	}
E a função do PutPixel() seria justamente manipular esse ponteiro para representarmos os pixels. Como cada pixel tem duas coordenadas e uma cor(RGBA), utilizamos essa código para representá-los no framebuffer.

 ![](https://i.imgur.com/mIP7auU.png)

FIGURA 1 - Algoritmo da Struct Color e da função PutPixel().


A variável "pixel" é calculada da seguinte forma: o valor de Y representa a coordenada vertical do pixel, então teríamos que multiplica-lá pelo número total de pixels da largura da imagem (512) e por quatro que seria as componentes de cada pixel; e o valor de X representa a componente horizontal do pixel bastando multiplicar por quatro, (porque quatro é o tamanho de cada pixel) para mover o pixel horizontalmente. Somando X e Y, obtemos o valor exato do pixel que queremos representar.
Com isso basta somar um ao índice do ponteiro, para cada compontente do RGBA e modificá-lo pela cor desejada.  

# DrawLine()
Esse metódo tem como objetivo rasterizar uma reta a partir de dois pixels.

Utilizamos como base o Algoritmo de Bresenham, porém o algoritmo funcionava apenas para o **Octante 0**(inclinação entre 0-45°) e tivemos que generaliza-lo para os oito octantes para que fosse possível desenhar todas as retas necessárias para o triângulo.

Os octantes seguem as seguintes condições:


![](https://i.imgur.com/AkpGvnB.jpg)

FIGURA 2 - Representação dos octantes.

### Para o octante 0

Temos que |dx| > |dy| , dy > 0 e dx > 0 se encaixando nas condições do algoritmo de bresenham, com isso basta implementar o código.

![](https://i.imgur.com/PydaiBJ.png) 

FIGURA 3 - Algoritmo generalizado para o Octante 0.

### Para o octante 1

Temos que |dy| > |dx|, dy > 0 e dx > 0, tendo que modificar o algoritmo de bresenham para rasterizar esta reta, então percebemos que bastava trocar o eixo X pelo eixo Y, que seguiria o mesmo padrão do Octante 0.

![](https://i.imgur.com/XnmpsIo.png)

FIGURA 4 - Algoritmo generalizado para o Octante 1.

Como trocamos os eixos, tivemos que troca dx com dy , a condição do while irá ser em relação ao Y e também invertemos os incrementos (Onde se incrementava o X, agora incrementa o Y, e vice versa).

### Para o octante 2

Temos que |dy| > |dx|, dy > 0 e dx < 0, como o dy é maior que o dx, iremos usar como base o código do octante 1 com algumas modificações.

![](https://i.imgur.com/CZh0Sqx.png)

FIGURA 5 - Algoritmo generalizado para o Octante 2.

Para realizar a comparação de dx com dy, e deixá-lo positivo para a realização dos cálculos, tivemos que inverter o sinal do dx. E onde incrementaríamos o X, agora vamos o decrementar. Pelo fato do dx ser negativo.

### Para o octante 3 

Temos que |dx| > |dy|, dy > 0 e dx < 0, pelo fato de dx ser maior que o dy, vamos usar o código do octante 0, com as modificações feitas no octante 2(onde o dx < 0)

![](https://i.imgur.com/dxk2yyS.png)

FIGURA 6 - Algoritmo generalizado para o Octante 3.

Portanto, para os demais octantes segue o mesmo padrão utilizado, quando o dx ser negativo invertemos o sinal do dx e ao invés de incrementar o x, nos decrementamos. Quando o dx > dy usamos como base o octante 0, caso contrário usamos como base o octante 1.

Como resultado:

![](https://i.imgur.com/zDIsGjI.png)

FIGURA 7 - Resultado da implementação do algoritmo.

### DrawTriangle()

Esse método tem como entrada 3 pontos, e sua função é interligá-los através do DrawLine() para formar um triângulo.

![](https://i.imgur.com/K6vUFuR.png)

FIGURA 8 - Função para desenhar o triângulo.

Chamando o DrawTriangle():
	
       
    Color c0;

    c0.r = 255;

	c0.g = 255;

	c0.b = 255;

	c0.a = 120;

    DrawTriangle(0,256,c0,256,0,c0,512,256,c0);


Temos como resultado:

![](https://i.imgur.com/jXESxVq.png)

FIGURA 9 - Resultado obtido.

# InterpolaCor()

Essa função consiste em interpolar as cores de um ponto à outro de maneira suave.
Ela recebe duas cores(final e inicial) e uma valor real, que dar a suavidade na interpolação:

![](https://i.imgur.com/hryNJuL.png)

FIGURA 10 - Função para interpolação de cor.

A cor (c) a ser printada, começa com os mesmos valores da cor inicial(c0), e vai sendo decrementada pela diferença da cor final pela inicial multiplicado pelo delta, que vai ser atualizado a cada loop durante o DrawLine(), da seguinte forma:


    
    i++;  
    delta = ((float)i)/((float)dx);

Onde o denominador sempre irá ser a maior variação(dx ou dy) do octante que está sendo rasterizado a reta;
Dessa forma o delta irá aumentar a cada loop, que vai , cada vez mais, aproximar a cor (c) da cor final(c1).

Na imagem abaixo, o mesmo triangulo da função drawTriangle() usando a interpolação de cores entre os pontos:

![](https://i.imgur.com/6bmJaL1.png)

FIGURA 11 - Triângulo interpolado nas cores azul, vermelho e verde.

# Conclusão

Consideramos positivo o desenvolvimento do trabalho. Uma vez identificado o problema, conduzimos os estudos com o propósito de achar a lógica para os outros octantes, mas quando o padrão entre eles é identificado, fica mais simples de implementar os octantes restantes.

Salientamos a questão da interpolação que tivemos que analisar a lógica dos algoritmos já implementados, e percebemos que tem várias formas de realizar a interpolação entre cores.

Assim, o trabalho possibilita estabelecer a relação funcional entre a teoria e a prática favorecendo de forma didática a aprendizagem.

# Referências

.Disponível em:

.https://johannesca.github.io/cg_t1/

.https://github.com/ThiagoLuizNunes/CG-Assignments/tree/master/cg_framework