# Patrón de escamas

Para este shader quería crear un patrón que sirviera para realizar escamas y formas similares (piel de pez, reptiles, armaduras, etc ...)

Quería formar la textura a partir de los parámetros de Anchura y Altura para poder controlar la relación de aspecto de las escamas.

Además añadiré dos factores, uno determinará la concavidad o convexidad de los lados inferiores de la escama y el otro la altura del punto de unión de dos escamas adyacentes.

Como salidas voy a definir el patrón de las escamas, otro patrón por zonas con cuatro valores y otro patrón con un vector de salida diferente por cada escama que pueda ser utilizado para generar patrones en las escamas utilizándolo como entrada de otra textura.

Lo primero vamos a dividir el espacio de texturizado, para ello vamos a pensar en que motivo queremos hacer.

![Escama](Img/scales/escama.svg)

Si nos fijamos en la figura de arriba podemos hacernos a la idea que una función que eleve x a 2 puede servirnos mas a menos para dar forma al dibujo.

![Escamas](Img/scales/escamas.svg)

Ahora debemos pensar como podemos desfasar las líneas en horizontal, si dividimos el espacio con la función mod entre los parámetros de entrada de Anchura y Altura, sólo tendremos coordenadas en positivo. Pero si al resultado de mod le restamos los parámetros de Anchura y Altura en los ejes correspondientes crearemos un espacio de coordenadas tanto positivas como negativas. El espacio negativo en horizontal resultará siempre simétrico del espacio positivo, mientras que el espacio vertical negativo tendrá que ser igual que su homologo positivo pero reflejado horizontalmente.


Vamos a definir las entradas y salidas del sombreador, como entradas tenemos **Vector** para las coordenadas de texturas, **Height** y **Width** para el ancho y el alto, y los factores **F1** y **F2** que controlan la forma del redondeo y la altura de los puntos de unión entre escamas.

