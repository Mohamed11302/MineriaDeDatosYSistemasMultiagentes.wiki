## Introducción del Proyecto

Esta es la wiki oficial del repositorio MineriaDeDatosYSistemasMultiagentes. En ella se encontrará la información relacionada con el proyecto que conllevará el **desarrollo de un proceso KDD** para la asignatura Minería de Datos. Además, en la asignatura Sistemas Multiagentes desarrollaremos funciones relacionadas con el proceso KDD.

Los vehículos eléctricos han surgido con fuerza en los últimos años, principalmente debido a su colaboración con el medio ambiente. Estos vehículos utilizan una fuente energética que no contamina como la electricidad para cargar sus baterías, al contrario que otros coches de combustión que necesitan diésel o gasolina. 

Es necesario expandir su uso a lo largo del mundo y en este trabajo queremos encontrar información mediante un proceso KDD sobre los diferentes motivos que pueden llevar a un comprador a decantarse por el vehículo eléctrico, esta información podría ser de utilidad para gobiernos o empresas que quieran ayudar al medio ambiente mediante la mejora de las características que buscan los conductores. 

## Tecnologías Utilizadas

* Python
* MySQL
* Docker

## Limpieza y transformación de dataframes 

En todos los dataframes hemos tenido que estandarizar ciertos datos que serían de uso común, como es el caso de los países. Hemos elegido como idioma común el inglés, de manera que el nombre de los países deberá traducirse al inglés en caso de ser necesario. Además, cada dataframe en concreto ha tenido su proceso de limpieza y estandarización particular: 

* **Data_CO2:** Se han limpiado los datos relacionados con la emisión de CO2 con el objetivo de mantener exclusivamente los que están dentro de nuestro alcance, es decir, los comprendidos entre 2015 y 2023. Además, se han eliminado las ultimas líneas, ya que contenían información irrelevante en nuestro caso, porque se trataba de datos globales en lugar de clasificados por países. Finalmente, conseguimos los datos de CO2 emitidos por país y por año. 

* **Electricity_car_data_clean:** Este dataframe contiene la información de todos los vehículos eléctricos a la venta en los últimos tiempos, es decir, no contamos con los vehículos eléctricos de todos los tiempos pues hay muchos que llevan sin fabricarse mucho tiempo, solo hemos tenido en cuenta los actuales. Esto es debido a que hemos usado el api de Kaggle, lo cual nos ha ahorrado problemas de datos nulos o mal recogidos por el webscrapping; y no es un dataframe que venga dado por años, con lo que no hemos tenido que ajustarlo. 

* **Electricity_all_countries:** El conjunto de “Electricity_all_countries”, contiene datos relativos al coste de la electricidad por megavatio/hora. Al contener los datos de cada país por meses y nuestro alcance estar definido en años, hemos decidido hacer la limpieza calculando la media del precio por año. De esta forma, conseguimos obtener los precios de la electricidad por megavatio/hora clasificados por país y año.  

* **Gasoline_Diesel_prices:** Este dataframe contiene los precios de la gasolina y diésel en los países que mencionamos en nuestro alcance durante los años comprendidos entre 2015 y 2023. Ha sido necesaria una limpieza pues al haber utilizado la técnica de webscrapping, algunos caracteres estaban codificados en utf-16 mientras que nuestra bbdd está en utf-8, causando incompatibilidades con el resto. Hemos eliminado estos caracteres y cambiado el tipo de datos a los caracteres numéricos.

* **Level_Of_Studies:** En este dataframe tenemos el nivel de estudios por países, indicando el máximo nivel de estudios en porcentaje de la población. Hemos eliminado columnas que no podremos diferenciar, en este caso la distinción entre hombres y mujeres en sus estudios, ya que no sabemos el sexo del comprador de un vehículo.  
  Hemos eliminado el símbolo de porcentaje que aparecía y hemos transformado los valores de las columnas a enteros para poder trabajar de manera más fácil.  
  Por último, se ha transformado el nombre de las columnas eliminando el carácter ‘__’ que aparecía al final del nombre de las columnas.

