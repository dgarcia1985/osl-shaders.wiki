# Patrón hexagonal concéntrico

Con este patrón buscaba realizar una división del espacio en plano. Las características de esta textura que veremos más adelante impiden crear una textura que se pueda proyectar en un cubo de manera uniforme.

Vamos a ver el dibujo a realizar.

![Patrón hexagonal](Img/hexconc/hexagonos.svg)

Ahora vamos a recopilar todos los datos necesarios para repetir este dibujo en nuestro patrón.
Lo primero que debemos tener en cuenta es cual es el motivo mínimo que podemos colocar en un rectángulo. Con ese motivo crearemos la baldosa que repetiremos por todo el plano.

![Tesela hexagonal](Img/hexconc/hexagonos2.svg)

Si nos fijamos en ese trozo de dibujo podemos ver que repitiendo ese motivo, podemos llevar cualquier plano con el patrón de hexágonos, siempre y cuando lo reflejemos en los ejes x e y.

Una vez tenemos el motivo que repetiremos vamos a calcular todos los puntos necesarios para dibujarlo, podemos dibujar hexágonos concéntricos si desde cada punto de nuestro dibujo trazamos una perpendicular a la altura del hexágono. De este modo podemos valorar a que distancia del punto medio se encuentra dicho punto de intersección y asignarle un valor que podremos traducir en un todo de gris o posición dentro de un degradado lineal.

Por lo tanto necesitamos las coordenadas de los centros del hexágono y de los puntos medios de los lados que se encuentran dentro de nuestro motivo.

![Medidas del hexágono](Img/hexconc/hexagonos3.svg)

La medida total del ancho del motivo será igual a 1,5, ya que dentro del mismo caben un radio del hexágono regular y medio lado.

El alto del motivo coincide con la altura de los triángulos equiláteros en los que podemos descomponer cada hexágono.

Se puede calcular fácilmente con el teorema de Pitágoras o mediante el coseno de 30.

![Datos del hexágono](Img/hexconc/hexagonosDatos.svg)

Con estos datos según el teorema de Pitágoras podemos deducir que:

![Altura del hexágono](Img/hexconc/formulaAltura.svg)

Podemos comprobar que esto coincide con el coseno de 30 teniendo un valor de **0,866025404**

Con estos datos vamos a calcular cuantos centros de hexágono hay dentro de nuestro motivo.

![Centros hexágonos](Img/hexconc/hexagonosCentros.svg)

Con estos datos podemos saber las coordenadas de **C1** y **C2**

![Coordenadas de Centros](Img/hexconc/coordCentros.svg)

Ahora procedemos a calcular los puntos medios de los lados.

![Puntos medios hexágonos](Img/hexconc/hexagonosVertices.svg)

Los puntos **V1** y **V3** los sabemos automáticamente con los cálculos que ya hemos realizado. El punto **V2** se encuentra en la mitad de lado de medida 1, esto lo convierte en el vértice superior de un triángulo equilátero con lado 0,5. Por lo tanto su altura (coordenada Y) será la mitad de la altura de nuestro motivo. Su coordenada en X será de 0,75 ya que se encuentra en el punto medio entre dos vértices del hexágono.

![Centros hexágonos](Img/hexconc/coordVectores.svg)


Este patrón no puede desarrollarse en 3 dimensiones de manera que se pueda proyectar de forma cúbica ya que al tener el motivo un ancho distinto del alto, tengo que elegir que el eje Z tenga uno de los dos tamaños.

![Patrón en 3D](Img/hexconc/xyz.png)

En la imagen se puede apreciar que el patrón aparece en el plano **XY** e **YZ**, sin embargo el plano **XZ** está dividido en una retícula de 1,5 **X** 1,5 y crea un dibujo diferente. 

Con estos datos ya podemos escribir el Shader.

Lo primero definimos una serie de constantes que utilizaremos como coordenadas.


<span style="color:#BF0300;font-weight:bolder">#define A sqrt(3)/2<br></span>
<span style="color:#BF0300;font-weight:bolder">#define A2 (2*A)<br></span>
<span style="color:#BF0300;font-weight:bolder">#define HA (A/2)<br></span>

Con esto definimos la altura total del motivo, su doble y su mitad.

Después definimos los valores de entrada y salida del shader, en este caso la entrada sólo tendrá un vector de coordenadas, como salida la variable Pattern tendrá el patrón de hexágonos concéntricos,
Centers mostrará la distancia de cada punto al centro más cercano, Middle Points mostrará la distancia de cada punto al punto medio más cercano y Zones asigna valores de 0,25 en 0,25 en grupos de 4 hexágonos entre 0,25 y 1. 

