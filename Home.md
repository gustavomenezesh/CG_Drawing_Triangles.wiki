# Projeto de Computação Gráfica 
## Desenvolvido por Gustavo Menezes e Danilo Henrique

### Introdução
Este projeto tem  como objetivo desenhar triângulos a partir da rasterização de linhas e para isso foi necessário a implementação de três metódos: PutPixel(), DrawLine(), DrawTriangle().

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
E a função do PutPixel() seria justamente manipular esse ponteiro, para representarmos os pixels. Como cada pixel tem duas coordenadas e uma cor(RGBA), utilizamos essa código para representá-los no framebuffer

 ![](https://i.imgur.com/mIP7auU.png)

A variável "pixel" é calculada da seguinte forma: o valor de Y representa a coordenada vertical do pixel, então teríamos que multiplica-lá pelo número total de pixels da largura da imagem (512) e por quatro que seria as componentes de cada pixel; e o valor de X representa a componente horizontal do pixel bastando multiplicar por quatro, (porque quatro é o tamanho de cada pixel) para mover o pixel horizontalmente. Somando X e Y, obtemos o valor exato do pixel que queremos representar.
Com isso basta somar um ao índice do ponteiro, para cada compontente do RGBA e modificá-lo pela cor desejada.  

# DrawLine()
Esse metódo tem como objetivo rasterizar uma reta a partir de dois pixels.

Utilizamos como base o Algoritmo de Bresenham, porém o algoritmo funcionava apenas para o **Octante 0**(inclinação entre 0-45°) e tivemos que generaliza-lo para os oito octantes para que fosse possível desenhar todas as retas necessárias para o triângulo.

Os octantes seguem as seguintes condições:


![](https://i.imgur.com/AkpGvnB.jpg)

### Para o octante 0

Temos que |dx| > |dy| , dy > 0 e dx > 0 se encaixando nas condições do algoritmo de bresenham, com isso basta implementar o código.

![](https://i.imgur.com/PydaiBJ.png) 

### Para o octante 1

Temos que |dy| > |dx|, dy > 0 e dx > 0, tendo que modificar o algoritmo de bresenham para rasterizar esta reta, então percebemos que bastava trocar o eixo X pelo eixo Y, que seguiria o mesmo padrão do Octante 0.

![](https://i.imgur.com/XnmpsIo.png)

Como trocamos os eixos, tivemos que troca dx com dy , a condição do while irá ser em relação ao Y e também invertemos os incrementos (Onde se incrementava o X, agora incrementa o Y, e vice versa).

### Para o octante 2

Temos que |dy| > |dx|, dy > 0 e dx < 0,quando rotaciamos o octante 2 em relação ao eixo Y percebemos que são equivalentes, ou seja, iremos usar como base o código do octante 1 com algumas modificações.

![](https://i.imgur.com/CZh0Sqx.png)
