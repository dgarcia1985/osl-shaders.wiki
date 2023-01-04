# Patrón de Octógonos y cuadrados

Con este patrón buscaba realizar una división del espacio en octógonos y cuadrados de igual lado. Al contrario que el patrón hexagonal, este patrón si que admite repetirse en las tres dimensiones.

Primero veremos el patrón a realizar.

![Patrón octogonal](Img/oct/octogonos.svg)

Al igual que el ejemplo del hexágono, vamos a definir el motivo mínimo a repetir mediante simetrías y repeticiones.

![Motivo octogonal](Img/oct/octogonos2.svg)

Con ese sector del patrón podemos averiguar los puntos que nos harán falta.

Para ello vamos a considerar que el lado de los cuadrados y octógonos mide 1.

A partir de ahí podemos calcular las medidas de los siguientes elementos.

![Medidas octógonos 1](Img/oct/octogonos3.svg)

Para poder calcular el tamaño de la distancia del centro del cuadrado a los vértices del mismo utilizo el teorema de Pitágoras.

![Medidas octógonos 2](Img/oct/octogonos4.svg)

![Cálculos](Img/oct/calculos.svg)

Una vez tenemos las medidas vamos a calcular los centros y puntos medios de los lados de los polígonos.


![Cálculos](Img/oct/centrosOctogonos.svg)

Según los datos que vemos en el dibujo anterior podemos deducir fácilmente las coordenadas de los dos centros que se encuentran dentro del motivo.

![Coordenadas de los centros](Img/oct/centrosCoord.svg)

A continuación vamos a calcular las posiciones de los puntos medios de los lados.

![Coordenadas de los puntos medios](Img/oct/mediosOctogonos.svg)

En el dibujo anterior podemos ver que **V1** está en el centro de los lados por lo que sus coordenadas serán la mitad de los lados del triángulo rectángulo.

![Coordenadas de los puntos medios](Img/oct/mediosCoord.svg)

Con estos datos ya puede construirse el patrón, como el patrón mide lo mismo en ambos ejes no tendremos problemas para hacerlo coincidir el tres planos de manera simultanea.

Vamos a escribir el código del shader.

Lo primero defino una constante con el valor de raíz de un medio ya que lo utilizaremos con frecuencia.

<span style="color:#BF0300;font-weight:bolder">#define B sqrt(0.5)</a>

A continuación definimos las entradas y salidas del shader, como entrada tendremos un vector de textura, y dos factores que nos permitirán ajustar el degradado entre el punto medio y el centro en cuadrados y octógonos. Como salida tenemos la variable **Pattern** con el patrón geométrico, una salida **Centros** con la distancia a los centros, otra **MiddlePoints** con la distancia a los puntos medios y una última **Zones** que separa cuadrados y octógonos en valores de 0 o 1.

