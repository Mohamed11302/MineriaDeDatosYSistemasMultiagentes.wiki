La base de datos para nuestro proyecto está almacenada en el VPS contratado. Se ha utilizado MySQL 8.0 como base de datos, almacenando una imagen de esta versión de MySQL en un contenedor de Docker.


La base de datos se ha fragmentado en 3 esquemas.
**1. RAW:** se almacenarán los datos en crudo, tal y como se han descargado de las fuentes.
**2. SILVER:** se almacenarán los datos tras realizar su limpieza y transformación
**3. GOLD:** se almacenarán las tarjetas de datos con los datos integrados.


![image](https://github.com/Mohamed11302/MineriaDeDatosYSistemasMultiagentes/assets/92224831/ecce5d64-a3da-4dd5-9d1e-2984753b201a)
