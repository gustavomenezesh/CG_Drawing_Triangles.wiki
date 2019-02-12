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

     struct Color{
           int r, g, b, a;
     };
     
     void PutPixel(int x, int y, Color c){
	
	  int pixel = x * 4 + y * IMAGE_WIDTH * 4;
	  FBptr[pixel] = c.r;
	  FBptr[pixel+1] = c.g;
	  FBptr[pixel+2] = c.b;
	  FBptr[pixel+3] = c.a;

     }

A variável "pixel" é calculada da seguinte forma: o valor de y representa a coordenada vertical do pixel, então teríamos que multiplica-lá pelo número total de pixels da largura da imagem (512) e por quatro que seria as componentes de cada pixel; e o valor de x representa a componente horizontal do pixel bastando multiplicar por quatro, (porque quatro é o tamanho de cada pixel) para mover o pixel horizontalmente. Somando x e y, obtemos o valor exato do pixel que queremos representar.
Com isso basta somar um no indice do ponteiro, para cada compontente do RGBA e modificá-lo pela cor desejada.  



![](https://i.imgur.com/v6xlpjV.png)