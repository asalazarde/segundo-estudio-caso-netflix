# Estructuras de datos en Netflix

**Aylin Salazar Delgado**  
SOFT-10 · Estructuras de Datos · SCV3 · C3-2026  
Universidad CENFOTEC · 6 de diciembre de 2026

## 1. Qué ocurre detrás del catálogo

Abrir Netflix y escoger una serie parece una acción sencilla. Detrás hay un problema interesante: encontrar información, organizarla y entregarla sin obligar a cada servicio a revisar todos los datos desde cero. Este estudio analiza las estructuras que ayudan a resolver ese problema y sus consecuencias para el rendimiento y la seguridad.

La investigación utiliza seis referencias disponibles en español para explicar el servicio, los conceptos de almacenamiento y la privacidad. Se complementan con cuatro fuentes originales en inglés para comprobar detalles de Hollow, EVCache y la replicación. No se pretende reconstruir toda la arquitectura privada de Netflix. Los ejemplos y las recomendaciones se identifican como propuestas didácticas, mientras que las características técnicas documentadas llevan su referencia.

Netflix explica que sus recomendaciones consideran el historial, las valoraciones, las preferencias de usuarios similares y los datos de los títulos. También personaliza las filas y el orden en que aparecen sus contenidos (Netflix, s. f.-a). Esto permite entender por qué guardar una colección y decidir cómo presentarla son tareas distintas. La fuente describe ese comportamiento, pero no revela la clase concreta que utiliza cada pantalla.

### 1.1. Listas: conservar una secuencia

Hollow, una tecnología publicada por Netflix, admite listas de referencias ordenadas (Netflix OSS, s. f.-b). Su función es representar colecciones donde la posición sí importa. Como ejemplo de modelado, una temporada puede representarse mediante una lista de episodios: cambiar su orden modificaría la experiencia de reproducción. Este ejemplo ilustra el tipo de dato; no afirma que todas las temporadas de Netflix se almacenen con ese esquema exacto.

La ventaja de una lista es que permite recorrer los elementos en una secuencia conocida y consultar una posición cuando su representación lo permite. Una búsqueda por contenido, en cambio, puede necesitar revisar muchos elementos. Tampoco debe confundirse una lista ordenada por posición con una lista ordenada alfabéticamente: una secuencia conserva el orden que se le asignó, aunque los valores no estén clasificados.

### 1.2. Arreglos compactos: representar la lista

La documentación de Hollow describe listas implementadas mediante arreglos de elementos y desplazamientos. Las referencias se codifican como ordinales, es decir, posiciones internas que permiten localizar registros (Netflix OSS, s. f.-a). El beneficio es una representación compacta de muchas colecciones. La precaución es mantener esas referencias asociadas al estado correcto del conjunto de datos; un ordinal interno no debería tratarse como un identificador público permanente.

## 2. Otras estructuras y sus ventajas

### 2.1. Conjuntos: evitar duplicados

Hollow también admite conjuntos de referencias únicas y sin orden significativo (Netflix OSS, s. f.-b). En un modelo de catálogo, un conjunto podría representar las categorías asociadas a un título: repetir una categoría no añadiría información. Su ventaja es expresar pertenencia y unicidad con claridad. Si después se necesita mostrar los elementos en un orden específico, hará falta construir una secuencia aparte.

### 2.2. Mapas y tablas hash: localizar por clave

Un mapa relaciona una clave con un valor. Hollow permite mapas de referencias y claves hash opcionales para recuperar sus entradas (Netflix OSS, s. f.-b). Un ejemplo didáctico sería asociar un código de idioma con una descripción traducida. La clave evita depender de la posición del texto en una lista y permite pedir directamente la versión que interesa.

La tabla hash es una forma de implementar búsquedas por clave. Microsoft explica en español que distribuye los elementos en depósitos según un código hash y que distintas claves pueden producir el mismo código (Microsoft, s. f.-a). Por eso debe distinguirse el código calculado de la clave original. Con una distribución adecuada, la consulta suele ser muy eficiente; demasiadas colisiones pueden empeorar el rendimiento. Este principio general no significa que Netflix utilice las clases de .NET citadas.

### 2.3. Caché distribuida y reparto de claves

EVCache ofrece una interfaz de almacenamiento clave-valor basada en Memcached. Su documentación describe un reparto de claves mediante hashing consistente Ketama y copias en distintas zonas (Netflix, 2018). La estructura lógica permite recuperar un valor por su clave; el reparto decide qué servidor lo atiende. Son dos niveles distintos del mismo acceso.

