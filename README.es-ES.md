## Estado: Obsoleto (2022/4/30)

**Para el prototipo, vea:** https://github.com/zzl200012/tae_index

- Nombre de la función: Índice de clave primaria TAE
- Estado: **Borrador** (puede ser reelaborado entonces)
- Fecha de inicio: 2022-03-02
- Autores: [Zilong Zhou](https://github.com/zzl200012)
- PR de implementación:
- Problema de esta RFC:

# Resumen
Propone la primera versión del índice de clave primaria para TAE.

# Motivación
**TAE** (Motor Analítico Transaccional) es un motor de almacenamiento columnar que soporta (1) transacciones de aislamiento de instantánea y (2) consultas puntuales eficientes basadas en clave primaria. Para (1), necesitamos verificar si hay claves primarias duplicadas en los datos que se están comprometiendo; y para (2), necesitamos encontrar la posición de la fila objetivo lo más rápido posible. Dado que, se necesita un índice de clave primaria, tanto de alto rendimiento como fácil de mantener.

# Diseño Técnico
## Decisiones de Diseño de Alto Nivel

### Granularidad

En cuanto a la granularidad del índice, dividimos el índice en dos categorías: un índice a nivel de tabla y un conjunto de índices particionados.

Muchas bases de datos utilizan un B+Tree a nivel de tabla (o cualquier otra extensión como BwTree, ART, etc.) como índice de clave primaria. En teoría es bastante fácil de usar, y el tiempo de consulta también está limitado. Pero en **TAE**, los datos de una tabla consisten en muchos segmentos, y cada segmento debe ser no ordenado primero y luego ordenado. Después pueden ocurrir operaciones de compactación, fusión o división, lo que hace difícil mantener el índice a nivel de tabla. Dado que, el índice de **TAE** debería ser más fino, es decir, índices a nivel de segmento y bloque, para que el ciclo de vida de los índices esté vinculado a los segmentos y bloques. Además, si elegimos un índice a nivel de tabla puramente en memoria como lo hacen muchas bases de datos (por ejemplo, duckdb. también consideramos fujimap como una opción), el consumo de memoria sería grande e ilimitado. Y para un índice a nivel de tabla basado en disco, varias E/S por consulta son inevitables, lo que resulta en un mal rendimiento. En resumen, el índice a nivel de tabla es una mala elección para nuestro escenario.

<img src="https://github.com/zzl200012/docs-public/blob/main/seg-format.svg" height="60%" width="60%" />

El índice está particionado en cada segmento, y la disposición de cada segmento se muestra arriba (solo nos importa el índice de clave primaria aquí, por lo que otros campos como encabezado, nodos de versión, suma de verificación, etc. se representan todos como "blk_*"). Hay dos tipos de segmentos en **TAE**: appendables o no appendables. Un segmento appendable consiste en al menos un bloque appendable más múltiples bloques no appendables. El índice del bloque appendable es un ART en memoria más un zonemap, mientras que el no appendable es un filtro Bloom más un zonemap. Para un segmento no appendable, el índice es una estructura de dos niveles: filtro Bloom y zonemap respectivamente. En cuanto al filtro Bloom, hay dos opciones: un filtro Bloom basado en segmentos o un filtro Bloom basado en bloques. El basado en segmentos es una mejor elección cuando el índice puede estar completamente residente en memoria. El basado en bloques es como el enfoque de Rocksdb.

Hasta donde sabemos, Apache Kudu utilizó un enfoque similar al descrito arriba, para realizar tanto la desduplicación de clave primaria como la aceleración de consultas puntuales. En Kudu, cada DiskRowSet (equivalente a nuestro segmento) tiene un filtro Bloom, más un índice de clave primaria (usando MassTree, una extensión de B+Tree) que funciona igual que nuestro mapa zonal. Kudu administra todas esas estructuras con una caché LRU, y nosotros también lo hacemos.

### Mantenimiento

Actualmente hay dos opciones para el índice de clave primaria en **TAE**: en memoria o en disco. Para el zonemap, podemos dejarlo residente en memoria ya que es realmente pequeño. Para ART, sabemos que solo está disponible para bloques appendables, pero solo unos pocos de esos existen simultáneamente en **TAE**, por lo que el consumo de memoria también está limitado. Así que la única preocupación es el filtro Bloom, debemos decidir si dejarlo residente en memoria o no.

<img src="https://github.com/zzl200012/docs-public/blob/main/lifetime.svg" height="60%" width="60%" />

En modo en memoria, el procedimiento es (A) -> (B) -> (C) -> (D) -> (F), mientras que en disco es (A) -> (B) -> (C) -> (D) -> (E). Cuando se genera un nuevo bloque appendable, un ART y un zonemap se adjuntan a él. Todas las actualizaciones a este bloque también se aplicarían a esas dos estructuras. Al comprometer un bloque, el ART sería reemplazado por un filtro Bloom. El truco ocurre cuando el segmento se cierra, es decir, el último bloque del segmento se convierte en no appendable, y el segmento también se convierte en no appendable. Primero, los zonemaps separados en cada bloque serían reemplazados por un zonemap de segmento, que sería más fino y cargaría más información. Luego, en modo en memoria, los filtros Bloom de cada bloque también serían reemplazados, con un filtro Bloom de segmento, de lo contrario simplemente se mantendrían sin cambios.

Observa que cada estructura tiene un ciclo de vida vinculado a su anfitrión, bloque o segmento, appendable o no appendable. Con la disposición siendo cambiada, algunas de ellas cambian y otras no.

### Misceláneos

#### Corrección

Para la clave primaria, solo hay apendición o eliminación sobre un segmento. Si ocurre una eliminación, simplemente la ignoramos, ya que se permite falsos positivos, solo se paga un poco más de costo de E/S en los datos subyacentes. Cuando las eliminaciones son excesivas, el segmento/bloque completo sería reconstruido (a través de compactación), así que no lidiamos con ellos individualmente. Para la parte que cambia (es decir, bloque appendable), asignamos un ART para obtener respuestas correctas sin ninguna E/S.

#### Rendimiento

Gracias al diseño fino, el mantenimiento se vuelve más fácil, y el consumo de memoria es controlable. Entonces, la última preocupación es el rendimiento, cada vez que llega una solicitud, iteraríamos todos los segmentos hasta que encontremos exactamente el objetivo o lleguemos al final. "Exactamente" significa que una vez que obtengamos un positivo en un segmento, profundizaríamos en los datos subyacentes y comprobaríamos si existe realmente. Por supuesto, sería muy lento, por lo que tenemos las siguientes decisiones:

1. Usar un mejor "filtro Bloom" optimizado para datos estáticos, ya que nuestros filtros Bloom están todos construidos para datos inmutables, para obtener mejor rendimiento con una menor tasa de falsos positivos. Para más información, vea: [Binary Fuse Filter Evaluation](https://github.com/zzl200012/filterexp)
1. Usar un "zonemap" cuidadosamente diseñado, lo que significa que no es un simple zonemap, sino una estructura secundaria de índice más fina (por ejemplo, índice de impresiones), para evitar E/S exactas lo máximo posible.
1. En escenarios de alta concurrencia, podemos aprovechar tales propiedades: (1) cada segmento es independiente (2) dentro de un segmento/bloque no appendable, todos los campos son seguros para subprocesos ya que son inmutables, para construir un pipeline de consulta y acelerar nuestro procesamiento.

## Flujo de Trabajo Detallado

### Actualización

<img src="https://github.com/zzl200012/docs-public/blob/main/idx-update-2.svg" height="60%" width="60%" />

Solo la parte mutable del índice de clave primaria podría ser actualizada (es decir, el índice del bloque appendable), la actualización del índice está vinculada al procedimiento de inserción de datos. Por cierto, asumimos que los datos de inserción ya garantizan que no hay duplicados.

1. Encontrar el bloque correcto para insertar.
2. Actualizar el zonemap y ART del bloque.
3. Insertar datos en el bloque appendable

### Construcción

<img src="https://github.com/zzl200012/docs-public/blob/main/idx-build-2.svg" height="60%" width="60%" />

La construcción de índices en **TAE** está vinculada a la generación de archivos de datos (por ejemplo, fusionar bloques ordenados a un segmento, congelar un bloque no appendable desde un bloque appendable, reconstruir un nuevo segmento desde un segmento antiguo que tiene demasiadas actualizaciones o eliminaciones). Dado que la clasificación y la persistencia toman mucho tiempo, ocurrirían más actualizaciones en el archivo de datos involucrado antes de que el archivo de datos termine. Sin embargo, solo es posible la inserción y eliminación de claves primarias dentro de un archivo de datos; además, la inserción no está disponible para los archivos de datos candidatos (antes de ser seleccionados como candidatos, se consideran no appendables), así que solo ocurriría eliminación aquí. Pero no podemos manejar eso actualmente, porque nuestro *filtro de haz binario* no admite eliminación, por lo que no se puede realizar la eliminación en algunas claves que ya están involucradas en la construcción anterior del filtro. Por eso, obtenemos una vista de lectura (es decir, línea base) antes de realizar los siguientes procedimientos, y la construcción del índice de clave primaria simplemente seguiría esta vista de lectura, que luego es inmutable.

1. Reconstrucción de segmentos
   * Aplicar todas las actualizaciones y eliminaciones a los datos originales, obtener datos de segmento base
   * Generar un nuevo índice a partir de los datos base
   * Ingerir otras actualizaciones entrantes de los datos base, y comprometer el nuevo índice construido junto con los datos finales
2. Volcado de segmentos
   * Fusionar bloques ordenados para generar datos de segmento base
   * Construir índice (puede paralelizarse con la generación de datos. Antes de fusionar, obtenemos una vista de lectura de cada bloque y su índice, y simplemente podemos seguir esta vista de lectura para construir nuestro índice de clave primaria de manera concurrente) a partir de los datos base
   * Ingerir otras actualizaciones entrantes de los datos base, y comprometer el índice con los datos finales juntos
3. Compromiso de bloques
   * Al igual que (1), pero nada que ver con los datos base.

### Consulta

<img src="https://github.com/zzl200012/docs-public/blob/main/idx-query.svg" height="60%" width="60%" />

Para simplificar, el proceso de búsqueda es bastante directo actualmente. Observa que el proceso de desduplicación se realiza por lotes, lo que significa que tan pronto como una clave dentro del lote dé positivo, se lanzará inmediatamente un error de duplicación.

1. Desduplicación

   * Iterar todos los segmentos

     Para todos los segmentos:

     * Si segmento no appendable

       * Modo en memoria

         (1) Para todas las claves en el lote, buscar en el filtro de nivel de segmento

               Si todas son negativas -> ir al siguiente segmento

         (2) Para todas las claves restantes, buscar en el zonemap de nivel de segmento para localizar el bloque objetivo

               Si ninguna coincide con el rango (por ejemplo, [0, 4], [7, 9], [11, 20], pero la clave es 10) -> ir al siguiente segmento

         (3) Para todas las claves restantes, cargar el bloque correspondiente y comprobar la existencia

               Si al menos una clave existe -> devolver DuplicateError

               Si no -> ir al siguiente segmento

       * Modo en disco

         (1) Para todas las claves en el lote, buscar en el zonemap de nivel de segmento para localizar el bloque objetivo

               Si ninguna coincide con el rango (por ejemplo, [0, 4], [7, 9], [11, 20], pero la clave es 10) -> ir al siguiente segmento

         (2) Para todas las claves restantes, buscar en el filtro de nivel de bloque del bloque correspondiente

               Si todas son negativas -> ir al siguiente segmento

         (3) Para todas las claves restantes, cargar el bloque correspondiente y comprobar la existencia

               Si al menos una clave existe -> devolver DuplicateError

               Si no -> ir al siguiente segmento

   * No quedan segmentos -> devolver False

2. Consulta puntual

   * Iterar todos los segmentos

     Para todos los segmentos:

     * Si segmento no appendable

       * Modo en memoria

         (1) Buscar en el filtro de nivel de segmento

               Si es negativo -> ir al siguiente segmento

         (2) Buscar en el zonemap de nivel de segmento para localizar el bloque objetivo

               Si ninguna coincide con el rango (por ejemplo, [0, 4], [7, 9], [11, 20], pero la clave es 10) -> ir al siguiente segmento

         (3) Cargar el bloque correspondiente y comprobar la existencia

               Si la clave existe -> devolver varias informaciones para la clave de búsqueda

               Si no -> ir al siguiente segmento

       * Modo en disco

         (1) Buscar en el zonemap de nivel de segmento para localizar el bloque objetivo

               Si ninguna coincide con el rango (por ejemplo, [0, 4], [7, 9], [11, 20], pero la clave es 10) -> ir al siguiente segmento

         (2) Buscar en el filtro de nivel de bloque del bloque correspondiente

               Si es negativo -> ir al siguiente segmento

         (3) Cargar el bloque correspondiente y comprobar la existencia

               Si la clave existe -> devolver varias informaciones para la clave de búsqueda

               Si no -> ir al siguiente segmento

   * No quedan segmentos -> devolver False

## Implementación

1. Inicializar esqueleto básico (por ejemplo, diseño, herramientas comunes, etc.) solo para uso de simulación
2. Desarrollar el prototipo

TODO: detalles

# Trabajos Futuros

1. Zonemap completamente optimizado
2. Búsqueda en pipeline
3. Más procesamiento paralelizado
4. Optimizaciones orientadas al caché de CPU
5. ......
