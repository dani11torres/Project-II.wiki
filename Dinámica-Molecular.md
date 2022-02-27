# **Dinámica Molecular.**


El acontecimiento de la famosa caída de la manzana sobre la cabeza de Isaac Newton, sea este un acontecimiento verídico o no, es la imagen que tenemos sobre una nueva manera de entender la naturaleza, que propiciaría la aparición en la década de 1680 de las ecuaciones del movimiento clásico.
La ecuación principal de este mundo clásico o Newtoniano vendría dada por su segunda ley:

''La fuerza neta aplicada sobre un cuerpo es proporcional a la aceleración que adquiere dicho cuerpo.''
O simplemente:

<img src="https://render.githubusercontent.com/render/math?math=\sum \overrightarrow{F}=\sum m\overrightarrow{a}
">



La supercomputación aplicada a la biología molecular  está permitiendo entender cómo funciona la vida a nivel molecular, revolucionando la visión que tenemos sobre los seres vivos, impulsándose así campos como el de la Química Computacional y las metodologías dentro del mismo, como por ejemplo la empleada en el presente trabajo: la Dinámica Molecular (MD).  La MD puede definirse como un tipo  de simulación computacional que permite analizar el comportamiento o evolución de un conjunto limitado de moléculas a lo largo de un periodo de tiempo, calculando las fuerzas entre los átomos que lo conforman mediante las ecuaciones del movimiento de Newton. La MD ha experimentado una gran evolución desde su descubrimiento, hace aproximadamente 50 años, gracias al desarrollo, en paralelo, de la supercomputación.

La asombrosa importancia de esta metodología se ha reconocido con el premio Nobel de Química de 2013 a Martin Karplus, Michael Levitt y Arieh Warshel. Operacionalmente, consiste en la resolución numérica de las ecuaciones clásicas del movimiento para desarrollar un sistema constituído por  muchos cuerpos que evoluciona con el tiempo.









La aplicación de la mecánica Newtoniana a los sistemas moleculares se basa en dos supuestos principales. La primera suposición es la aplicabilidad de un campo de fuerzas, que no es más que la suma de distintas contribuciones: enlaces, diedros, ángulos, interacciones de Van der Waals e interacciones electrostáticas. Estos campos de fuerzas vienen descritos a través de un potencial **V**. Los campos de fuerza comunes se basan en modelos que tratan a los átomos como esferas y los enlaces como osciladores, descomponiendo la energía potencial total en términos independientes. La segunda suposición es la aplicabilidad de la segunda ley de Newton en la simulación de dinámica.

Para un sistema aislado de N partículas tenemos que la fuerza que experimenta un átomo _i_ es:
<img src="https://render.githubusercontent.com/render/math?math=\overrightarrow{F_{i}}=\frac{\partial \overrightarrow{p_{i}}}{\partial t},  \; \; \;  i=1,2,...,N-1,N
">

<img src="https://render.githubusercontent.com/render/math?math=\overrightarrow{p_{i}}
">

Donde <img src="https://render.githubusercontent.com/render/math?math=\overrightarrow{p_{i}}
"> es el momento lineal de la partícula _i-ésima_, _N_ el número de partículas del sistema y Donde <img src="https://render.githubusercontent.com/render/math?math=\overrightarrow{F_{i}}
">  es la fuerza para la partícula \textit{i-ésima}. Al tratarse de un sistema conservativo, vendrá expresada por el gradiente del potencial:

<img src="https://render.githubusercontent.com/render/math?math=\overrightarrow{F}=-\overrightarrow{\nabla}V
">


  _V_ es una función potencial semiempírica, la cual define el campo de fuerzas. Consta de un conjunto de expresiones matemáticas y parámetros que dictarán las fuerzas de interacción entre las distintas partículas del sistema.
 
En las componentes que constituyen los campos de fuerzas podemos distinguir dos grupos: los **términos enlazantes** que rigen el comportamiento de átomos unidos a una distancia de no más de tres enlaces covalentes, y los **términos no enlazantes** que describen las  interacciones  que tienen lugar entre  átomos en los que existe una separación superior a cuatro enlaces como pueden ser interacciones de tipo electrostática y  de  Van der Waals.