AWS explica que una caché reutiliza datos recuperados o calculados para responder con mayor rapidez y reducir accesos al almacenamiento principal (Amazon Web Services, s. f.-a). Su ventaja depende de que los datos solicitados estén disponibles y sean suficientemente recientes. Para el caso estudiado, conviene considerar el costo de la memoria, la caducidad y qué hacer cuando un valor no aparece. Una caché transitoria requiere una estrategia de recuperación de datos.

### 2.4. Registros de eventos: conservar cambios

Kafka utiliza registros particionados para separar la publicación de eventos de su procesamiento (Amazon Web Services, s. f.-b). Netflix documenta un servicio WAL que participa en la replicación de EVCache entre regiones usando Kafka (Karumanchi et al., 2025). Esto desacopla al emisor de los consumidores. El orden debe analizarse por partición; no corresponde suponer que todos los eventos quedan en una única secuencia global.

## 3. Integración y seguridad de los datos

### 3.1. Identidad y coherencia entre estructuras

Integrar las estructuras exige acordar qué identifica a cada elemento. En una propuesta de catálogo, el identificador de título debería ser estable aunque cambie el nombre traducido. El mapa de idiomas, las categorías y las listas de episodios deben referirse al mismo título. Si un servicio mezcla versiones incompatibles, podría mostrar una ficha nueva junto con una disponibilidad antigua. Una mejora sería registrar la versión utilizada y comprobar referencias antes de publicar un lote.

Una imagen desactualizada y una autorización desactualizada tienen consecuencias distintas. Por eso, los permisos deberían validarse en el servicio responsable y las decisiones almacenadas deberían tener invalidación definida. Si una respuesta contiene datos personales, su clave debe separar correctamente los perfiles para evitar compartir información entre usuarios.

### 3.2. Privacidad desde el diseño

La declaración de Netflix reconoce el tratamiento de datos de uso y describe medidas para proteger la información personal, así como criterios de conservación (Netflix, s. f.-b). Esto justifica analizar la privacidad al integrar estructuras. Las medidas siguientes son recomendaciones para el caso; no son una auditoría ni una descripción de controles internos que la empresa no haya publicado.

Primero, separar los metadatos del catálogo del historial personal. Un servicio que necesita título e idioma no debería recibir datos de pago. Segundo, autorizar cada consulta según el perfil y la operación: un identificador difícil de adivinar no reemplaza los permisos. Tercero, proteger las comunicaciones y restringir quién puede modificar claves, publicar eventos o descargar conjuntos de datos.

### 3.3. Integridad, reintentos y eliminación

La documentación del WAL de Netflix indica una entrega al menos una vez (Karumanchi et al., 2025). Por ello, un consumidor puede recibir otra vez un cambio. Como recomendación, cada operación debería contar con identidad y versión suficientes para detectar repeticiones y evitar que una actualización antigua sobrescriba una más reciente. Un conjunto de identificadores procesados puede ayudar, pero requiere límites de tamaño y conservación para no crecer indefinidamente.

La eliminación también debe abarcar copias y derivados. Si se retira un dato personal de su fuente, una caché o un evento retenido no deberían restaurarlo sin control. Propongo documentar el recorrido del dato, restringir su retención y probar la eliminación en cada destino. Para conservar evidencia operativa sin exponer información innecesaria, los registros de diagnóstico deberían evitar contraseñas, tokens e historiales completos.

## 4. Propuesta de solución y conclusiones

### 4.1. Cómo combinar las estructuras

Para una versión educativa de un servicio de catálogo, propongo separar tres responsabilidades. La primera administra registros de títulos y sus identificadores. La segunda ofrece colecciones de consulta: listas para secuencias, conjuntos para categorías y mapas para traducciones. La tercera distribuye cambios mediante eventos y mantiene cachés de respuestas frecuentes. Esta separación permite modificar la presentación sin convertir la caché en la única copia de los datos.

### 4.2. Búsqueda y ordenamiento

La elección del algoritmo depende de la pregunta. Buscar un título por identificador favorece un índice por clave. Si los registros están en un arreglo ordenado por identificador, una búsqueda binaria reduce a la mitad el intervalo en cada paso y requiere O(log n) comparaciones. Esa condición previa es esencial: aplicarla sobre una lista sin ordenar puede devolver un resultado incorrecto.

Para mostrar títulos alfabéticamente, se puede utilizar un ordenamiento por mezcla: dividir la colección, ordenar cada parte y fusionar ambas comparando sus elementos. Su costo es O(n log n) y requiere memoria auxiliar proporcional a n en una implementación usual con arreglos. Una vez obtenida la lista ordenada, conviene reutilizarla mientras los datos y el criterio sigan vigentes. Estas alternativas son una propuesta del estudio; no se atribuyen al algoritmo privado de recomendaciones de Netflix.