<span style="color:#23EF23;">surface</span> **Hexagonos**(<span style="color:#2323EF;">vector</span> Vector=0,<br> 
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **Pattern**=0[[<span style="color:#2323EF;">string</span> label=<span style="color:#EF03EF;">"Pattern"</span>]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **CentersD**=0[[<span style="color:#2323EF;">string</span> label=<span style="color:#EF03EF;">"Centers"</span>]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **MiddleD**=0[[<span style="color:#2323EF;">string</span> label=<span style="color:#EF03EF;">"Middle Points"</span>]],<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **ZonesC**=0[[<span style="color:#2323EF;">string</span> label=<span style="color:#EF03EF;">"Zones"</span>]]
         )

Ha continuación vamos a dividir el espacio para dibujar nuestro motivo.

Para ello vamos a utilizar la función mod que nos devuelve el modulo para dividir las coordenadas del vector de entrada.

![Módulo de hexágonos](Img/hexconc/hexagonosModulos.svg)

Dividiremos el vector de coordenadas de texturas en rectángulos del doble del tamaño del motivo. También inicializo las variables Zones y Tile que me permitirán separar los hexágonos en el eje Y. 

   <span style="color:#2323EF;">float</span> **coordx** = mod(Vector[0],3);<br>
   <span style="color:#2323EF;">float</span> **coordy** = mod(Vector[1],A2);<br>
   <span style="color:#2323EF;">float</span> **coordz** = mod(Vector[2],3);<br>
    <span style="color:#2323EF;">int</span> **Zones**=0;<br>
    <span style="color:#2323EF;">int</span> **Tile**=0;<br>
    
   Después en la variable Zones divido el vector Y de manera que tenga un valor de 0 o 1 alternándose con una distancia de la altura del hexágono.
     
   **Zones**=(<span style="color:#2323EF;">int</span>(((Vector[1]/A2))-**coordy**) % 2);
 
En el siguiente paso reflejamos las coordenadas en todos los ejes para reducir nuestro espacio de trabajo al rectángulo pequeño. En el eje **Y** almacenamos en la variable **Tile** si se ha rebasado el eje de simetría.
	
   <span style="color:#BF0300;font-weight:bolder">if</span> ( **coordx** > 1.5 ) **coordx** = 3 - **coordx**;<br>
  <span style="color:#BF0300;font-weight:bolder">if</span> ( **coordy** > A ) {**coordy** = A2 - **coordy**; **Tile**=1;}<br>
    <span style="color:#BF0300;font-weight:bolder">if</span> ( **coordz** > 1.5 ) **coordz** = 3 - **coordz**;
    
    
 Luego creamos un Array de vectores en el que almacenamos las coordenadas de todos los puntos medios de los lados del hexágono.
 A los puntos calculados en el plano **XY** añadimos los puntos equivalentes en el plano **YZ**, los puntos en el plano **XZ** los he ajustado mirando el resultado ya que como se comentó antes no puede generarse la textura igual en el plano **YZ** y **XZ** de forma simultánea.
 
   <span style="color:#2323EF;">vector</span> **Middle**[8]={<span style="color:#2323EF;">vector</span>(0,A,0),<br>
    <span style="color:#2323EF;">vector</span>
    <span style="color:#2323EF;">vector</span>(1.5,0,0),<br>
    <span style="color:#2323EF;">vector</span>(0,HA,0.75),<br>
    <span style="color:#2323EF;">vector</span>(0,0,1.5),<br>
    <span style="color:#2323EF;">vector</span>(1.5,0,1.5),<br>
    <span style="color:#2323EF;">vector</span>(0.75,0,0.375),<br>
    <span style="color:#2323EF;">vector</span>(0.75,0,0.625)};
    
 Creamos un vector con los tres componentes de coordenadas ya divididas.
 
   <span style="color:#2323EF;">vector</span> **coord**=<span style="color:#2323EF;">vector</span>(**coordx**,**coordy**,**coordz**);
   
Almacenamos las coordenadas de los centros de los hexágonos.

   <span style="color:#2323EF;">vector</span> **Centers**[5]={<span style="color:#2323EF;">vector</span>(0,0,0),<br>
        <span style="color:#2323EF;">vector</span>(1.5,A,0),<br>
        <span style="color:#2323EF;">vector</span>(0,A,1.5),<br>
        <span style="color:#2323EF;">vector</span>(1.5,0,0.95)};
        
 Definimos dos vectores en los que vamos a almacenar el centro y el punto medio más cercano a cada coordenada de la textura a evaluar en el sombreador.
        
   <span style="color:#2323EF;">vector</span> **VectorAct**=**Middle**[0];<br>
    <span style="color:#2323EF;">vector</span> **CenterAct**=**Centers**[0];
    
Después creamos un bucle for que recorre todos los centros del Hexágono y averigua cual es el más cercano a la coordenada actual y lo almacena en la variable **CenterAct**. También determina el valor que asignaremos a ese punto en la Variable **ZonesC** en función del valor de las variables **Zones** y **Tiles**

   <span style="color:#BF0300;font-weight:bolder">for</span> (<span style="color:#2323EF;">int</span> **a**=0;**a**<4;**a**++)<br>
    {<br>
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**a**==0)<br>
&emsp;&emsp;{
            
&emsp;&emsp;&emsp;&emsp; <span style="color:#BF0300;font-weight:bolder">if</span> (**Zones**==0)<br>
&emsp;&emsp;&emsp;&emsp;{ <br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**Tile**==0) **ZonesC**=1;<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span> **ZonesC**=0.75;<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span><br>
&emsp;&emsp;&emsp;&emsp;{<br>
 &emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**Tile**==0) **ZonesC**=0.75;<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span> **ZonesC**=1;<br>
&emsp;&emsp;&emsp;&emsp;}     
&emsp;&emsp;}<br>
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (distance(**coord**,**Centers**[**a**])<distance(**coord**,**CenterAct**))<br>
&emsp;&emsp;{<br>
&emsp;&emsp;**CenterAct**=**Centers**[**a**];
 
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span>   (**Zones**==0)<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**ZonesC**=0.5;<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span><br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**ZonesC**=0.25;
&emsp;&emsp;<br>
&emsp;&emsp;&emsp;&emsp;}                   
&emsp;&emsp;}  
}

