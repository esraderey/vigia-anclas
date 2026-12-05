# vigia-anclas

Anclas públicas de la bitácora de VIGÍA. Cada archivo `AAAA-MM-DD.k.json` contiene solo hashes:
la raíz Merkle de la bitácora completa y la de los asientos del día. El `.ots` correspondiente
(OpenTimestamps) prueba que el ancla existía antes de un bloque de Bitcoin.

Sirven para demostrar que una decisión quedó sellada antes de la apertura del NYSE y que la bitácora
no se reescribió después. El contenido de las decisiones se revela asiento por asiento con una prueba
de inclusión (`vigia revelar`), que cualquiera puede comprobar contra estos archivos.

Ningún archivo se modifica ni se borra; la historia no se reescribe.

Registro de investigación con dinero simulado (paper trading). No es asesoría financiera.
