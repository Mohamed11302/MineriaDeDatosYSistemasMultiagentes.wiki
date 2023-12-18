# Hipótesis 1
Para información del proceso consultar [notebook]()

En conclusión ¿Se venden más vehículos eléctricos con respecto mejores sean sus características? A grandes rasgos, podríamos decir que sí, pero para ello primero habría que afinar la hipótesis ¿A qué nos referimos con mejores características? Porque si hablamos de si los compradores buscan cualquier coche que sea lo mejor en todas sus características, la respuesta sería un rotundo no. No obstante, si hacemos una particularización por sector y nos referimos a que los compradores buscan las mejores características que necesiten, entonces podremos decir sin temor a equivocarnos que sí.
En este análisis de datos hemos podido comprobar que, en su mayoría, los compradores eligen su coche en función de las características que más les interesan. Es cierto que hemos visto también que hay casos en los que la fama y la marca predomina sobre cualquier característica, pero en cualquier caso hablamos de casos concretos y no podríamos decir que esto rompa la con la media de compradores que solo se fijan en las características.




# Hipótesis 2
Para información del proceso consultar [notebook](https://github.com/Mohamed11302/MineriaDeDatosYSistemasMultiagentes/blob/Conclusiones_Hip%C3%B3tesis/Conclusiones_Hipotesis/H2_notebook.ipynb)

Con el propósito de hacer un trabajo más completo y demostrar la comprensión de todos los temas vistos en la asignatura a lo largo del cuatrimestre, decidimos aprovechas las etiquetas que incluye clustering a los datos (a todos los miembros de un mismo cluster les pone la misma etiqueta, siendo esta diferente para cada grupo). Dichas etiquetas nos han permitido implementar modelos de aprendizaje supervisado, concretamente de clasificación.
Planteamos seleccionar uno de los países de los que conocemos su número de coches vendidos cada año, pero no el precio de combustible, por ejemplo, China. Por tanto, este país estará excluido del clustering debido a que la tarjeta de datos de la que partimos para realizarlo contiene a los países de los que conocemos tanto el número de coches vendidos como los precios de carburantes. Con esta metodología evitamos cualquier tipo de data leakage.
Utilizamos la clasificación que nos proporciona el clustering Jerárquico, ya que los resultados obtenidos han resultado ser mejores. Específicamente, haciendo uso del dataframe con los datos del número de coches vendidos en cada país por año, que ahora además incluye una columna “etiqueta”, la cual es 1 si pertenece al grupo de países en los que se venden menos coches y 2 si pertenece a los que venden más coches.
Con este conjunto de datos podemos entrenar y validar un modelo sencillo de clasificación aplicando el algoritmo Gaussian Naive Bayes. Se encargará de clasificar los países de entrada en grupos de países en los que se venden pocos o muchos coches. Comprobamos que el modelo es bueno para predecir, en este caso la precisión es 1, por lo tanto, es un buen modelo.
Posteriormente a partir de los datos de coches vendidos por año en China, podemos clasificar este país en el grupo que vende menos o más coches. El modelo lo clasifica dentro de los que venden más. 
Como conclusión, podemos añadir que este modelo sería útil en el hipotético caso que algún empresario interesado estuviera pensando en que país sería rentable abrir un concesionario de coches eléctricos.



# Hipótesis 3
Para información del proceso consultar [notebook](https://github.com/Mohamed11302/MineriaDeDatosYSistemasMultiagentes/blob/Conclusiones_Hip%C3%B3tesis/Conclusiones_Hipotesis/H3_notebook.ipynb)

Una vez expuestos los resultados, podemos proceder a un análisis de los resultados. 
Si midiéramos los resultados por el valor obtenido por el error cuadrático medio, podríamos pensar que lo que hemos hecho da lugar a un modelo que es incapaz de predecir ningún dato.
Sin embargo, hay que pensar que los valores de las ventas con las que estamos tratando son muy grandes por lo que un valor grande no representa exactamente que el modelo sea poco fiable. Sin embargo, si podemos comparar los modelos entre sí en base a dicho valor. 
Primero, podemos ver la diferencia entre usar GridSearch y RandomizedSearch (con optuna no hemos obtenido el error para el mejor modelo), el error cuadrático medio que encontramos en GridSearch es mucho menor que en RandomizedSearch. Es algo que se puede considerar obvio, se puede explicar por el mayor tiempo de cómputo para crear este modelo, que al explorar más soluciones es capaz de encontrar mejores opciones, en GridSearch se han realizado 27000 iteraciones y en RandomizedSearch apenas 5000.
En segunda instancia, podemos comprobar lo fiable que es el modelo en base a los casos de prueba que se han generado para España, Alemania y Francia. 
Estos casos han sido generados en base a información encontrada en distintos medios de comunicación y, si bien son estimaciones en base a datos recopilados hasta el momento en el año (por ejemplo las ventas de coches desde enero hasta junio), puede servir como indicativo de lo fiable que es nuestro modelo.
En este caso, predomina DecissionTree, el cual vemos en los gráficos que se queda más cerca por lo general de la línea horizontal divisoria que representa el valor esperado para cada país. 
Además, sorprende el hecho de que kNN sea un modelo que genere un error porcentual absoluto medio tan elevado en comparación al resto de modelos. Es posible que se deba a las características irrelevantes para su entrenamiento, el precio de la luz, con apenas correlación puede haber sido un impedimento para obtener mejores resultados. Otro factor puede haber sido el problema de tener muchos países que venden muy pocas unidades de vehículos eléctricos, países como Grecia o Austria venden pocas unidades en comparación con Alemania o Francia, por extensión del terreno y por condiciones económicas. 
Sin embargo, debemos cuantificar estos valores, en la siguiente tabla, mostraremos otra métrica que es más comprensible para el usuario y que se puede combinar con el error cuadrático medio, en este caso el error porcentual absoluto medio.

Finalmente, hemos conseguido obtener un modelo con DecissionTree con un 17% de error. Puede parecer poco, pero tomando en consideración el proyecto propuesto, la poca cantidad de datos y la dificultad en su obtención, nos lleva a pensar que una empresa capaz de conseguir un dataset con mayores registros de ventas de coches y agregándole algunos datos más, sería capaz de obtener un buen modelo que le otorgue la información de cara a su planificación empresarial, tendrá una gran ventaja con sus rivales al saber el crecimiento del sector.

# Hipótesis 4
Para información del proceso consultar [notebook](https://github.com/Mohamed11302/MineriaDeDatosYSistemasMultiagentes/blob/Conclusiones_Hip%C3%B3tesis/Conclusiones_Hipotesis/H4_notebook.ipynb)

Posteriormente al estudio de las tres posibilidades presentadas más arriba, se consideró que la más acorde con lo que realmente sucedió es la ofrecida por el Clustering K-Means. No obstante, ni en esa solución ni en las demás hubo una clara relación entre los países clasificados como económicamente sobresalientes y aquellos destacados en ventas de vehículos no contaminantes, por lo que se llegó a la conclusión de que la hipótesis que venía intentándose contrastar debía rechazarse (a pesar de que inicialmente era lógico pensar que sería cierta). 

El conocimiento oculto que se desprende de todo lo comentado sobre la hipótesis es que aquellas potencias mundiales con mejores indicadores monetarios son partidarios de realizar inversiones en otros campos diferentes de la automoción eléctrica y sostenible.

Al poco tiempo de acabar el estudio realizado sobre la tarjeta de datos, se pensó en añadir una última comprobación. Echando un vistazo rápido sobre los datos referidos a la cantidad de coches que no usan la combustión a lo largo de los años manejados, surgieron algunas dudas sobre si realmente con el paso del tiempo había aparecido un incremento en las ventas de ellos o más bien todo lo contrario.
En concreto, se lanzó la hipótesis de que las ventas de vehículos eléctricos del año 2019 superaron a las de 2022. A partir de dicho momento, se trabajó para verificar si dicha afirmación era fruto de la mera casualidad (H0) o detrás existían razones de peso que tuvieran como consecuencia ese resultado (H1).

La primera idea que se tuvo fue evitar el uso del muestreo, dado que éste es recomendable para casos en los que se tenga una cantidad tan ingente de datos que suponga un verdadero reto su manejo, algo que para nada ocurría en nuestro dataset (no obstante, se probó de igual forma esa técnica sobre él, confirmando las sospechas de su mejorable funcionamiento). 

![image](https://github.com/Mohamed11302/MineriaDeDatosYSistemasMultiagentes/assets/92224831/fb915fcb-2209-4634-953d-7e58d08b6063)

Finalmente, y con un grado de garantía del 95%, ciertas conclusiones fueron extraídas. A pesar de que la media de coches vendidos en 2019 sea mayor que la de 2022, la de ambos se sitúa en una zona central del intervalo de confianza del otro. Además, dichos intervalos son bastante similares, de manera que casi podría realizarse una perfecta superposición. 

El estudio terminó tras la ejecución de la prueba “T de Student” (manejamos dos años diferentes y sus varianzas son distintas) a través del método ttest_ind() proporcionado por Scipy. El p-value obtenido es muy alto como para considerar lo ocurrido estadísticamente significativo, así que al ser improbable que no haya sucedido por casualidad, se rechaza la hipótesis alternativa formulada inicialmente como H1 y se acepta la nula (H0).