<img src="https://render.githubusercontent.com/render/math?math=V=\overbrace{\sum_{enlaces}K_{r}(r-r_{eq})^{2}}^{{1}}+
\overbrace{\sum_{angulos}K_{\theta}(\theta-\theta_{eq})^{2}}^{{2}}+
\overbrace{\sum_{dihedros}\frac{V_{N}}{2}[1+(cos(n\varphi + \delta_{n}))]}^{{3}}+  \nonumber \\  
\underbrace{\sum_{i} \sum_{i<j}[4\varepsilon_{ij}(\frac{\sigma_{ij}^{12}}{r_{ij}^{12}}-\frac{\sigma_{ij}^{6}}{r_{ij}^{6}})+\frac{q_{i}q_{j}}{\varepsilon_{0}4\pi r_{ij}}]}_{{4}} 
">
  

+La contribución \textbf{1} hace referencia a la tensión de enlace. Existen diferentes aproximaciones para representar el perfil de energía dependiendo del comportamiento armónico o anarmónico (donde se suele recurrir a un potencial de Morse). No obstante, raras veces los enlaces se desvían significativamente de sus valores de equilibrio por lo que se emplea el comportamiento armónico del sistema donde la distorsión de enlace se puede describir mediante el oscilador armónico de Hooke, con $K_{r}$ la constante de fuerza, \textit{r} es la distancia de enlace y $r_{eq}$ el valor de equilibrio\autocite{BuerenCalabuig2014}. 

+ La contribución \textbf{2} representa la vibración del ángulo entre tres átomos; que puede ser representado de forma sencilla, al igual que en el caso anterior, por un potencial armónico tipo Hooke donde $K_{\theta}$ es la constante de enlace, $\theta$ es el ángulo de enlace y $\theta_{eq}$ el ángulo de equilibrio\autocite{BuerenCalabuig2014}. 

+ La contribución \textbf{3} se refiere a los diedros, donde existen dos tipos: interacciones propias (dadas por el ángulo diedro que se forma entre cuatro átomos) e impropias (utilizadas para forzar a determinados átomos a mantenerse en el plano generado por otros tres). A diferencia de los anteriores, presentan una periodicidad que obliga a expresar sus perfiles energéticos como series de Fourier. $V_{n}$ es la constante de fuerza asociada al término n-ésimo, n es la orden del término de la serie, $\phi$ es el ángulo diedro y $\delta$ la fase. 

+ Finalmente, la contribución \textbf{4} expresa los términos no enlazantes, los cuales tienden asintóticamente a cero a medida que aumenta la distancia:


+Interacciones electrostáticas:
<img src="https://render.githubusercontent.com/render/math?math=\sum_{i} \sum_{i<j} \frac{q_{i}q_{j}}{\varepsilon_{0}4\pi r_{ij}}
">


Se expresan mediante la ley de Coulomb. La distribución de carga de una molécula es representada utilizando cargas puntuales, normalmente centradas en los núcleos, las cuales han sido optimizadas para reproducir las propiedades electrostáticas de la misma. Donde $q_{i}$ y $q_{j}$ son las cargas puntuales de cada átomo, $r_{ij}$ la distancia entre átomos y $\varepsilon_{0}$ es la constante dieléctrica del medio\autocite{BuerenCalabuig2014}. 

    \item Interacciones de Van der Waals:
\begin{equation}
\sum_{i} \sum_{i<j}4\varepsilon_{ij}(\frac{\sigma_{ij}^{12}}{r_{ij}^{12}}-\frac{\sigma_{ij}^{6}}{r_{ij}^{6}})
\end{equation}

