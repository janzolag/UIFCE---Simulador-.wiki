Objetivo: Determinar los modelos matemáticos que se usan en las asignaturas de fundamentación obligatorias de economía, con el fin de desarrollar un simulador diseñado en Python que permita a los profesores y estudiantes usar los modelos de forma interactiva. Para esto se investigarán los principales modelos utilizados en las asignaturas de Macroeconomía 1, 2 y 3, al igual que en microeconomía 1. Con el fin de entender cual su potencial aplicación,  generar un uso sencillo y acorde a las asignaturas.


fundamentación:
¿Por qué es necesario tener un sistema integral de simulación aplicado a la macroeconomía?

Desde el área disciplinar de economía especialmente de la la rama de la Macroeconomía, existen modelos usados en clase que son necesarios para entender los shocks y las fluctuaciones del mercado en el corto plazo, desde esta visión es importante generar modelos dinámicos para evaluar el impacto  de decisiones políticas. ¿Qué modelos pueden simularse y además ser útiles para las dinámicas de la clase y generar un mejor entendimiento? 

Macroeconomía:

En la primera parte del curso macroeconomía 1 estudiamos el corto plazo y cómo esto explica la conducta agregada sobre el principio de la demanda efectiva.  Para esto usamos 4 modelos fundamentales. 


Modelo Keynesiano (Gasto - Ingreso):

Este modelo de gasto agregado es usado para estudiar el equilibrio macroeconómico en el mercado de bienes con precios fijos. (Asumiendo que las empresas producen exactamente la cantidad de bienes demandados a un nivel de precios dados):






Para esto usamos la fórmula:  


: Demanda agregada. 
: Consumo.
:  Inversión autónoma.
: Gasto público autónoma.

La función de consumo keynesiana con impuestos proporcionales está dada por:

 

 : Representa el consumo autónomo .
: Es la propensión marginal a consumir con C entre ( 0, 1 ).
 :  Tasa impositiva también está entre ( 0 , 1).
 : Es el ingreso.

Después sustituimos la función consumo en la demanda agregada se obtiene:



Usando la condición de equilibrio del mercado DA = Y  (el total producido por las empresas es la demanda agregada del mercado), tenemos que la producción de equilibrio estará definida por:

: Representa el gasto autónomo agregado.
Cabe resaltar que las variables son exógenas en este modelo.




Modelo IS - LM  en la economía Cerrada:

El modelo IS-LM, se enfoca principalmente en cómo interactúan los mercados de bienes (IS) y el mercado de dinero (LM) , determinando de manera conjunta la tasa de interés real o nominal (r), y el nivel de producción Y, en el corto plazo.
: Mercado de bienes.
:Mercado de dinero.
: Tasa de interés (nominal o real)

La curva IS incorpora la sensibilidad de la inversión privada a la tasa de interés mediante la función: 
  
: Tasa de interés:
: Sensibilidad de inversión privada.
Para esto b tiene que ser mayor a cero.

Con esta función podemos medir cómo va a influir sobre la inversión en una economía ante los cambios de la tasa de interés. Dejando como resultado:


: Ingreso
: Representa el consumo autónomo .
: Es la propensión marginal a consumir.
 :  Tasa impositiva también está entre ( 0 , 1).
: Ingreso después de impuestos.
: Tasa de interés (nominal o real).
: Gasto público autónoma.
:  Inversión autónoma.
: Sensibilidad de la inversión.





Despejando la tasa de interés r de la fórmula obtenemos:


: Representa el gasto autónomo agregado.

Bajo este supuesto y reemplazando en la fórmula vemos en la (IS) que tener una menor tasa de interés reduce el costo del capital y estimula la inversión.
Al mismo tiempo si hay un efecto de equilibrio en el cual la oferta de dinero se equipara a la demanda de dinero.


: Oferta monetaria nominal.
: Nivel General de precios.
: Poder de compra real de la cantidad dinero existente en la economía.
: Sensibilidad de la demanda de dinero, según ingresos.
: Sensibilidad de la demanda, según tasa de interés.


 En la clase de Macroeconomía se igualan ambas curvas (IS y LM) y se determina el punto de equilibrio en la intersección entre ambas:




Las clases en las que se enseña el modelo IS-LM se usa para mostrar el corto plazo y cómo reacciona una economía a diferentes casos de políticas económicas.
Por esto un modelo interactivo en español puede ser muy útil en las clases de Macroeconomía tanto por el profesor como por los estudiantes.
 
      
Modelo Mundell-Fleming (IS-LM-BP):

En economía abierta el modelo Mundell-Fleming continua el modelo IS-LM pero lo hace en una economía o país adicionando la Balanza de Pagos (BP) y el tipo de cambio.

Las curvas IS ahora incluye las Exportaciones netas denominadas con (NX) esto asumiendo la condición de Marshall-Lerner).

   

 : Exportaciones Netas
: Exportaciones autónomas.
: Sensibilidad al tipo de cambio (reactividad).
 : Tipo de cambio
: Propensión marginal a importar
: PIB


Modelo de la Oferta Agregada y Demanda Agregada (DA - OA): 

El modelo DA-OA representa la interacción de los mercados con un nivel general de precios (P), esto permite determinar los impactos y desequilibrios de corto plazo, para su transición de ajuste estructural de largo plazo.