<span style="color:#23EF23;">surface</span> **Octagon**(<span style="color:#2323EF;">vector</span> **Vector**=0,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **Centros**=0[[ <span style="color:#2323EF;">string</span> label = <span style="color:#EF03EF;">“Centers”</span>]],<br> 
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">float</span> **FactorCuadrado**=1.2 [[ <span style="color:#2323EF;">string</span> label = <span style="color:#EF03EF;">"Square Factor"</span>, <span style="color:#2323EF;">float</span> min = 0, <span style="color:#2323EF;">float</span> max = 2 ]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">float</span> **FactorOctogono**=1.2 [[ <span style="color:#2323EF;">string</span> label = <span style="color:#EF03EF;">"Octogon Factor"</span>,<span style="color:#2323EF;">float</span> min = 0.5, float max = 3.0 ]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **MiddlePoints**=0[[ <span style="color:#2323EF;">string</span> label = <span style="color:#EF03EF;">“MiddlePoints”</span>]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **Zones**=0[[ string label = <span style="color:#EF03EF;">"Zones"</span>]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **Pattern**=0[[string label=<span style="color:#EF03EF;">"Pattern"</span>]] )

A continuación vamos a dividir el vector de coordenadas de texturas en sus tres dimensiones.
Lo dividimos al doble del tamaño del motivo descrito anteriormente ya que sobre ese espacio  aplicaremos la simetría en todos los ejes.

<span style="color:#2323EF;">float</span> **coordx** = mod(**Vector**[0],(0.5+**B**)*2);<br>
<span style="color:#2323EF;">float</span> **coordy** = mod(**Vector**[1],(0.5+**B**)*2);<br>
<span style="color:#2323EF;">float</span> **coordz** = mod(**Vector**[2],(0.5+**B**)*2);<br>

Para aplicar la simetría hacemos que cada vez que las coordenadas de textura sobrepasan la mitad del espacio definido en el paso anterior, se copie el punto simétrico respecto al eje central.

   <span style="color:#BF0300;font-weight:bolder">if</span> ( **coordx** > 0.5+**B** ) **coordx** = ((0.5+**B**)*2) - **coordx**;<br>
    <span style="color:#BF0300;font-weight:bolder">if</span> ( **coordy** > 0.5+**B** ) **coordy** = ((0.5+**B**)*2) - **coordy**;<br>
    <span style="color:#BF0300;font-weight:bolder">if</span> ( **coordz** > 0.5+**B** ) **coordz** = ((0.5+**B**)*2) - **coordz**;<br>

A continuación definimos un Array con todos los puntos medios de los cuadrados y los octógonos.
A los puntos calculados anteriormente **V1**, **V2** y **V3** le añadimos sus homólogos en los planos **YZ** y **XZ**.

<span style="color:#2323EF;">vector</span> **Vectors**[6]={<span style="color:#2323EF;">vector</span>(**B**/2,**B**/2,0),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(0,**B**+0.5,0),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(**B**+0.5,0,0),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(**B**/2,0,**B**/2),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;"> vector</span>(0,**B**/2,**B**/2),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(0,0,**B**+0.5)};

Almacenamos los tres componentes de las coordenadas de texturas en una variable.

<span style="color:#2323EF;">vector</span> **coord**=<span style="color:#2323EF;">vector</span>(**coordx**,**coordy**,**coordz**);   

Ahora definimos un Array con los centros **C1** y **C2** y sus homólogos en los planos **YZ** y **XZ**.

<span style="color:#2323EF;">vector</span> **Centers**[4]={<span style="color:#2323EF;">vector</span>(0,0,0),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(**B**+0.5,**B**+0.5,0),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(**B**+0.5,0,**B**+0.5),<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">vector</span>(0,**B**+0.5,**B**+0.5)        
        };
        
Declaramos dos variables que almacenarán el centro y el punto medio que serán evaluados por cada coordenada de texturizado. Las igualamos al primer elemento de cada Array y luego los recorreremos para averiguar cual es el apropiado para cada punto.
 
<span style="color:#2323EF;">vector</span> **VectorAct**=**Vectors**[0];
    
<span style="color:#2323EF;">vector</span> **CenterAct**=**Centers**[0];

A diferencia de la textura hexagonal, ahora puede haber puntos que se encuentren más cerca del centro del cuadrado, pero sin embargo se encuentren dentro del octógono.

![Explicación de zonas](Img/oct/zones.svg)

En la imagen podemos apreciar que el punto coord, está más cerca del centro del cuadrado que del centro del octógono, sin embargo la distancia que tenemos que calcular para dibujar nuestro patrón es la distancia a **C2**.

Para ello vamos a ver que condiciones se tienen que cumplir para que un punto pertenezca al cuadrado. Como el punto **C1** es común a los planos **XY**, **YZ** y **XZ**, nos basta con calcular si la coordenada de texturas se encuentra dentro del cuadrado, en el caso de que el punto no pertenezca al cuadrado podremos buscar el centro más cercano que se tratará del centro de un octógono.

![Explicación de zonas2](Img/oct/zones2.svg)

Podemos fijarnos en que si trazamos líneas paralelas  a los ejes **X** e **Y** que pasen por un punto que se sitúa en una línea diagonal a 45º, se definirán dos triángulos proporcionales en los que los catetos son iguales a las coordenadas en **X** e **Y** respectivamente. Esto hace que para que un punto se encuentre dentro del cuadrado en un plano una de sus coordenadas debe ser siempre menor que **B** menos la otra.

Además de seleccionar el centro asignaremos 1 en la variable **Zones** si el punto se encuentra en un cuadrado.

<span style="color:#BF0300;font-weight:bolder">if</span> ((**coord.y**<**B**-**coord.x**) && (**coord.z**<**B**-**coord.y**) && ( **coord.x**<**B**-**coord.z**) )<br>
{<br>
&emsp;&emsp;**CenterAct**=**Centers**[0];<br>
&emsp;&emsp;**Zones**=1;<br>
}<br>
<span style="color:#BF0300;font-weight:bolder">else</span><br>
{<br>
&emsp;&emsp;**CenterAct**=**Centers**[1];<br><br>
&emsp;&emsp;
<span style="color:#BF0300;font-weight:bolder">for</span> (int **a**=1;**a**<4;**a**++)<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span>  (distance(**coord**,**Centers**[**a**])<distance(**coord**,**CenterAct**))<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**CenterAct**=**Centers**[**a**];<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
}<br>

Una vez hemos resuelto desde que centro queremos medir las distancias, podemos calcular hasta que punto medio de un lado haremos los cálculos. Para esto nos basta con hallar el punto medio más cercano.

<span style="color:#BF0300;font-weight:bolder">for</span> (int **a**=0;**a**<6;**a**++)<br>
{<br>
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span>
  (distance(**coord**,**Vectors**[**a**])<distance(**coord**,**VectorAct**))<br>
      &emsp;&emsp;{<br>
      &emsp;&emsp;**VectorAct**=**Vectors**[**a**];<br>
     &emsp;&emsp; }<br>
}

Una vez tenemos localizado el centro y el punto medio sobre los que vamos a hacer los cálculos, necesitamos hallar el punto en el que se corta el segmento que los une con la perpendicular al mismo que pasa por la coordenada de texturas a evaluar.

![Cálculo de coordenadas](Img/oct/calculo.svg)

Aplicamos el teorema de Pitágoras y creamos un sistema de ecuaciones para despejar el valor de **d**.

![Cálculo de coordenadas](Img/oct/calculo2.svg)

![Cálculo de coordenadas](Img/oct/calculo3.svg)

![Cálculo de coordenadas](Img/oct/calculo4.svg)

<span style="color:#2323EF;">float</span> **Calculo**=1-(distance(**CenterAct**,**VectorAct**)-<br>
&emsp;&emsp;(<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;pow(distance(**VectorAct**,**coord**),2)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-pow(distance(**CenterAct**,**coord**),2)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;+pow(distance(**CenterAct**,**VectorAct**),2)<br>
&emsp;&emsp;)<br>
&emsp;&emsp;/<br>
&emsp;&emsp;(2*distance(**CenterAct**,**VectorAct**))<br>
);

Por último sólo nos falta aplicar los factores de corrección a los Cuadrados y hexágonos, para ello dividimos el resultado de la operación del paso anterior entre el Factor del polígono correspondiente, multiplicandolo por la variable **Zones** o su inverso de tal manera que cada factor sólo afecte al polígono que le corresponda.

**Pattern**= ((**Calculo**+0.2)/((1.6* **FactorOctogono**)*(1-**Zones**)))+<br>
&emsp;&emsp;&emsp;&emsp;&emsp;((**Calculo**)
/((5* **FactorCuadrado**)*(**Zones**))); 


#### Patrón conectado a un ColorRamp con interpolación constante.
![Patrón octogonal constante](Img/oct/constantpattern.png)

#### Patrón conectado a un ColorRamp con interpolación lineal
![Patrón octogonal lineal](Img/oct/linearpattern.png)


#### Centros
![Centros de los hexágonos](Img/oct/centros.png)

#### Puntos Medios
![Puntos medios de los hexágonos](Img/oct/Middlepoints.png)

#### Zonas conectadas a un ColorRamp
![Zonas](Img/oct/Zones.png)