Donde se expresa una contribución de dos fuerzas, una repulsiva para distancias cortas entre átomos y otra atractiva para distancias mayores. La expresión más utilizada para calcular este término es el potencial de Lennard-Jones, donde el término de repulsión depende de la doceava potencia de la distancia entre átomos y el término de atracción depende de la sexta potencia de la distancia\autocite{Frechin2008}. $\sigma_{ij}$  indica cual debe ser la distancia entre partículas para que la interacción sea nula y  $\varepsilon_{ij}$  la fuerza de esta; pueden obtenerse por coeficientes del virial en fase gaseosa y medidas de viscosidad;  son constantes para cada par de átomos y están relacionados con sus radios de Van der Waals y durezas. $r_{ij}$ es la distancia entre ellos\autocite{BuerenCalabuig2014}.
\end{itemize}
\end{itemize}

Para minimizar los efectos que se producen en los bordes de un sistema finito en fase condensada se suele recurrir a las condiciones periódicas de contorno (PBC, de sus siglas en inglés \textit{Periodic boundary condition}). Mediante ellas, los átomos del sistema se incluyen dentro de una caja tridimensional, la cual estará rodeada de réplicas idénticas de si misma en todas las direcciones del espacio. Durante la simulación, cuando una molécula se mueve en la caja central, su imagen periódica en cada una de las otras cajas se moverá exactamente con la misma orientación y de la misma manera. Por tanto, si una molécula abandona la caja central, una de sus imágenes entrará por la cara opuesta de la misma. Cuando se usen PBC (o en sistemas muy grandes), el cálculo de las interacciones no enlazantes sería muy costoso computacionalmente, ya que implicará el cálculo de todas las interacciones entre pares atómicos posibles. Por este motivo, se suelen realizar algunas restricciones. Las más comunes son:
\begin{itemize}
    \item Convergencia de las interacciones. Se calculan sólo las interacciones entre partículas incluidas dentro de un cierto radio (\textit{cut-off}). Aunque esta estrategia reduce en gran medida el número de interacciones a calcular conlleva ciertos problemas en sistemas cargados donde el decaimiento de la energía con la distancia es muy lento. Se pueden llevar a cabo algunas medidas para suavizar esta discontinuidad (\textit{switching} o asignación de grupos cargados)\autocite{Lindahl2019,Gunsteren1996}.
    \item Interacciones de largo-alcance. Se utilizan métodos para introducir el efecto de las interacciones electrostáticas de larga distancia dentro del cálculo, siendo el método de Ewald (PME) el más empleado\autocite{Essmann1995}.
\end{itemize}
Utilizando los parámetros que definen todas las interacciones del sistema se calcula la fuerza que actúa sobre cada átomo, obteniendo la trayectoria de cada uno de ellos mediante la integración de las ecuaciones de movimiento de Newton, empleando intervalos de tiempo (\textit{time steps}) muy pequeños (del orden de 1 o 2 fs). Existen diversos algoritmos de integración numérica de las ecuaciones de Newton, como por ejemplo el de Verlet, Beeman o \textit{leap-frog}, donde las posiciones y las propiedades dinámicas se aproximan mediante una expansión en serie de Taylor\autocite{BuerenCalabuig2014}:
\begin{equation}
x_{i}(t=\Delta t)=x_{i}(t)+\frac{\Delta x}{\Delta t}+\frac{\Delta^{2} x}{2 \Delta t ^{2}}
\end{equation}
Donde \textit{r} son las posiciones y \textit{v} las velocidades. Estos algoritmos se basan en el cálculo de las posiciones y aceleraciones de los átomos a un tiempo \textit{t+$\Delta t$} a partir de las fuerzas que actúan sobre ellos en un tiempo anterior \textit{t}, donde son conocidas. 




Es, por tanto, necesario definir unas condiciones iniciales. En el caso de las velocidades, estas se suelen obtener a partir de una distribución de Maxwell-Boltzmann para la temperatura de simulación, recalculándose a cada paso utilizando el potencial obtenido con el campo de fuerzas. El tiempo de integración (paso de tiempo), jugará un aspecto fundamental a la hora de ejecutar la simulación, siendo el más empleado el de 2 fs.