Microsoft muestra que mantener una colección ordenada cambia los costos frente a una tabla hash (Microsoft, s. f.-b). En la propuesta, un mapa resuelve consultas puntuales y una lista derivada organiza la presentación. Ambos necesitan una fuente válida y reglas de actualización.

### 4.3. Recomendaciones y evaluación

Recomiendo probar un título inexistente, una categoría repetida, una caché caducada, un evento duplicado y una consulta sin autorización. También mediría tiempo de respuesta, accesos evitados al origen, memoria utilizada y retraso de propagación. La velocidad debe acompañarse de exactitud: responder con datos de otro perfil sería un fallo grave.

### 4.4. Conclusiones

Las listas expresan secuencias; los conjuntos evitan repeticiones; los mapas facilitan asociaciones; los arreglos compactos aprovechan memoria; y los registros de eventos distribuyen cambios. El caso de Netflix muestra que integrarlos exige mantener la coherencia. Recomiendo elegir cada estructura según la operación, proteger los datos de cada usuario y comprobar el comportamiento ante fallos.

## Figura 1. Consulta de una ficha del catálogo

![Figura 1. Consulta de una ficha del catálogo](figuras/consulta-catalogo.svg)

Modelo didáctico basado en los tipos de Hollow (Netflix OSS, s. f.-a, s. f.-b). La señal inicial lleva un identificador, el índice encuentra el registro y sus referencias permiten consultar listas, conjuntos y mapas. El servicio arma la respuesta a partir de esas colecciones. Las asignaciones de episodios, categorías e idiomas son ejemplos de modelado, no un esquema interno confirmado de Netflix. Antes de devolver datos, el servicio debe aplicar los permisos correspondientes.

Fuente: elaboración propia a partir de la documentación citada.

## Figura 2. Replicación de una operación de caché

![Figura 2. Replicación de una operación de caché](figuras/replicacion-cache.svg)

Simplificación del flujo descrito por Netflix para replicar operaciones de EVCache entre regiones mediante su WAL y Kafka (Karumanchi et al., 2025). El cliente modifica su caché regional y publica el cambio; el consumidor lo envía al Writer del destino, que actualiza otra copia clave-valor. La flecha de control resume la necesidad de reintentos: no representa un protocolo de confirmación concreto. El flujo es asíncrono y no implica que ambas regiones cambien al mismo tiempo.

Fuente: elaboración propia a partir de la documentación citada.

## Referencias

Amazon Web Services. (s. f.-a). *Información general sobre el almacenamiento en caché.*  Recuperado el 6 de diciembre de 2026, de <https://aws.amazon.com/es/caching/>

Amazon Web Services. (s. f.-b). *¿Qué es Apache Kafka?*  Recuperado el 6 de diciembre de 2026, de <https://aws.amazon.com/es/what-is/apache-kafka/>

Karumanchi, P., Fu, S., Rangarajan, S., Arvind, V., Wang, Y., & Lu, J. (2025, 26 de septiembre). *Building a resilient data platform with write-ahead log at Netflix.* Netflix TechBlog. <https://netflixtechblog.com/building-a-resilient-data-platform-with-write-ahead-log-at-netflix-127b6712359a>

Microsoft. (s. f.-a). *Tipos de las colecciones Hashtable y Dictionary.* Microsoft Learn. Recuperado el 6 de diciembre de 2026, de <https://learn.microsoft.com/es-es/dotnet/standard/collections/hashtable-and-dictionary-collection-types>

Microsoft. (s. f.-b). *Tipos de colección ordenados.* Microsoft Learn. Recuperado el 6 de diciembre de 2026, de <https://learn.microsoft.com/es-es/dotnet/standard/collections/sorted-collection-types>

Netflix. (s. f.-a). *Cómo funciona el sistema de recomendaciones de Netflix.*  Recuperado el 6 de diciembre de 2026, de <https://help.netflix.com/es/node/100639>

Netflix. (s. f.-b). *Declaración de privacidad.*  Recuperado el 6 de diciembre de 2026, de <https://help.netflix.com/es/legal/privacy>

Netflix. (2018, 19 de septiembre). *Home.* EVCache Wiki. GitHub. Recuperado el 6 de diciembre de 2026, de <https://github.com/Netflix/EVCache/wiki>

Netflix OSS. (s. f.-a). *Advanced topics.* Hollow. Recuperado el 6 de diciembre de 2026, de <https://hollow.how/advanced-topics/>

Netflix OSS. (s. f.-b). *Data modeling.* Hollow. Recuperado el 6 de diciembre de 2026, de <https://hollow.how/data-modeling/>
