
# Introducción

A continuación se expondrán los objetivos principales de este trabajo, así como
el planteamiento del abordaje hacia dichos objetivos.

## La discriminación de precios
En Economía, se denomina **discriminación de precios** al acto de un vendedor
de cobrar distintos precios a consumidores por un mismo producto. La palabra
discriminación quizás pueda inducir a pensar en "ilegal", pero lo cierto es
que en absoluto (salvo excesivos casos) hay ilegalidad en este acto.
Distinguimos tres grados de discriminación de precio:

* **Tercer grado**: Es la más usual. Reside en cobrar distinto precio en
	función del grupo de consumidor. Es decir, tenemos discriminación de tercer
	grado cuando, por ejemplo, cobramos la entrada a un museo según seas
	estudiante, niño/a, jubilado/a, etc.
* **Segundo grado**: Tiene lugar cuando es el propio consumidor el que se
	selecciona.  ¿Cómo es posible que un consumidor, pudiendo elegir, no elija el
	grupo más barato? Un ejemplo que contesta a esto ocurre con los descuentos
	por cantidad, ya que no siempre queremos la mayor de las cantidades a
	comprar.
* **Primer grado**: Es el principal en el que nos vamos a centrar. Se le llama
	también **discriminación perfecta**, y está basada en cobrar un precio
	distinto a un consumidor específico, con el fin de maximizar la ganancia en
	caso de venderle a dicha persona nuestro producto. Un ejemplo de esto podría
	ser un casero que nos suba el alquiler a sabiendas de que queremos estar en
	este piso; o bien un único médico de un pueblo, que sabe que es el único
	recurso para la salud de estos habitantes.

Acabamos de profundizar en el concepto de discriminación de precios con el
objetivo de responder a la siguiente pregunta, que es la temática de este
trabajo:

## La pregunta

>**¿Las aerolíneas principales del mercado aplican discriminación de precios de
primer grado a sus usuarios de Internet?**

Que nos aplican los otros dos grados ya sabemos que es cierto: Elegir viajar en
clase business, tener descuentos por número de billetes, etc. son ejemplos de
dichos grados. Sin embargo, como bien indica la pregunta principal, vamos a
centrarnos en el primer grado.

En otras palabras, si bien está claro que una aerolínea va a subir/bajar el
billete de un vuelo en función de distintos análisis de mercado (de entre los
cuales iremos viendo que Internet influye bastante y en su mayoría), la
duda queda en el ámbito personal. Si al lector no le ha ocurrido lo siguiente,
es probable que conozca a alguien que sí: Llevas x días vigilando un vuelo
para tus vacaciones, intentando coordinar las horas de salida y llegada con
el resto de compañeros de viaje, comparando precios, buscando nuevas ofertas...
y finalmente te decides por comprar ya. Vas a buscar por enésima y última vez
tu vuelo y... ¡Sorpresa! De repente acaban de subirte el precio.

A veces a la aerolínea le sale mal este movimiento: eres bastante testarudo
y al final consigues otro vuelo en otra compañía. Sin embargo, la mayoría
de veces acabamos cediendo, porque probablemente siga siendo la mejor opción. Es
ahí cuando triunfa este primer grado. Acaban de apropiarse de casi todo nuestro
excedente por este vuelo. ¿Es esto casualidad? ¿Tuvimos la mala suerte de
comprar justo cuando fluctuó el precio o, efectivamente, tuvimos que haber
navegado las (n-1) veces anteriores en modo de incógnito?

## Investigaciones anteriores

El primer paso de una investigación consiste en ver si la respuesta ya está
argumentada. Por supuesto, dado que esto no es un trabajo bibliográfico,
se muestra a continuación que hay duda en este tema. De todas las noticias
que intentan dar luz a nuestra pregunta, vamos a ver los dos polos opuestos.

En un primer lugar, TheSun (periódico de UK) nos dice que **no**: Nos introduce
una explicación a lo que son las **cookies** (de las que hablaremos más tarde)
y entrevistan a otros reporteros que investigaron en el asunto. Hicieron la
prueba por su cuenta y concluyeron:

>"We put it to the test and found... that it doesn't make a difference"

Por último nos traen una serie de consejos para hacer nuestro vuelos más
baratos como premio de consolación.

Ahora vamos con Time, que contesta a la pregunta con un **sí**: 
William McGee, un asesor de aeronáutica, realizó un estudio junto a un
equipo. Buscaron mismos vuelos en nueve aerolíneas diferentes con dos
navegadores: uno con sus cookies intactas, el otro permitiendo el uso
en todas. 

>"McGee found that 59% of the times when the searches differed, the fares were
higher on the scrubbed browser — the browser with no search history"

¿Cuál es el problema entonces, si ya tenemos respaldo científico sobre esta
pregunta? Ocurre que el total de búsquedas fue de 379. McGee se juntó con
un equipo de investigación para realizar "a mano" todas esas búsquedas.
Son bastantes cuando hablamos de "a mano", pero insuficientes para respaldar
una respuesta.

## Objetivo del trabajo

Aquí es donde entra este trabajo. Ya sabemos qué queremos demostrar, y este
es el esquema a seguir para acercarnos a la respuesta:

* **Leer sobre qué afirman las aerolíneas al respecto**. Fijaremos el marco de
investigación en algunas de ellas.
* Con nuestras aerolíneas objetivo, **analizar el tráfico que intercambiamos
en un proceso normal y habitual de búsqueda de vuelos**. Esto nos dará una
idea sobre qué mensajes (y qué campos del mismo) en dicho proceso son clave para
quizás inducir a discriminación de primer grado.
* **Implementar una librería** que realice de forma automatizada las
peticiones que hemos destacado del punto anterior. Diferenciaremos
las distintas formas de poder realizar la búsqueda en lo que respecta a
privacidad.
* Con las respuestas recibidas, mejorar la librería para que pueda parsear
los datos objetivo de las peticiones (es decir, guardar el precio y detalles
del vuelo). Básicamente **vamos a implementar una Araña Web (o *spider*) de
búsquedas de vuelos**.
* **Recopilar todos los datos obtenidos y sacar conclusiones**.

 