<span style="color:#23EF23;">surface</span> **Scales**(<span style="color:#2323EF;">vector</span> **Vector**=0,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">float</span> **Height**=1,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">float</span> **Width**=1, <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">float</span> **F1**=1,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#2323EF;">float</span> **F2**=2,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **Pattern**=0,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">float</span> **Zones**=0.25,<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#23EF23;">output</span> <span style="color:#2323EF;">vector</span> **Zones2**=0)<br>
{

A continuación dividimos el vector de texturizado, para crear el espacio con coordenadas negativas y positivas dividiremos con mod cada componente en trozos que midan el doble del ancho o alto, después restamos y nos quedará el siguiente espacio.

![Coordenadas](Img/scales/coords.svg)

También definiremos coordenadas **zonesX**, **zonesY**, **zonesZ** del doble de tamaño que nos permitirá diferenciar grupos de cuatro escamas.

<span style="color:#2323EF;">float</span>
 **coordX**=mod(**Vector.x**,2 * **Width**)-**Width**;<br>
<span style="color:#2323EF;">float</span> **zonesX**=mod(**Vector.x**,4 * **Width**)-**Width** * 2;<br>
<span style="color:#2323EF;">float</span> **coordY**=mod(**Vector.y**,2 * **Height**)-**Height**;<br>
<span style="color:#2323EF;">float</span> **zonesY**=mod(**Vector.y**,4 * **Height**)-**Height** *2;<br>
<span style="color:#2323EF;">float</span> **coordZ**=mod(**Vector.z**,2 * **Width**)-**Width**;<br>
<span style="color:#2323EF;">float</span> **zonesZ**=mod(**Vector.z**,4 * **Width**)-**Width** *2;<br>

Para que el dibujo siempre esté sobre la superficie a renderizar voy a proyectar siempre las pautas sobre un plano, como esta textura tendrá una altura y anchura, no puedo hacer que sea continua en tres planos de manera simultanea. Por ello voy a calcular cual es el plano más cercano (XY o ZY) y realizaré los cálculos oportunos.

Para ello voy a definir dos vectores **vectorX** y **vectorZ** para comparar los ángulos que forman con la normal de la cara a evaluar (la variable global **Ng**).

El ángulo que forman dos vectores es igual al arcoseno del producto escalar de los vectores dividido entre el producto de las longitudes de los mismos.

<span style="color:#2323EF;">vector</span> **vectorX**=vector(1,0,0);<br>
<span style="color:#2323EF;">vector</span> **vectorZ**=vector(0,0,1);


<span style="color:#2323EF;">float</span> **AngleX**=acos(dot(**vectorX**,abs(**Ng**))/(length(vectorX)*length(Ng)));<br>
<span style="color:#2323EF;">float</span> **AngleZ**=acos(dot(vectorZ,abs(**Ng**))/(length(**vectorZ**)*length(**Ng**)));

Una vez hallados los ángulos que forman, más adelante, elegiremos para proyectar el plano que forme un ángulo mayor respecto el vector normal de la cara.

Antes de proyectar sobre los planos definiremos unas nuevas coordenadas que comenzarán siendo iguales a las definidas anteriormente, más adelante realizaremos las variaciones necesarias en el segundo par de coordenadas conservando las primeras como referencia para saber en que punto del espacio nos encontramos (cuando hayamos realizado operaciones de simetría o similares).

<span style="color:#2323EF;">float</span> **coordY2**=**coordY**;<br>
<span style="color:#2323EF;">float</span> **coordX2**=**coordX**;<br>
<span style="color:#2323EF;">float</span> **coordZ2**=**coordZ**;

También definiremos el estado inicial del vector **Zones2** en cada uno de sus componentes, de momento dividimos el espacio en franjas del ancho y alto de una escama (pero rectas), más adelante iremos recortando o añadiendo zonas para que cada franja contenga una línea de sólo una escama de ancho.

Las coordenadas en X y Z serán el doble del ancho ya que veremos que más adelante la fórmula utilizada para dibujar la pauta hace que una escama ocupe el doble del ancho.

**Zones2.x**=(floor((**Vector.x**)/2/**Width**) * *Width**);    
**Zones2.y**=floor(**Vector.y**/**Height**) * **Height**;<br>
**Zones2.z**=(floor((**Vector.z**)/2/**Width**) * **Width**);

Abajo podemos ver como queda la salida de **Zones2.x** en este momento.

![Ejemplo de la división](Img/scales/zones2.x.png)

Vamos a hacer un desfase de filas, para ello moveremos las coordenadas de **Zones2.x** y **Zones2.z** siempre que nos encontremos en el coordenadas negativas en el **eje Y**.

<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY**<0)<br>
{<br>
&emsp;&emsp;**Zones2.x**=(floor((**Vector.x** + **Width**)/2/**Width**) * **Width**); <br>
**Zones2.z**=(floor((**Vector.z**)/2/**Width**) * **Width**);<br>
 }
    
En este punto la salida que arroja **Zones2.x** será la siguiente (El eje Z tendrá el mismo comportamiento).

![Desfase en X](Img/scales/zones2.x-2.png)

A partir de aquí elegimos el plano de trabajo **XY** y hacemos las modificaciones oportunas para crear un espacio con la simetría que nos interesa, después repetiremos aplicando en el plano **ZY** las mismas transformaciones.

<span style="color:#BF0300;font-weight:bolder">if</span> (**AngleX** > **AngleZ**)<br>
{  <br>

Como el dibujo será simétrico en el eje **X**, hacemos que las coordenadas que vamos a transformar (**coordX2**,**coordY2**,**coordZ2**) tengan el mismo valor aunque el espacio de referencia (**coordX**,**coordY**,**coordZ**) sea negativo en **X**.
          
&emsp;&emsp;**coordX2**=abs(coordX);<br>

También asignamos un valor en la variable **Zones** a todos los valores positivos en las coordenadas **ZonesX**.

&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**zonesX**>0)<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**Zones**=0.5;<br>       &emsp;&emsp;}

La salida Zones se verá de la siguiente forma:

![Salida de zones 1](Img/scales/zones.png)


A continuación vamos a hacer algunos cambios en la zona por debajo de la curva de la escama.

La fórmula con la que dibujaremos la escama será la siguiente:

![Fórmula de la escama](Img/scales/formula.svg)



&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY2**<(**F2** * **Height**/pow(**Width**,**F1**))*pow(**coordX2**,**F1**) <span style="color:#BF0300;font-weight:bolder">&&</span> **coordY2**>0)<br>
&emsp;&emsp;{<br>

Invertiremos las coordenadas en la zona representada en la imagen de abajo.

![Fórmula de la escama 2](Img/scales/formula-resultado.svg)

De esta forma esa parte se integrará con la escama de debajo.
&emsp;&emsp;&emsp;&emsp;**coordY2**=-1 * **coordY**;<br>

Después asignaremos a esa zona en **X** el valor que tenga la siguiente franja. Aclarando esa zona

![Recorte en el desfase en X](Img/scales/zones2.x-3.png)

&emsp;&emsp;&emsp;&emsp;**Zones2.x**=(floor((**Vector.x**+**Width**)/2/**Width**) * **Width**);<br> 

Por otro lado en el eje Y restamos el valor de la altura a **Zones2.y** para hacer que esa zona pertenezca a la fila de abajo formando el dibujo que vemos a continuación.

&emsp;&emsp;&emsp;&emsp;**Zones2.y**=floor(**Vector.y**/**Height**) * **Height**-**Height**;<br>
&emsp;&emsp;}

 ![Picos en eje Y positivo](Img/scales/zones2.y.png)

Ahora vamos a prestar atención a las zonas en las que las coordenadas en **Y** son negativas. En **X** restaremos la posición en **X** al ancho del cuadrante, de esta forma reflejaremos cada cuadrante en **X** usando la línea media del cuadrante como eje de simetría. Las coordenadas en **Y** serán iguales a restar a la altura el valor absoluto de la coordenada, de esta forma copiaremos el cuadrante superior pero volteado en **X**.

&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY2**<0)<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**coordX2**=**Width**-**coordX2**;<br>
&emsp;&emsp;&emsp;&emsp;**coordY2**=**Height**-abs(**coordY2**);<br>
            
En este paso asignaremos un valor a las zonas con una coordenada **X** mayor que el ancho o menor que el negativo del Ancho. Esta operación se aplicará también a la zona del espacio positivo en **Y** en el que invertimos las coordenadas de **Y**, a continuación podemos ver el resultado de salida de **Zones** en este momento. 
            
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**zonesX**<-**Width** || **zonesX**>**Width**)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=0.75;<br> 
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=1;           
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}