La Demanda Agregada o DA está determinada por la IS-LM al derivar los niveles de precios.
Por ejemplo, cuando hay un incremento en P se reduce la cantidad real de dinero de la economía, esto hace que la curva LM se desplace a la izquierda, también eleva la tasa de interés	 y contrae la inversión, por lo anterior la curva DA tiene pendiente negativa (en el plano (Y, P)).



Por otro lado la OA se mide en el Corto Plazo (OACP), por lo que se tiene como supuesto la rigidez de la nominalidad (tanto en precios como en salarios):



: Nivel de precios esperados.
: Producto potencial.
: Flexibilidad de precios.

Con la anterior ecuación vemos como en el largo plazo la oferta agregada se vuelve vertical bajo el supuesto de pleno empleo (), eliminamos una variable y las variaciones del modelo caen sobre la tecnología y los factores productivos.

Modelo Neoclásico de Crecimiento de Solow-Swan


El modelo de Solow-swan es el modelo fundamental de macroeconomía 3 al estudiar el comportamiento de una economía con las variables agregadas: acumulación de capital, el crecimiento demográfico y el progreso tecnológico, todo en el largo plazo.
Comienza con una función Cobb-Douglas con rendimientos constantes:



: Capital
: Trabajo
: Efectividad trabajo (tecnología)
: Está entre 0 y 1  (Representa la elasticidad del producto respecto al capital)



Ecuación del movimiento de capital:




: Tasa de ahorro 
: Tasa de Crecimiento poblacional
: Es la Tasa de progreso tecnológico
: Depreciación del capital

El ahorro tambien se entiende como inversión directa al sistema:

por eso cuando el estado estacionario “”, la depreciación iguala la inversión efectiva.





: Capital de estado estacionario.




: Producto en estado estacionario.





Ahora para maximizar el consumo por trabajador efectivo usamos la Regla de Oro de acumulación de capital , Esto bajo el estado estacionario con la formula:



: Consumo óptimo.

Esta ecuación se iguala a productividad marginal del capital con depreciación ampliada:



: Productividad marginal del capital a la tasa de depreciación ampliada.

La anterior ecuación demuestra que, analizando la tasa de ahorro que maximiza el consumo, es exactamente igual a la participación del capital en el ingreso.


: tasa de ahorro que maximiza el consumo.

Modelo de Insumo-Producto de Leontief:
Este modelo se enfoca en analizar la interdependencia entre los diferentes sectores de una economía, determinando el nivel de producción total necesario para satisfacer tanto la demanda intermedia de insumos entre agentes como la demanda final del mercado.
Para esto se utiliza la condición fundamental de equilibrio donde la producción total de la economía cubre las ventas intermedias y la demanda final:

:  Producción total de la economía.
: coeficientes de insumo-producto.
:Demanda final autónoma.

A está compuesta por elementos , que representan la cantidad de insumo del sector i requerida para producir una unidad del bien en el sector j: 



:Cantidad de producto del sector i utilizado como insumo por el sector j.
Producción total del sector.

Agrupamos la producción las condiciones de equilibrio y factorizamos la matriz identidad.


: Matriz identidad.

La producción de equilibrio está dada al multiplicar la inversa de la leontief.



:  Matriz inversa de la Leontief.



Viabilidad:

Para el estudio de la Economía, desde la creación de los principales modelos, ha estado bajo la misma línea académica: Explicar la fórmula base con su construcción, supuestos, limitaciones, etc; Posteriormente su graficación para entender interacciones de las fórmulas que intentan explicar las los comportamientos de la sociedad. Sin embargo, las clases se tornan pausadas mientras que el profesor dibuja a mano las curvas o variaciones del mercado al modificar una variable, o dejando a la imaginación del estudiante como varían los modelos, dejando una asimetría de entendimiento entre los alumnos. Es por esto que es importante como la Unidad Informática de Ciencias Económicas preguntarnos porque no hay herramientas que compaginan las necesidades de nuestras asignaturas ante un mundo que ha visto un impulso de la capacidad educativa con la tecnología.

 Antecedentes: Si bien existen simuladores económicos en internet, no hay un simulador integral que reúna las necesidades de una materia como Macroeconomía 1, solo se enfocan en modelos específicos, sumado a las barreras de idioma que presentan estos simuladores, al estar en Alemán o lenguas asiáticas, se vuelven menos atractivas para los profesores.

Si bien un simulador integral que sea aplicable a toda la carrera presenta un reto gigante, se encontró en el análisis de esta investigación, la experiencia propia y consejo de estudiantes que ya han visto varias asignaturas de la carrera es muy similar, no es necesario simular todos los modelos, ya que asignaturas como Microeconomía tienen modelos que se permiten explicar de manera muy sencilla con los medios tradicionales de marcador y tablero como el caso de la Leontief.

Es por lo anterior que, el enfoque de este simulador será la Macroeconomía, modelos en los cuales la variación requiere un mayor tiempo para la explicación y entendimiento, y desde el cual podemos explorar la posibilidad de implementar un simulador con rigor matemático que sea atractivo para los profesores a la hora de dictar sus clases después de recibir correcta capacitación. 