* **Model_Per_Year:** La primera tarea que se tuvo que realizar fue la de establecer un valor común para los nulos. En el conjunto de datos, este tipo de valores aparecen representados tanto por el símbolo ‘-’ como por ‘N/A’. A continuación, eliminamos el separador de millares que contenían los números porque obligaba a que el tipo de datos fuera ‘category’ cuando, en realidad, estábamos interesados en que fuesen de un tipo de dato numérico. En este caso concreto, como la página web donde se han obtenido los datos es estadounidense, utilizaban la coma. Además, descubrimos que, para algunos modelos en un país y año determinados, el número de unidades vendidas era negativo. Como no tiene sentido, decidimos sustituirlos por nulos. 

  Existe una columna denominada PowerTrain que indica el tipo de motor que utiliza el modelo. Sin embargo, el nivel de granularidad utilizado es mayor al que necesitamos para comprobar la hipótesis. Por ejemplo, la clasificación diferenciaba entre híbrido enchufable e híbrido no enchufable, pero nosotros los tratamos como eléctricos.  Es por ello que decidimos crear una nueva columna denominada “isEv” que indicase si el modelo es eléctrico o no. 

  Por último, decidimos sustituir los valores nulos por cero ya que, para este estudio, estamos interesados en la cantidad de vehículo vendidos en un país y en un año determinado y no tanto en los modelos concretos. Por lo tanto, al agregar los datos, el valor de cero permite que ignoremos los nulos.  

* **PIB_per_capita:** Tras la obtención de los datos relacionados con el producto interior bruto per capita de países y diversas zonas geográficas, se realizó una poda de columnas a modo de filtro de los años manejados. En concreto, únicamente se deseaba tratar datos desde 2015 hasta 2023, pero fue necesario tener en cuenta a su vez registros de los 5 años anteriores y las previsiones para los 5 siguientes, como se explicará a continuación. 

  Debido a que al estado inicial del dataframe le faltaban ciertas mediciones y estas estaban sustituidas por la cadena de caracteres ‘no data’, se pensó que una buena solución al problema sería en primer lugar establecer todas las apariciones de dicha cadena por el valor nulo de la librería de Python pandas (nan) y en segundo lugar cambiarlos de forma automática por la media del producto interior bruto del país al que se refiere la fila del dato nulo dentro del rango temporal más arriba mencionado (desde 2010 hasta 2028). El objetivo de todo este proceso fue la generación de valores lo más realistas posibles. 

* **Puntos_De_Carga**: En este dataset en el que almacenamos el número de puntos de carga que existen por país, se han eliminado algunas columnas que se utilizaban en la página web desde donde se descargó el dataset para su control pero que en nuestro caso no son de utilidad. Estas columnas son: category, parameter, mode, unit. 

  También se han eliminado las columnas ‘value’ con valores decimales, se atribuyen a errores en la recogida de datos.  

  Por último, se ha elegido para cada país el rango de años entre 2015 y 2021. Como existen países que no empezaron a recoger datos hasta años posteriores, se ha creado una simulación de los puntos de carga de los datasets. El procedimiento ha sido el siguiente, se ha elegido el primer año donde se tenían datos y desde el 2015 hasta el primer año donde se tenían datos se han ido generando números aleatorios que iban creciendo hasta llegar al valor del primer registro. Tras no encontrar más datos, creemos que simular el crecimiento es lógico ya que los puntos de carga de coches eléctricos están en construcción y nos permitirá tener más datos para obtener conclusiones. 
 

## Participantes

| Nombre    | Correo|
|-----------|-------|
| Diego Cordero Contreras      | diego.cordero@alu.uclm.es
| Enrique Albalate Prieto     | enrique.albalate@alu.uclm.es
| Lucía De Ancos Villa    | lucia.ancos@alu.uclm.es
| Pablo Del Hoyo Abad      | pablo.hoyo@alu.uclm.es
| Mohamed Essalhi Ahamyan     | mohamed.essalhi.ahamyan@alu.uclm.es