![Salida de zones](Img/scales/zones-2.png)

Ahora seguimos trabajando en en las coordenadas donde **coordY2** es negativo, y ahora vamos a actuar sobre la zona que queda por debajo de la curva de la escama.

![Fórmula de la escama 2](Img/scales/formula-resultado2.svg)

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY2**<(**F2** * **Height**/pow(**Width**,**F1**)) * pow(**coordX2**,**F1**))<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>

En esta zona las coordenadas en X serían iguales que en los cuadrantes en los que **Y** es positivo, por lo que reasignamos el valor inicial.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**coordX2**=abs(**coordX**);<br>

Al igual que sucedía en los cuadrantes con **Y** positiva, en esta zona invertimos el valor de **Y**.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**coordY2**=**-1** * **coordY**;<br>

También establecemos que esa zona tendrá el valor de la fila inferior en la variable **Zones2.y**

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones2.y**=floor(**Vector.y**/**Height**) * **Height**-**Height**;

El valor de salida de **Zones2-y** quedará de la siguiente manera:


![Picos en eje Y negativo](Img/scales/zones2.y-2.png)

Con esto la salida de **Zones2-y** queda terminada.

Ahora en función de la posición en las coordenadas **zonesX** modificaremos el valor de **Zones** y **Zones2.x**, quedando ambas salidas terminadas. Debajo podemos ver el resultado y la combinación de **Zones2.x** con **Zones2.y**, que produce un valor diferente para cada escama.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**zonesX**<0)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordX**>0)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones2.x**=(floor((**Vector.x**-**Width**)/2/**Width**) * **Width**);<br> 
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=0.25;<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordX**>0)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones2.x**=(floor((**Vector.x**-**Width**)/2/**Width**) * **Width**);<br> 
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=0.5;<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;}<br>

Salida de **Zones2.x**

![Zones2.x final](Img/scales/zones2.x-4.png)

Salida de **Zones2.x** y **Zones2.y** a la vez.

![Zones2.xy final](Img/scales/zones2.xy.png)

Salida de **Zones**

![Zones2.x final](Img/scales/zones-3.png)

Una vez hemos hecho todos los cálculos necesarios, empaquetamos las coordenadas en el **VectorN** y creamos un vector **VectorN2** en el que aplicaremos la fórmula descrita anteriormente en la coordenada **Y**.
Después escribimos en la variable **Pattern** la distancia entre ambos vectores. 

&emsp;&emsp;<span style="color:#2323EF;">vector</span> **VectorN**=<span style="color:#2323EF;">vector</span>(**coordX2**,**coordY2**,**coordZ2**);<br>
&emsp;&emsp;<span style="color:#2323EF;">vector</span> **VectorN2**=<span style="color:#2323EF;">vector</span>(**VectorN.x**,(**F2** * **Height**/pow(**Width**,**F1**)) * pow(**VectorN.x**,**F1**),**VectorN.z**);<br>
&emsp;&emsp;**Pattern**=distance(**VectorN**,**VectorN2**);<br>
}<br>