Ahora buscaremos cual es el punto medio de un lado más cercano a la coordenada de texturas actuales y lo almacenaremos en la variable **VectorAct**

   <span style="color:#BF0300;font-weight:bolder">for</span> (int **a**=0;**a**<8;**a**++)<br>
{<br>
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (distance(**coord**,**Middle**[**a**])<distance(**coord**,**VectorAct**))<br>
&emsp;&emsp;{<br>
&emsp;&emsp;**VectorAct**=**Middle**[**a**];<br>
&emsp;&emsp;}<br>
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (distance(**coord**,**Middle**[**a**])==distance(**coord**,**VectorAct**))<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (distance(**Middle**[**a**],**CenterAct**)<distance(**VectorAct**,**CenterAct**))<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**VectorAct**=**Middle**[**a**];<br> 
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>
}

Una vez hemos calculado que Vector y que centro son los más cercanos a la coordenada de texturas evaluada por el shader, podemos escribir el valor de las variables **MiddleD** y **CenterD**.

**MiddleD**=distance(**coord**,**VectorAct**);<br>
**CentersD**=distance(**coord**,**CenterAct**);

Por último necesitamos hallar la distancia que existe entre la intersección del segmento que une el centro más cercano y el punto medio más cercano, con la línea perpendicular al mismo que pasa por el punto evaluado por el shader. Para ello vamos a ver como calcular esa distancia.

![Dibujo Cálculo de distancia](Img/hexconc/calculo.svg)

Del dibujo anterior podemos obtener la longitud de los segmentos **a**, **b** y **c** calculando las distancias entre el Centro más cercano, el punto medio más cercano y las coordenadas de textura actuales, para calcular el valor de **d** podemos crear un sistema de ecuaciones aplicando el teorema de Pitágoras.

![Cálculo de distancia 1](Img/hexconc/calculo2.svg)

Vamos a despejar el valor de e² en la primera ecuación para sustituirlo en la segunda.

![Cálculo de distancia 2](Img/hexconc/calculo3.svg)

A continuación desarrollamos (b-d)² y despejamos el valor de d

![Cálculo de distancia 3](Img/hexconc/calculo4.svg)

Una vez tenemos el cálculo podemos escribir el resultado en la salida **Pattern**

Para que el dibujo sea el buscado hay que restar el resultado anterior a 1-la distancia del Centro al vértice evaluado, ya que si no aparecerán espacios en blanco en la esquina de los hexágonos.

**Pattern**=1-(distance(**CenterAct**,**VectorAct**)-<br>
&emsp;&emsp;(<br>
&emsp;&emsp;&emsp;&emsp;pow(distance(**VectorAct**,**coord**),2)<br>
&emsp;&emsp;&emsp;&emsp;-pow(distance(**CenterAct**,**coord**),2)<br>
&emsp;&emsp;&emsp;&emsp;+pow(distance(**CenterAct**,**VectorAct**),2)<br>
&emsp;&emsp;)<br>
&emsp;&emsp;/
<br>
&emsp;&emsp;(2*distance(**CenterAct**,**VectorAct**))<br>
);

Por último vamos a ver algunos ejemplos de la textura en funcionamiento.

#### Patrón conectado a un ColorRamp con interpolación constante.
![Patrón hexagonal constante](Img/hexconc/hexconst.png)

#### Patrón conectado a un ColorRamp con interpolación lineal
![Patrón hexagonal lineal](Img/hexconc/hexlin.png)


#### Centros
![Centros de los hexágonos](Img/hexconc/centros.png)

#### Puntos Medios
![Puntos medios de los hexágonos](Img/hexconc/medios.png)

#### Zonas conectadas a un ColorRamp
![Zonas](Img/hexconc/zonas.png)
