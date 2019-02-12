# Projeto de Computação Gráfica 
## Desenvolvido por Gustavo Menezes e Danilo Henrique

### Introdução
Este projeto tem  como objetivo desenhar triângulos a partir da rasterização de linhas e para isso foi necessário a implementação de quatro metódos: PutPixel(), DrawLine(), DrawTriangle(), InterpolaCor().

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

Utilizamos como base o Algoritmo de Bresenham, porém o algoritmo funcionava apenas para o primeiro octante(inclinação entre 0-45°) e tivemos que generaliza-lo para os oito octantes para que fosse possível desenhar todas as retas necessárias para o triângulo.