Podemos ver ahora la salida que muestra **Pattern**

![Salida de escamas](Img/scales/Pattern.png)

Con esto ya hemos terminado el shader en el plano XY, sólo nos queda repetir el proceso en el plano ZY.

<span style="color:#BF0300;font-weight:bolder">else</span><br>
{<br>
&emsp;&emsp;**coordZ2**=abs(**coordZ**);<br>
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**zonesZ**>0)<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**Zones**=0.5;<br>
&emsp;&emsp;}<br>
        
&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY**<(**F2** * **Height**/pow(**Width**,**F1**))*pow(**coordZ2**,**F1**) && **coordY**>0)<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**coordY2**=-1***coordY**;<br>
&emsp;&emsp;&emsp;&emsp;**Zones2.y**=floor(**Vector.y**/**Height**) * **Height**-**Height**;<br>
&emsp;&emsp;&emsp;&emsp;**Zones2.z**=(floor((**Vector.z**+**Width**)/2/**Width**) * **Width**);<br> 
&emsp;&emsp;}<br>

&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY2**<0)<br>
&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;**coordY2**=**Height**-abs(**coordY2**);<br>
&emsp;&emsp;&emsp;&emsp;**coordZ2**=**Width**-**coordZ2**;<br>

&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**zonesZ**<-**Width** || **zonesZ**>**Width**)<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=0.75;<br>
&emsp;&emsp;&emsp;&emsp; }<br>
&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span><br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=1;<br>
&emsp;&emsp;&emsp;&emsp;}<br>

&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordY2**<(**F2** * **Height**/pow(**Width**,**F1**)) * pow(**coordZ2**,**F1**))<br>
&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**coordZ2**=**coordZ**;<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**coordY2**=-1 * **coordY**;<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones2.y**=floor(**Vector.y**/**Height**) * **Height**-**Height**;<br>          
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**zonesZ**<0)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordZ**>0)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones2.z**=(floor((**Vector.z**-**Width**)/2/**Width**) * **Width**);<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=0.25;<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">else</span><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<span style="color:#BF0300;font-weight:bolder">if</span> (**coordZ**>0)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones2.z**=(floor((**Vector.z**-**Width**)/2/**Width**) * **Width**);<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**Zones**=0.5;<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;}<br>

<span style="color:#2323EF;">vector</span> **VectorN**=vector(**coordX2**,**coordY2**,**coordZ2**);<br>
<span style="color:#2323EF;">vector</span> **VectorN2**=vector(**VectorN.x**,(**F2** * **Height**/pow(**Width**,**F1**))*pow(**VectorN.z**,**F1**),**VectorN.z**);<br>
    **Pattern**=distance(**VectorN**,**VectorN2**);<br>
    }<br>

}

Aquí podemos ver el patrón cambiando parámetros e introduciendo ruido en las entradas.

![Escamas](Img/scales/Escamas.png)

![Escamas2](Img/scales/Escamas2.png)

Aquí podemos ver la salida Zonas con cuatro valores conectados a un color ramp constante.

![4 Zonas](Img/scales/Zonas.png)

Aquí tenemos la salida **Zones2** como vector de entrada de una textura Wave conectada a un color ramp que recorre todo el espectro HSV.

![Salida de Zonas 2](Img/scales/Zonas2.png)

Por último una aplicación de la textura en una escena

![Serpiente con piel procedural](Img/scales/serpiente.png)

