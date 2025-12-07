# Definición de la empresa de desarrollo software

**SoundSphere Labs** es la empresa innovadora que gestiona **Resound**, una plataforma digital diseñada para artistas y sellos independientes que buscan autonomía y una relación directa con su audiencia. Inspirada en el espíritu de plataformas como *Bandcamp*, Resound se erige como un espacio equitativo donde los creadores retienen el control total sobre su música, sus precios y los derechos de autor, fomentando una comunidad genuina en torno al descubrimiento musical.

Nos diferenciamos mediante una interfaz intuitiva, herramientas de marketing integradas y un modelo de *revenue share* excepcionalmente favorable para el artista, asegurando que la mayor parte de cada venta directa de discografías, merchandising y streams apoye directamente el crecimiento de las carreras musicales.

En esencia, nuestra misión va más allá de la distribución: **empoderamos a los músicos para que construyan un futuro sostenible con su arte en el centro del escenario.**

---

# Definición del equipo de trabajo

Los roles clave son: el **Product Owner** (define el “qué”), el **Scrum Master** (facilita el proceso) y el **Equipo de Desarrollo** (define el “cómo”).
# 

| **ROL** | **TRABAJADOR** | **COSTE/HORA** |
|-------------------|-----------------------------|----------------|
| *Product Owner* | Carlos Crespo Clemente      | 25 €/h         |
| *Scrum Master* | Fernando Parra Salomón      | 23 €/h         |
| *Tech Lead* | Samuel Vivas Jiménez        | 30 €/h         |
| *DevOps/QA* | Pablo Calderón Gómez        | 20 €/h         |

---

# Identificación del modelo del proceso de desarrollo a seguir

Tras analizar las necesidades específicas de nuestro proyecto, hemos identificado los siguientes requisitos clave para la selección del modelo de desarrollo:

**Necesidades identificadas:**

- Entorno con requisitos susceptibles a cambios frecuentes.
- Necesidad de entregas tempranas y continuas de valor.
- Requerimiento de retroalimentación constante del cliente.
- Equipo multifuncional capaz de auto-organizarse.
- Proyecto que requiere flexibilidad y capacidad de adaptación.

**Modelos evaluados:**

- **Cascada:** Descartado por su rigidez ante cambios y entregas tardías.
- **Kanban:** Considerado, pero menos estructurado para nuestro tipo de proyecto.
- **Scrum:** Seleccionado por su equilibrio entre estructura y flexibilidad.

**Decisión final:**

Hemos elegido **Scrum** porque nos permite adaptarnos a los cambios y entregar valor al cliente de forma iterativa e incremental.  
Trabajaremos en ciclos de **2 semanas (sprints)**. En cada sprint, el equipo se auto-organizará para completar un conjunto de funcionalidades priorizadas por el *Product Owner*.  
Nos reuniremos cada **3 días** para sincronizarnos.  
Al final de cada sprint, mostraremos el trabajo terminado al cliente para obtener feedback y planificaremos cómo mejorar nuestro proceso internamente.

---

# Definición del proceso de desarrollo

**Scrum** organiza el trabajo en iteraciones cortas llamadas **Sprints**, de entre dos y cuatro semanas de duración. Cada Sprint tiene como resultado un incremento del producto que aporta valor y que está en condiciones de ser entregado al cliente. El proceso es iterativo e incremental, lo que permite adaptarse a los cambios y mejorar de forma continua.

En este marco se distinguen los siguientes roles:

- **Product Owner (PO):** responsable de definir y priorizar los requisitos del producto en el **Product Backlog**, representando los intereses del cliente y usuarios.
- **Scrum Master (SM):** actúa como facilitador, asegurando que se sigan las prácticas de Scrum y ayudando a eliminar impedimentos.
- **Equipo de Desarrollo:** formado por profesionales multidisciplinarios que se autoorganizan para construir el producto.
- **DevOps/QA:** garantiza la integración y despliegue continuo del software, y vela por la calidad mediante pruebas automáticas, revisión de entornos y control de versiones.

**Eventos principales de Scrum:**

- **Sprint Planning:** al inicio de cada Sprint para decidir qué requisitos se abordarán.
- **Daily Scrum:** cada 3 días, máximo 15 minutos, para sincronizar el progreso.
- **Sprint Review:** al final del Sprint, se presenta el incremento al cliente para recibir retroalimentación.
- **Sprint Retrospective:** reflexión del equipo para acordar mejoras.

**Artefactos principales:**

- **Product Backlog:** lista priorizada de requisitos del producto.
- **Sprint Backlog:** elementos seleccionados para el Sprint y plan de ejecución.
- **Incremento:** versión funcional entregable que cumple la *Definition of Done*.

De esta forma, el proceso en **Scrum** sigue un ciclo repetitivo: *planificación → ejecución → revisión → mejora continua*, con prácticas de **DevOps** y aseguramiento de la calidad que aumentan la fiabilidad y eficiencia del desarrollo.

---

# Definición de la idea o producto a desarrollar

El producto consiste en una **plataforma digital de música** que permite a los artistas independientes publicar, gestionar y vender su contenido musical, y a los oyentes descubrir, reproducir y adquirir canciones o álbumes de forma sencilla y segura. La plataforma integrará funciones de *streaming*, gestión de precios, venta directa, promoción en redes sociales y retroalimentación de usuarios, además de ofrecer estadísticas de rendimiento que ayuden a los artistas a tomar decisiones informadas sobre su carrera. Su público objetivo son los artistas emergentes que buscan monetizar su música y los oyentes digitales que desean disfrutar de una experiencia de escucha flexible y de calidad. La propuesta de valor se basa en ofrecer una solución *todo-en-uno* que combine distribución, promoción, monetización y análisis en un entorno confiable, fluido y participativo. Para ello, el proyecto incluirá funcionalidades de registro, creación de perfiles de usuario y artista, subida y gestión de contenido, panel de control con estadísticas e ingresos, integración con redes sociales, sistemas de retroalimentación y un completo servicio de soporte mediante chat, tickets y base de conocimiento.
# Definition of Ready (DoR)

El objetivo de la **Definition of Ready (DoR)** es garantizar que cualquier historia de usuario o ítem del backlog esté completamente preparado para ser seleccionado y desarrollado en un Sprint.

## Criterios que lo garantizan

1. **Historia de usuario clara**: La historia de usuario está claramente redactada y comprensible para todo el equipo.  
2. **Criterios de aceptación definidos**: Los criterios de aceptación están definidos, claros y verificables.  
3. **Estimación realizada**: La historia ha sido estimada según la técnica de estimación del equipo.  
4. **Viabilidad técnica**: La historia es técnicamente viable y se puede implementar sin bloqueos significativos.  
5. **Dependencias identificadas y resueltas**: Todas las dependencias externas (tecnológicas, de diseño o de negocio) están identificadas y, en la medida de lo posible, resueltas.

# Definition of Done (DoD)

El objetivo de la **Definition of Done (DoD)** es asegurar que cualquier historia de usuario o ítem del backlog se considere completado solo cuando cumple con los estándares de calidad y todos los criterios establecidos.

## Criterios que lo garantizan

1. **Código implementado y conforme**: Todo el código ha sido implementado y cumple con los criterios de aceptación definidos para esa historia de usuario.  
2. **Documentación actualizada**: Se ha actualizado la documentación técnica y/o de usuario según corresponda.  
3. **Integración y despliegue**: Los cambios han sido integrados en la rama principal del repositorio y, si aplica, desplegados en entornos de pruebas o integración continua.  
4. **Sin errores pendientes**: No existen errores, incidencias o defectos pendientes relacionados con la historia.


# Definición de los requisitos

## Requerimientos Funcionales (RF)

---

## RF1: Registro y autenticación de usuarios (artistas y oyentes)

### Registro de oyente
**Historia de usuario:** Como oyente, quiero crear una cuenta con mi email para poder acceder a la plataforma.

**Subtareas / Criterios técnicos:** - Ingresar nombre, email y contraseña.  
- Verificar la contraseña y usuario correctamente.

**Criterios de aceptación (cliente):** - El formulario de registro acepta nombre, email y contraseña y muestra errores claros si faltan campos.  
- No se permite registro con email ya existente; se muestra mensaje claro.  
- La contraseña debe cumplir la política definida (mínimo 8 caracteres, incluir letra y número) y se valida antes de enviar.  
- Tras registro exitoso, el usuario recibe confirmación visual y (si aplica) correo de verificación.  
- El usuario puede iniciar sesión inmediatamente si se ha confirmado el email (según política).

### Registro de artista
**Historia de usuario:** Como artista, quiero crear una cuenta con mis datos para poder subir música.

**Subtareas / Criterios técnicos:** - Ingresar nombre artístico, email y contraseña.  
- Verificar la contraseña y usuario correctamente.

**Criterios de aceptación (cliente):** - El formulario permite registrar nombre artístico, email y contraseña; muestra mensajes de error claros por campos inválidos o email duplicado.  
- Restricciones de formato aplicadas.  
- El artista puede acceder a la sección de subida de música tras iniciar sesión.

### Inicio de sesión
**Historia de usuario:** Como usuario registrado (oyente o artista), quiero iniciar sesión para acceder a mi perfil.

**Subtareas / Criterios técnicos:** - Ingresar email y contraseña.  
- Validar credenciales contra la base de datos.

**Criterios de aceptación (cliente):** - Un usuario con credenciales correctas accede a su dashboard y ve su nombre.

---

## RF2: Gestión de perfiles de artista

### Edición de perfil de artista
**Historia de usuario:** Como artista, quiero editar mi perfil para mantener mi información actualizada.

**Subtareas / Criterios técnicos:** - Modificar nombre artístico o imagen.  
- Validar campos obligatorios.  
- Guardar cambios en la base de datos.

**Criterios de aceptación (cliente):** - El artista puede modificar y guardar nombre artístico e imagen; cambios se reflejan inmediatamente en su perfil público.  
- Validaciones activas: campos obligatorios y formatos.

### Visualización de perfil de artista
**Historia de usuario:** Como oyente, quiero visualizar el perfil de un artista para conocer su información y música.

**Subtareas / Criterios técnicos:** - Mostrar nombre artístico e imagen.  
- Listar canciones publicadas del artista.

**Criterios de aceptación (cliente):** - Perfil público muestra nombre, imagen, biografía (si existe) y catálogo de canciones/álbums.  
- Cada canción/álbum enlaza a su reproductor o página de detalle y muestra precio si aplica.

### Eliminación de perfil de artista
**Historia de usuario:** Como artista, quiero poder eliminar mi perfil si ya no deseo usar la plataforma.

**Subtareas / Criterios técnicos:** - Confirmar la acción antes de eliminar.  
- Eliminar todos los datos asociados al perfil.

**Criterios de aceptación (cliente):** - El artista debe confirmar la eliminación mediante diálogo de confirmación (y, si procede, re-ingresar contraseña).  
- Tras confirmación, todos los datos personales y contenidos (según política de retención) se eliminan.

---

## RF3: Subida de contenido musical (álbumes, canciones sueltas, demos)

### Subida de canciones sueltas
**Historia de usuario:** Como artista, quiero subir canciones individuales para que los oyentes puedan escucharlas en la plataforma.

**Subtareas / Criterios técnicos:** - Seleccionar archivo de audio en formato válido (mp3).  
- Ingresar título de la canción y género.  
- Subir portada opcional.  
- Validar tamaño máximo permitido del archivo.  
- Guardar la canción en el perfil del artista.

**Criterios de aceptación (cliente):** - El sistema acepta mp3 y rechaza formatos no permitidos.  
- La canción aparece en el catálogo del artista tras subida y está disponible para streaming y/o venta según configuración.  
- Metadatos (título, género, portada) se muestran correctamente en el reproductor y en el perfil.

### Subida de álbumes
**Historia de usuario:** Como artista, quiero subir un álbum completo para que los oyentes puedan escuchar todas las canciones agrupadas.

**Subtareas / Criterios técnicos:** - Ingresar título del álbum y año de publicación.  
- Subir portada del álbum.  
- Subir múltiples canciones asociadas al álbum.  
- Guardar el álbum en el perfil del artista.

**Criterios de aceptación (cliente):** - El álbum aparece como entidad con portada, título, año y lista de pistas.  
- Todas las pistas asociadas quedan vinculadas al álbum y se pueden reproducir/comprar individualmente.

---

## RF4: Gestión de precios

### Establecer precio de canciones y álbumes
**Historia de usuario:** Como artista, quiero definir el precio de mis canciones y álbumes para poder vender mi música en la plataforma.

**Subtareas / Criterios técnicos:** - Ingresar precio para cada canción o álbum.  
- Guardar el precio en la base de datos asociada al contenido.

**Criterios de aceptación (cliente):** - El precio se muestra correctamente en las páginas.  
- El sistema valida formato de precio (moneda, decimales).

### Modificar precios de canciones y álbumes
**Historia de usuario:** Como artista, quiero actualizar el precio de mi música para ajustar mis ventas según el mercado.

**Subtareas / Criterios técnicos:** - Seleccionar contenido existente.  
- Cambiar el precio y guardar los cambios.

**Criterios de aceptación (cliente):** - El artista puede actualizar precio.  
- Las compras ya completadas no se afectan retroactivamente.

### Visualización de precios para oyentes
**Historia de usuario:** Como oyente, quiero ver el precio de canciones y álbumes antes de comprarlos para decidir si los adquiero.

**Subtareas / Criterios técnicos:** - Mostrar precio junto al contenido.

**Criterios de aceptación (cliente):** - Precio visible en listado, página de detalle y en el reproductor si aplica.

---

## RF5: Venta directa de música

### Compra de canciones sueltas
**Historia de usuario:** Como oyente, quiero comprar canciones individuales para poder escucharlas de manera permanente.

**Subtareas / Criterios técnicos:** - Seleccionar la canción deseada.  
- Realizar el pago mediante método disponible.  
- Confirmar la compra y agregar la canción a la biblioteca del usuario.

**Criterios de aceptación (cliente):** - Checkout procesa pago y muestra confirmación de compra.  
- Tras compra, la canción aparece en la biblioteca del usuario y es descargable/streamable según la política.

### Compra de álbumes completos
**Historia de usuario:** Como oyente, quiero comprar un álbum completo para obtener todas las canciones de un artista en un solo pago.

**Subtareas / Criterios técnicos:** - Seleccionar el álbum.  
- Ver el precio total y desglose de canciones si aplica.  
- Realizar el pago y recibir confirmación.  
- Agregar automáticamente todas las canciones del álbum a la biblioteca del usuario.

**Criterios de aceptación (cliente):** - Al pagar el álbum, todas las pistas asociadas se agregan correctamente a la biblioteca.  
- Comprobante de compra entregado.

### Recepción de comprobante de compra
**Historia de usuario:** Como oyente, quiero recibir un comprobante de compra para tener constancia de mi transacción.

**Subtareas / Criterios técnicos:** - Mostrar confirmación de compra en la interfaz.

**Criterios de aceptación (cliente):** - Tras compra el usuario ve una pantalla de confirmación y recibe un comprobante (en pantalla y/o por email).  
- El comprobante es descargable en PDF (si se decide implementar).

---

## RF6: Streaming de música

### Reproducción de canciones
**Historia de usuario:** Como oyente, quiero reproducir canciones en línea para poder escucharlas sin descargarlas.

**Subtareas / Criterios técnicos:** - Seleccionar canción desde catálogo o perfil de artista.  
- Iniciar reproducción en streaming sin interrupciones.  
- Mostrar controles de reproducción (play, pausa, siguiente, anterior).  
- Mostrar información de la canción en reproducción (título, artista, portada).

**Criterios de aceptación (cliente):** - Controles funcionan y actualizan UI correctamente.  
- Metadatos (título, artista, portada) se muestran mientras suena la canción.

### Creación de listas de reproducción
**Historia de usuario:** Como oyente, quiero crear listas personalizadas para organizar mi música.

**Subtareas / Criterios técnicos:** - Crear nueva lista con nombre personalizado.  
- Añadir o eliminar canciones de la lista.  
- Reproducir lista completa en orden o aleatorio.  
- Guardar listas en la cuenta del usuario.

**Criterios de aceptación (cliente):** - El usuario puede crear, renombrar y eliminar playlists; cambios persisten entre sesiones.  
- Añadir/eliminar canciones actualiza la lista inmediatamente.

### Modo aleatorio y repetición
**Historia de usuario:** Como oyente, quiero reproducir canciones en modo aleatorio o en repetición para personalizar mi experiencia de escucha.

**Subtareas / Criterios técnicos:** - Activar/desactivar modo aleatorio.  
- Activar/desactivar repetición de una canción o lista.  
- Mantener configuración al cambiar de lista o sesión.

**Criterios de aceptación (cliente):** - Los modos activados afectan la reproducción según lo esperado y la preferencia se guarda en la cuenta si el usuario lo desea.  
- UI indica claramente el estado (aleatorio/repetir).

---

## RF7: Integración con herramientas de marketing

### Compartir contenido en redes sociales
**Historia de usuario:** Como artista, quiero compartir mis canciones y álbumes directamente en redes sociales para promocionar mi música.

**Subtareas / Criterios técnicos:** - Botón de compartir en plataformas como Instagram, X, Facebook, etc.  
- Posibilidad de compartir desde el perfil o desde el reproductor.

**Criterios de aceptación (cliente):** - El botón de compartir está disponible y funciona sin abrir ventanas emergentes bloqueadas por el navegador.

---

## RF8: Sistema de retroalimentación del usuario (comentarios, valoraciones)

### Comentarios en canciones y álbumes
**Historia de usuario:** Como oyente, quiero dejar comentarios en las canciones y álbumes que escucho para compartir mi opinión.

**Subtareas / Criterios técnicos:** - Campo de texto para añadir comentario.  
- Validar longitud y lenguaje del comentario.  
- Mostrar comentarios con nombre del usuario y fecha.

**Criterios de aceptación (cliente):** - Usuarios registrados pueden publicar comentarios; comentarios cumplen límites de longitud y pasan filtro de lenguaje/abusos.  
- Los comentarios se muestran con nombre visible (según política de privacidad) y se listan en orden cronológico.

### Valoraciones con estrellas o puntuación
**Historia de usuario:** Como oyente, quiero calificar el contenido musical para expresar mi nivel de satisfacción.

**Subtareas / Criterios técnicos:** - Selección de puntuación (por ejemplo, de 1 a 5 estrellas).  
- Permitir una sola valoración por usuario.  
- Mostrar promedio de puntuaciones y número total de valoraciones.

**Criterios de aceptación (cliente):** - El usuario puede valorar una vez.  
- La media y el número total se actualizan inmediatamente tras cada valoración.  
- Visualización clara de la puntuación media y recuento en la página del contenido.

---

## RF9: Panel de control del artista con estadísticas de rendimiento

### Estadísticas de reproducción
**Historia de usuario:** Como artista, quiero ver cuántas veces se ha reproducido mi contenido para conocer su alcance.

**Subtareas / Criterios técnicos:** - Mostrar número total de reproducciones por canción/álbum.  
- Mostrar estadísticas por día, semana, mes y año.

**Criterios de aceptación (cliente):** - Panel muestra reproducciones totales y series temporales (día/semana/mes/año) y permite filtrar por rango.  
- Datos son correctos y actualizados según la ventana de tiempo acordada.

### Ingresos generados
**Historia de usuario:** Como artista, quiero consultar los ingresos obtenidos por ventas de mi música para llevar el control financiero.

**Subtareas / Criterios técnicos:** - Mostrar ingresos por canción y álbum.

**Criterios de aceptación (cliente):** - Los ingresos se muestran desglosados por producto y periodo; se indica claramente cualquier comisión o retención aplicada.  
- Datos coinciden con los comprobantes de venta y se puede exportar el informe.

### Gestión de contenido desde el panel
**Historia de usuario:** Como artista, quiero acceder a herramientas para editar, subir o eliminar contenido desde mi panel.

**Subtareas / Criterios técnicos:** - Accesos rápidos a subir nueva música o modificar perfiles.

**Criterios de aceptación (cliente):** - Desde el panel el artista puede acceder a las funciones de gestión (subida/edición/eliminación).

---

## RF10: Sistema de soporte y contacto

### Envío correos para soporte
**Historia de usuario:** Como usuario, quiero enviar correos a soporte detallando mis problemas para recibir asistencia estructurada.

**Subtareas / Criterios técnicos:** - Crear correo con título y descripción del problema.

**Criterios de aceptación (cliente):** - Usuario puede enviar ticket/correo con título, descripción y (opcional) adjuntos.

### FAQ
**Historia de usuario:** Como usuario, quiero consultar preguntas frecuentes y artículos de ayuda para resolver problemas comunes sin necesidad de contactar soporte.

**Subtareas / Criterios técnicos:** - Acceder a preguntas frecuentes.

**Criterios de aceptación (cliente):** - FAQ accesible desde la interfaz y es buscable; cada artículo tiene título, cuerpo.  
- FAQ resuelve los casos comunes.



## Requisitos no funcionales

Los requisitos no funcionales se debe identificar los atributos de calidad deseados del sistema (como rendimiento, seguridad, usabilidad) o las restricciones de diseño e implementación (como estándares, plataformas), para la definición de los requisitos vamos a hacer uso de tres actores:

### RNF1: El sistema debe estar disponible un 90% del tiempo (alta disponibilidad)
- **Historia de usuario:**
  Como usuario, quiero que la plataforma esté disponible de forma continua, para poder acceder a mis contenidos y funcionalidades sin interrupciones prolongadas.

- **Criterio de aceptación:**
  - El sistema no debe estar caído más de un 10% del tiempo total en un periodo de referencia (ej. mensual).
  - El tiempo de inactividad acumulado debe ser ≤ 72 horas en un mes.

- **Subtareas / Acciones técnicas:**
  - Implementar monitoreo del sistema para medir disponibilidad.

---

### RNF2: La interfaz debe ser accesible desde dispositivos móviles y de escritorio
- **Historia de usuario:**
  Como usuario, quiero acceder a la plataforma desde mi ordenador y mi dispositivo móvil, para poder usarla en cualquier momento y lugar sin limitaciones.

- **Criterio de aceptación:**
  - La interfaz debe adaptarse correctamente a diferentes resoluciones y tamaños de pantalla.
  - Todas las funcionalidades deben estar disponibles tanto en escritorio como en móvil.
  - No se deben producir errores de visualización en navegadores modernos ni en dispositivos móviles comunes.

- **Subtareas / Acciones técnicas:**
  - Implementar diseño responsive utilizando frameworks o CSS adaptativo.
  - Probar la interfaz en navegadores principales (Chrome, Firefox, Edge, Safari).
  - Validar compatibilidad en sistemas operativos móviles (Android e iOS).
  - Asegurar que los menús, formularios y botones sean usables en pantallas táctiles.
  - Realizar pruebas de accesibilidad en distintos dispositivos y resoluciones.

---

### RNF3: Los tiempos de respuesta no deben superar los 2 segundos para el 95% de las solicitudes
- **Historia de usuario:**
  Como usuario, quiero que la plataforma responda rápidamente a mis acciones, para poder navegar y utilizar sus funcionalidades sin demoras molestas.

- **Criterio de aceptación:**
  - El 95% de las solicitudes deben recibir respuesta en ≤ 2 segundos.
  - El tiempo de respuesta máximo permitido para el 5% restante no debe superar los 5 segundos.
  - Se debe realizar un seguimiento de métricas de rendimiento en tiempo real.

- **Subtareas / Acciones técnicas:**
  - Optimizar consultas a la base de datos y tiempos de procesamiento.

---

### RNF4: El sistema debe cumplir con el RGPD y respetar la privacidad del usuario
- **Historia de usuario:**
  Como usuario, quiero que mis datos personales estén protegidos y se gestionen conforme a la normativa, para sentirme seguro al usar la plataforma.

- **Criterio de aceptación:**
  - El tratamiento de datos debe cumplir con el Reglamento General de Protección de Datos (RGPD).
  - El usuario debe poder aceptar o rechazar políticas de privacidad y cookies.
  - El usuario debe tener la posibilidad de acceder, rectificar y eliminar sus datos personales.
  - Los datos sensibles deben estar cifrados en tránsito y en almacenamiento.

- **Subtareas / Acciones técnicas:**
  - Implementar mecanismos de consentimiento informado para la recopilación de datos.
  - Desarrollar funciones que permitan a los usuarios gestionar sus datos (acceso, rectificación, borrado).

---

### RNF5: Implementación de una pasarela de pago segura
- **Historia de usuario:**
  Como usuario, quiero que todas mis transacciones en la plataforma se realicen a través de una pasarela de pago segura y cifrada, para garantizar la protección de mis datos financieros y personales durante las compras.

- **Criterios de aceptación:**
  - Todas las operaciones de pago deben realizarse mediante conexiones seguras (HTTPS/TLS).
  - No se permitirá el uso de conexiones no seguras (HTTP) en ningún flujo de pago o transmisión de datos sensibles.
  - El sistema debe ofrecer confirmación de transacción exitosa o fallida de manera clara y verificable.

- **Subtareas / Acciones técnicas:**
  - Integrar una pasarela de pago (por ejemplo, Stripe, PayPal o Redsys) mediante su API segura.
  - Configurar el servidor para usar HTTPS con certificados SSL/TLS válidos.
  - Forzar la redirección automática de HTTP a HTTPS en todas las rutas que gestionen transacciones.
  - Implementar validación de certificados y protocolos criptográficos actualizados (TLS 1.2 o superior).
  - Registrar logs de transacciones y eventos de seguridad para auditorías.
  - Probar la integración en entornos de sandbox antes del despliegue en producción.

---

### RNF6: El sistema debe permitir la integración continua y despliegue automatizado
- **Historia de usuario:**
  Como desarrollador, quiero que los cambios en el código se integren y desplieguen automáticamente, para poder entregar actualizaciones de forma rápida, segura y sin errores manuales.

- **Criterio de aceptación:**
  - Todos los commits deben ser automáticamente testeados mediante pipelines de integración continua.
  - Los despliegues a entornos de prueba y producción deben poder realizarse de forma automatizada.
  - Los fallos en el pipeline deben generar alertas inmediatas al equipo de desarrollo.

- **Subtareas / Acciones técnicas:**
  - Configurar un sistema de integración continua (CI) con pruebas automáticas.
  - Configurar un sistema de despliegue continuo (CD) para entornos de prueba y producción.
  - Integrar notificaciones automáticas para errores en el pipeline.
  - Documentar los flujos de CI/CD y los pasos de despliegue.
  - Realizar pruebas periódicas de la cadena de integración y despliegue.

---

### RNF7: Debe garantizarse la trazabilidad de los cambios y versiones de software
- **Historia de usuario:**
  Como desarrollador, quiero que todos los cambios y versiones del software estén registrados de manera clara, para poder identificar quién hizo cada modificación y revertir cambios si es necesario.

- **Criterio de aceptación:**
  - Todos los commits deben registrarse con autor, fecha y descripción del cambio.
  - Cada versión del software debe tener un identificador único y un historial accesible.
  - Debe ser posible rastrear cualquier funcionalidad hasta el commit o versión que la introdujo.

- **Subtareas / Acciones técnicas:**
  - Configurar un sistema de control de versiones (ej. Git) con buenas prácticas de commits.
  - Etiquetar versiones y releases de forma consistente.
  - Documentar los cambios en un changelog accesible para el equipo.
  - Implementar herramientas de trazabilidad que relacionen incidencias, commits y versiones.

---

### RNF8: El sistema debe estar disponible inicialmente en español, con soporte para traducciones futuras
- **Historia de usuario:**
  Como usuario, quiero que la plataforma esté disponible en español y que en el futuro pueda accederse a otros idiomas, para usarla de manera cómoda independientemente del idioma que hable.

- **Criterio de aceptación:**
  - La interfaz y los contenidos iniciales deben estar completamente en español.
  - La arquitectura del sistema debe permitir añadir otros idiomas fácilmente.

- **Subtareas / Acciones técnicas:**
  - Mantener todos los textos en archivos o bases de datos que permitan traducciones.
  - Definir un flujo para agregar nuevos idiomas sin afectar la versión española.
  - Realizar pruebas de visualización y compatibilidad para futuras traducciones.

---

### RNF9: El código debe seguir principios de diseño limpio, modular y testeado
- **Historia de usuario:**
  Como desarrollador, quiero que el código sea limpio, modular y testeado, para facilitar su mantenimiento, comprensión y la incorporación de nuevas funcionalidades sin introducir errores.

- **Criterio de aceptación:**
  - El código debe estar organizado en módulos o componentes con responsabilidades claras.
  - Se deben seguir principios de diseño limpio (Clean Code) y buenas prácticas de programación.
  - Cada módulo debe contar con pruebas unitarias y, cuando corresponda, pruebas de integración.
  - El código debe pasar revisiones de calidad (code review) y análisis estático.

- **Subtareas / Acciones técnicas:**
  - Aplicar principios SOLID y Clean Code en toda la base de código.
  - Escribir pruebas unitarias y de integración cubriendo la mayor parte del código crítico.
  - Configurar herramientas de análisis de calidad de código (linters, SonarQube, etc.).
  - Establecer un flujo de revisión de código antes de cada merge.
  - Documentar la arquitectura y convenciones de desarrollo para el equipo.

# Distribución de Requisitos a lo Largo del Proyecto y Sprints

## Sprint 1 — Registro, Contenido y Comercio (29/10/25 – 5/11/25)
Este sprint se centra en la base del sistema y las funcionalidades esenciales para que artistas y oyentes puedan empezar a usar la plataforma.

**Requisitos cubiertos:** - RF1: Registro y autenticación de usuarios  
- RF3: Subida de contenido musical  
- RF4: Gestión de precios  
- RF5: Venta directa de música (inicio)

**Objetivo del sprint:** Establecer la base del producto: usuarios funcionando, artistas subiendo música y primeros elementos de monetización.

---

## Sprint 2 — Compra, Listas de Reproducción, Gestión de Perfiles y Soporte (5/11/25 – 12/11/25)
Este sprint amplía y completa las funcionalidades que permiten al usuario gestionar su experiencia dentro de la plataforma.

**Requisitos cubiertos:** - RF5: Compra de música  
- RF6: Streaming y listas de reproducción  
- RF2: Gestión de perfiles de artista  
- RF9: Panel del artista (estadísticas)  
- RF10: Sistema de soporte y contacto

**Objetivo del sprint:** Dar soporte completo a la interacción del usuario con el contenido y habilitar funciones clave del artista.

---

## Sprint 3 — Redes Sociales, Retroalimentación, Panel y Reproducción (12/11/25 – 21/11/25)
Este sprint cierra las funcionalidades del sistema incorporando interacción, retroalimentación y opciones avanzadas de reproducción.

**Requisitos cubiertos:** - RF7: Integración con herramientas de marketing  
- RF8: Retroalimentación del usuario  
- RF9: Gestión de contenido desde el panel del artista  
- RF6: Reproducción de canciones, modo aleatorio y repetición

**Objetivo del sprint:** Completar la plataforma con funciones sociales, métricas avanzadas y mejorar la experiencia de escucha.

---

## Diagrama de Flujo del Proceso
El flujo sigue este ciclo:

1. **Product Backlog/Sprint Grooming:** El PO prioriza las historias de usuario.  
2. **Sprint Planning:** El equipo selecciona tareas del backlog para el Sprint de 1 semana. 
3. **Sprint (1 semana):** - El equipo desarrolla las tareas.  
   - Reunión de sincronización (cada 3 días) para revisar avances y bloqueos.  
4. **Sprint Review:** Al final de la semana, se presenta el incremento funcional al PO/Cliente.  
5. **Sprint Retrospective:** El equipo analiza qué mejorar para el próximo sprint.  
6. **Incremento del Producto:** El software funcional se entrega.

<img width="886" height="144" alt="image" src="https://github.com/user-attachments/assets/abe16da9-7976-417f-9ffa-5c3d3935617a" />

# Tener en cuenta la granularidad de los requisitos

La granularidad de los requisitos se refiere al nivel de detalle y descomposición con el que se especifican las funcionalidades y características del sistema. En nuestro proyecto, hemos aplicado distintos niveles de granularidad según la naturaleza de cada requisito:

Para los requisitos funcionales, hemos establecido una estructura jerárquica que comienza con épicos de alto nivel (como "RF-1: Registro y autenticación de usuarios") y se descompone en features específicas (como "RF-1.1: Registro de oyente"), llegando finalmente al nivel de historias de usuario con sus correspondientes criterios de aceptación y subtareas. 

Para los requisitos no funcionales, hemos optado por una especificación cuantificable y medible, estableciendo umbrales y criterios de validación explícitos. Por ejemplo:

- RNF3: "95% de las solicitudes deben recibir respuesta en ≤ 2 segundos"
- RNF1: "Disponibilidad ≥ 90% (máx. 36,5 días de inactividad/año)"

Esta granularidad adecuada nos permitirá realizar una validación efectiva mediante pruebas de rendimiento, seguridad y usabilidad, asegurando que el sistema cumple con los atributos de calidad esperados.

# Prioridades del Backlog

Los requisitos en el backlog se dividen en tres niveles de prioridad: **Alta (High)**, **Media (Medium)** y **Baja (Low)**.

- **Prioridad Alta (High):** Son los elementos más críticos y urgentes, esenciales para la funcionalidad básica del sistema o para resolver problemas que bloquean su uso. Deben abordarse de inmediato.  
  *Ejemplos:* autenticación, registro y subida de contenido.

- **Prioridad Media (Medium):** Representan funcionalidades importantes o mejoras que aportan valor al producto, pero no son imprescindibles para el lanzamiento inmediato o el uso continuo. Se trabajarán después de las de prioridad alta.  
  *Ejemplos:* edición de perfiles, recepción de comprobantes de compra.

- **Prioridad Baja (Low):** Son elementos que pueden posponerse, como refinamientos o integraciones secundarias, que se realizarán si el tiempo y los recursos lo permiten.

# Estimación del Esfuerzo

Para estimar el esfuerzo necesario para desarrollar cada historia de usuario, el equipo empleó la técnica de **Planning Poker**. Este método permite obtener estimaciones consensuadas de manera colaborativa, evitando que una sola opinión influya en el resto.

## Proceso seguido

1. **Análisis inicial de cada historia** Antes de estimar, el equipo revisaba el contenido de la historia de usuario para asegurarse de que todos comprendían qué se debía implementar. Cuando surgían dudas, se aclaraban en ese momento para evitar confusiones posteriores.

2. **Breve discusión técnica** Se comentaban aspectos relevantes como:  
   - Complejidad técnica  
   - Dependencias con otras tareas  
   - Posibles riesgos o casos particulares  
   - Trabajo adicional necesario (pruebas, validaciones, integración, etc.)

3. **Selección de estimaciones** Cada miembro del equipo elegía de manera individual una carta con un número que representaba las horas que creíamos que tardaríamos en implementar ese requisito.

4. **Revelación simultánea de las cartas** Las estimaciones se mostraban al mismo tiempo para asegurar que cada persona diera su opinión sin estar influenciada por la de los demás.

5. **Revisión de discrepancias** Cuando había diferencias significativas entre las estimaciones, se comentaban las razones. Esto normalmente permitía identificar aspectos que algunos miembros no habían considerado. Tras la discusión, se realizaba una nueva votación hasta llegar a un acuerdo.

#Diagrama de Precedencias

<img src="/mnt/data/b33ab293-0f94-4ee4-8bbd-636877f606ce.png" width="2253" height="1213" />

# Migración y gestión del proyecto en JIRA
El objetivo de este trabajo es trasladar la planificación del proyecto desarrollado en la práctica 1 a la herramienta JIRA, con el fin de gestionar de forma más profesional el proceso de desarrollo y control del progreso.
JIRA es una herramienta ampliamente utilizada en entornos ágiles para la gestión de proyectos de software, permitiendo organizar tareas, controlar sprints, establecer relaciones entre actividades y analizar métricas de rendimiento.

### Creación y configuración del proyecto
En primer lugar, se procedió a la creación de la organización y del proyecto en JIRA.
El proyecto se configuró con el nombre gc04-GPS25, estableciendo el tipo de proyecto de software gestionado por el equipo y con metodología Scrum.
Durante esta etapa se configuraron los permisos, la visibilidad de los tableros y las categorías de tareas.

### Migración desde ProjectLibre
 
Tras esto, se procedió a la migración del proyecto a la herramienta JIRA dese projectLibre, se utilizaron las épicas como una forma de estructurar y organizar los grandes bloques funcionales del sistema, un escalón por debajo si definieron las historias de usuario, cada una de ellas definiendo una de las funcionalidades a implementar y compuesta a su vez por subtareas, siendo estas, el nivel más bajo.

Durante este proceso se cometieron algunos errores durante la migración, lo que conllevó que se generasen tareas innecesarias o erróneas, que posteriormente ha habido que eliminar, lo que conllevo que el número del ID de cada tarea no se corresponda con el número total de tareas implementadas en la versión final.

Con el fin de mantener la trazabilidad entre los requisitos, las historias de usuario… se adoptó un sistema de codificación estandarizado para los elementos creados en JIRA, siendo el formato seguido el siguiente: 
* Las tareas épicas fueron nombras RF-X, siedo X el número que las identifica
* Las historias de usuario se nombraron como RF-X.X, asociadas directamente a la épica correspondiente.
* Las subtareas pertenecen directamente a una historia de usuario, por lo que no siguen esta codificación.

Para mejorar la organización y el filtrado de las tareas, se utilizaron etiquetas o labels que permitieron clasificar las actividades según su naturaleza o área de trabajo. Se emplearon etiquetas como backend, frontend, database o tarea de gestión.
Otro aspecto relevante en la gestión del proyecto fue el uso de enlaces o links entre tareas, que permitieron representar las dependencias existentes entre diferentes actividades, por ejemplo registro de oyente bloquea inicio de sesión.

### Distribución de trabajo

En la planificación del proyecto en Jira, hemos distribuido las tareas de forma equitativa entre los cuatro integrantes del grupo, priorizando el equilibrio en la carga de trabajo y la eficiencia en el desarrollo. Para lograrlo, dividimos el proyecto en fases claras —frontEnd, Testing, tareas de gestión, backEnd y base de datos—, asignando a cada persona responsabilidades específicas dentro de cada etapa, de modo que todos participen de manera activa en diferentes aspectos del proceso. Además, establecimos duraciones distintas según la complejidad y la dependencia de cada tarea: aquellas que requieren más coordinación o revisión, tienen una duración mayor, mientras que las actividades más simples o autónomas cuentan con plazos más cortos. Esta organización nos permitió mantener una distribución justa del tiempo y las responsabilidades, fomentando el trabajo colaborativo y asegurando que todos los integrantes aporten de manera equilibrada al avance del proyecto. Asimismo, las reuniones o procesos Scrum no tienen una persona asignada en específico, ya que todos los integrantes deben participar para mantener una comunicación constante y una visión compartida del progreso.

A continuación se muestra el Diagrama de flujo acumulado, generado por Jira, el cuál muestra los estados de las actividades con el tiempo. Esto ayuda a identificar cuellos de botella potenciales que tienen que investigarse.

<img src="https://github.com/user-attachments/assets/92d2f1e9-b89b-4cba-8229-f822b9d25f33" alt="Diagrama de flujo acumulado" width="700"/>


# 📄 Informe de Desarrollo de Práctica: Microservicios con Git y Jira

## 1. Introducción y Arquitectura del Proyecto
Este proyecto se desarrolla bajo una arquitectura de **microservicios**, dividiendo la funcionalidad en cuatro componentes principales, cada uno con su propio repositorio Git para garantizar la independencia y facilitar el desarrollo concurrente.

### 1.1. División del Proyecto (Repositorios)
El proyecto se compone de cuatro microservicios interconectados, cada uno gestionado en un repositorio separado en GitHub:

- **Microservicio de Contenido**: Responsable de la gestión y recuperación de datos de contenido.  
- **Microservicio de Usuarios**: Gestiona la autenticación, autorización y datos de usuario.  
- **Microservicio Frontend**: Contiene la interfaz de usuario (UI) que interactúa con el resto de servicios.  
- **Microservicio de Estadísticas**: Se encarga de la recopilación y análisis de métricas de uso.  

### 1.2. Herramientas y Configuración de Conexión
La gestión del trabajo se realiza utilizando **Jira Software** para el seguimiento de tareas (Historias de Usuario y subtareas), integrado con GitHub para el control de versiones, cumpliendo con el requisito de configuración de la conexión.

- **Integración Jira-GitHub**: Se instaló y configuró la aplicación *"GitHub for Jira"* para enlazar automáticamente el trabajo de desarrollo con las tareas en Jira.  
- **Vinculación de Repositorios**: Se conectaron los cuatro repositorios (Contenido, Usuarios, Frontend, Estadísticas) a la instancia de Jira, permitiendo el rastreo de ramas, commits y pull requests.  
  >  El único fallo se encuentra en el repositorio de Usuarios, que no se ha conectado correctamente.

---

## 2. Flujo de Trabajo y Control de Versiones (Git)
El flujo de trabajo sigue un modelo de desarrollo basado en **features** o Historias de Usuario (HU), utilizando un modelo **Gitflow simplificado**.

### 2.1. Gestión de Ramas
Se estableció un estricto protocolo de ramas para el desarrollo:

- **Ramas Principales:**
  - `main`: Rama protegida que solo contiene código listo para producción.  
  - `develop`: Rama de integración principal donde se fusionan las features completadas.

- **Ramas de Feature/HU:**
  - Se crea una rama nueva para cada Historia de Usuario (HU) o feature a implementar.  
  - **Nomenclatura de Ramas**: Se utiliza el ID de la Issue de Jira correspondiente a la HU para nombrar la rama, asegurando la trazabilidad.  
    >  En este caso no está completamente conectado con Jira, ya que las ramas se han creado con comandos en lugar desde Jira. Aun así, mantienen el mismo nombre y por lo tanto la trazabilidad.

### 2.2. Gestión de Commits
- **Commit por Tarea**: Se realiza un único commit por subtarea o cambio funcional completado dentro de la HU.  
- **Identificación del Commit**: Cada mensaje de commit incluye obligatoriamente el ID de la Issue de Jira correspondiente a la subtarea para enlazar el código con la tarea específica.

---

## 3. Integración y Árbol de Commits

### 3.1. Flujo de Integración (Merge)
Cuando una HU está completada (todas sus subtareas y commits se han realizado), la rama de feature se fusiona en la rama `develop` de su respectivo repositorio.

### 3.2. Árbol de Commits Correcto
Para mantener un historial de proyecto claro y lineal que refleje la actividad de las features, se utiliza la estrategia de **Merge non fast forward** (`git merge --no-ff`).

- Esta estrategia crea un **merge commit explícito**, preservando el contexto de la rama de feature en el historial de `develop` y facilitando la identificación de cuándo se integró cada HU completa.

### 3.3. Integración Final
Una vez que todas las Historias de Usuario están completadas, revisadas e integradas en `develop`, se realiza una **única integración de `develop` a `main`** para la entrega final.

---

## 4. Conclusión
Este proceso de desarrollo, respaldado por la integración de **Jira y Git con Smartcommits**, ha permitido:

- Trazabilidad completa desde la definición de la Historia de Usuario hasta el commit de código.  
- Garantizar la calidad del informe y el cumplimiento de los criterios de la rúbrica.  
- Desarrollo modular y bien estructurado gracias a la división en microservicios y la metodología de ramas por HU.

# Análisis de los Informes del Proyecto

El análisis de los informes de gestión y el backlog de los sprints revela que el equipo logró implementar correctamente la metodología de desarrollo (integración GIT + JIRA) a pesar de haber enfrentado graves problemas iniciales de planificación y gestión del alcance.

---

## 1. Desempeño y Desafíos del Sprint 1 (Burndown)
El Gráfico Burndown del Sprint 1 (29 de octubre - 5 de noviembre) confirma que la ejecución se desvió significativamente del plan ideal:

- **Estancamiento del Trabajo:** La línea de trabajo completado (verde) se mantuvo en cero horas durante casi todo el período, reflejando problemas iniciales de bloqueos o configuración.

- **Expansión del Alcance (Scope Creep):** El alcance (línea roja) aumentó drásticamente de 38 a más de 60 horas cerca del 23 de noviembre, demostrando que la planificación inicial fue irreal y hubo reestimación masiva o adición de trabajo.

- **Retraso en la Finalización:** El sprint se extendió considerablemente más allá de su fecha de finalización prevista (5 de noviembre).

---

## 2. Flujo Acumulado y Estabilidad del Backlog
El Diagrama de Flujo Acumulado (25 de octubre - 23 de noviembre) muestra una acumulación estable de la carga de trabajo total (capa morada) en aproximadamente 125 actividades.

- **Progreso Constante:** El trabajo finalizado (capa verde) muestra un incremento constante a partir del 5 de noviembre, lo que indica que, a pesar de los problemas del Sprint 1, el equipo logró estabilizar el flujo de trabajo en los sprints posteriores (Sprint 2 y parte del 3).

---

## 3. Consecuencias en el Backlog (Sprints 1, 2 y 3)
El tablero de tareas refleja directamente los desafíos iniciales:

- **Sprint 1 y 2 (Cerrados):** La mayoría de las funcionalidades básicas fueron completadas y marcadas como **FINALIZADA**:  
  - Registro/Login RF-1.x  
  - Perfiles RF-2.x  
  - Subida de Contenido RF-3.x  
  - Precios RF-4.x  
  - Compras RF-5.x

- **Sprint 3 (Abierto):** Las dificultades previas provocaron que muchas funcionalidades de interacción y reproducción avanzada (RF-5.3, RF-6.x, RF-7.x, RF-8.x, RF-9.x, RF-10.x) se movieran al Sprint 3, donde permanecen en estado **EN CURSO**, indicando que el equipo no ha logrado ponerse al día con el plan original del proyecto.


<img src="https://github.com/user-attachments/assets/3d5f53bc-53a8-4606-be97-99a2d8d6092d" alt="Imagen 1" width="1200">
<img src="https://github.com/user-attachments/assets/6eecf6d6-e4c2-4ce6-a57f-c9d6452b0e47" alt="Imagen 2" width="1200">
<img src="https://github.com/user-attachments/assets/9800b912-16f2-464b-a099-677ec9619482" alt="Imagen 3" width="1200">



# Documentación del Sprint 1

El Sprint 1 del proyecto **RESOUND**, con una duración de una semana y una capacidad de equipo de 35 horas, se centró en sentar las bases funcionales del sistema. La meta principal fue habilitar las funciones básicas que permitan a oyentes y artistas registrarse, iniciar sesión y comenzar a interactuar con contenido musical inicial.

## 1. Sprint Grooming
Durante todo el proyecto se realizó una sesión de Grooming para refinar y ajustar los requisitos, incluyendo las tareas de gestión `MGT SPR 1`.  

Adicionalmente, se actualizaron los nombres de las Historias de Usuario del siguiente sprint para reflejar el alcance completo:

- **RF-2.1**: renombrada a **Visualización y Modificación de perfil de Artista**.
- **RF-2.2**: renombrada a **Visualización y Modificación de perfil de Oyente**.  
  Esta modificación se realizó para incluir explícitamente la funcionalidad de visualización y modificación de perfil desde la perspectiva del oyente, que no se había considerado inicialmente.

## 2. Sprint Planning
Se seleccionaron un conjunto de Historias de Usuario cuya estimación total coincidió con la capacidad del equipo (35 horas), incluyendo las funcionalidades de:

- Autenticación (RF-1.x)  
- Subida (RF-3.x)  
- Gestión de precios (RF-4.2 y RF-4.3)  
- Transacciones iniciales (RF-5.x)  

El **Sprint Backlog** se descompuso en subtareas detalladas, siendo estas el nivel más bajo de trabajo. Cada subtarea se asoció a un ID de Issue de Jira (ej. `GC04GPS25-141`) y representa un único commit en Git, asegurando la trazabilidad completa del desarrollo.

## 3. Sprint Retrospective (Análisis de Fallos)
La evaluación del sprint, según las **Actas Séptima y Octava** de las reuniones diarias, confirmó que el Sprint 1 **no se completó satisfactoriamente** dentro del plazo original (29 de octubre – 5 de noviembre).  

### Problemas detectados:
1. **Estimación Optimista**: La planificación inicial fue demasiado optimista, llevando a la sobrecarga del equipo con tareas demasiado generales y dispersas.  
2. **Retrasos Iniciales**: El proceso de setup del entorno de desarrollo y la configuración de herramientas consumió más tiempo del estimado, sumado a bloqueos por dependencias.  

### Acciones de mejora inmediata:
- Modificar la estimación del tiempo de desarrollo de todos los sprints y tareas para aplicar una previsión más realista.  
- Mover y reasignar recursos del equipo entre diferentes tareas para aumentar el ritmo de desarrollo.

## 4. Sprint Review
El **Sprint Review** se formalizó el 12 de noviembre de 2025, confirmando el cierre oficial y finalización exitosa del Sprint 1, aunque con ejecución extendida.  

### Historias de Usuario finalizadas:
- **RF-1.1, RF-1.2, RF-1.3**: Registro de oyente, artista e inicio de sesión.  
- **RF-3.1, RF-3.2**: Subida de canciones sueltas y álbumes.  

A pesar de los retrasos iniciales, el equipo completó satisfactoriamente las tareas asignadas.

---

# Documentación del Sprint 2

## 1. Sprint Grooming
El Sprint Grooming se llevó a cabo el **5 de noviembre** y tomó 1 hora. Su propósito fue estabilizar el Backlog y formalizar los cambios en los requisitos:

- **Eliminación Formal de RF-4.1**: Se detectó que la Historia de Usuario RF-4.1 (Establecer precio de canciones y álbumes) era innecesaria como tarea independiente y fue eliminada del Backlog. Su implementación se realizaría naturalmente durante RF-3.1 y RF-3.2.  

- **Ampliación y Renombre del Alcance (RF-2.x)**: Se oficializó el renombramiento y ampliación de las HU de gestión de perfil para incluir explícitamente la visualización y modificación de perfil de Oyente (RF-2.2), corrigiendo el alcance inicial.  

- **Movimiento de tareas entre sprints**: Debido a los retrasos, varias historias de usuario planificadas para este sprint se movieron al Sprint 3.

## 2. Sprint Planning 2
La planificación se llevó a cabo el **5 de noviembre** y tomó 1 hora.

- **Meta del Sprint**: Completar la gestión de perfiles de usuario (Artista y Oyente), resolver las transacciones/precios pendientes del S1 y comenzar con funcionalidades clave de la Epic 6 (Reproducción/Listas).  
- **Foco del Trabajo**: Sprint centrado en tareas pendientes de las Épicas 4 y 5, y nuevas tareas de la Épica 2:

  - **RF-4.2 y RF-4.3**: Modificación y visualización de precios  
  - **RF-5.1 y RF-5.2**: Compra de canciones y álbumes  
  - **RF-2.1 y RF-2.2**: Visualización y modificación de perfil

## 3. Sprint Retrospective
Formalizada el **12 de noviembre**, evaluando el periodo comprendido entre el 5 y el 12 de noviembre.

### Problemas Identificados
- Retrasos en la mayoría de las tareas individuales debido a la complejidad de integración de microservicios y ajuste de herramientas.  
- Arrastre de problemas de estimación del Sprint 1.

### Acciones de Mejora Aplicadas
- Movilización de recursos, reasignando personal entre diferentes tareas para aumentar el ritmo de desarrollo.  
- Mantener estimaciones de tiempo más realistas.  

### Decisión de Movilización
- Varias tareas se movieron al Sprint 3 debido a la complejidad no anticipada y tiempo consumido en tareas críticas (gestión de perfiles y transacciones).  
- Tareas de reproducción avanzada (RF-6.1 y RF-6.3) y otras de Épicas posteriores se vieron afectadas.

## 4. Sprint Review
El Sprint 2, planeado para finalizar el 12 de noviembre, se completó formalmente el **22 de noviembre**.

### Cierre y Estado Final
- Finalización satisfactoria, cerrando la mayoría de las tareas de gestión de perfiles y transacciones.  

### Resultados Clave (Imputación de Tiempo)
- **RF-4.x / RF-5.x (Precios y Compras)**: Completadas entre 3 y 4 de noviembre, con imputación de 13 horas (4h+2h+3h+4h).  
- **RF-2.1 / RF-2.2 (Gestión de Perfil)**: Completadas el 10 de noviembre, con imputación de 9 horas (5h+4h).  

### Conclusión
- El equipo demostró capacidad de adaptación superando retrasos iniciales.  
- Aunque varias tareas se movieron al Sprint 3, se completó el núcleo de funcionalidad de gestión de usuarios y validación del modelo de negocio, permitiendo el avance al siguiente ciclo.

---

# Sprint Planning 3 (GC04GPS25-120)

La planificación del Sprint 3 se lleva a cabo inmediatamente después del cierre tardío del Sprint 2.  

## 1. Meta del Sprint 3
- Completar funcionalidades restantes de **reproducción de contenido**, incluyendo reproducción avanzada (aleatorio/repetición).  
- Habilitar funciones iniciales de interacción del oyente (valoraciones y comentarios).  
- Consolidar funcionalidades centrales de la plataforma.

## 2. Capacidad y Duración
- **Duración Planificada**: 22 de noviembre – 28 de noviembre (aunque el tablero muestra inicio el 12 de noviembre).  
- **Capacidad del Equipo**: Se utiliza la capacidad ajustada y realista determinada en retrospectivos anteriores.  
- **ID de Gestión de Planning**: `GC04GPS25-120 MGT SPR 3. Sprint Planning`.

## 3. Sprint Backlog 3
- Compuesto por tareas para cerrar las Épicas 5, 6, 7, 8, 9 y 10.  
- Incluye tareas movidas del Sprint 2 por falta de tiempo.

## 4. Tareas de Gestión No Realizadas
- Debido a que el Sprint 3 no ha podido completarse dentro del plazo planificado (muchas tareas en estado **EN CURSO** o con fechas de cierre lejanas al 28 de noviembre), algunas tareas de gestión no se realizarán ni se documentarán.

## 📝 ACTA PRIMERA REUNIÓN DIARIA SCRUM - PROYECTO RESOUND

**Fecha:** 02/10/2025  
**Sprint:** 1  
**Día del Sprint:** 4 de 7  

### 👥 Asistentes
- **Fernando Parra Salomón** (Scrum Master)  
- **Carlos Crespo Clemente** (Product Owner)  
- **Pablo Calderón Gómez** (DevOps/QA)  

---

### 🚀 Actualizaciones

Durante la presente reunión se ha verificado y dado por formalmente concluidas las siguientes fases críticas de planificación:

#### 🔹 Análisis de Dependencias entre Requisitos
Se ha finalizado el mapeo completo de las relaciones de precedencia e interdependencias entre todos los requisitos funcionales y no funcionales, estableciendo las secuencias de desarrollo óptimas.

#### 🔹 Priorización del Product Backlog
Se ha completado el proceso de jerarquización de todos los ítems del backlog, resultando en una lista priorizada y consensuada que guiará el desarrollo iterativo.

#### 🔹 Estimación de Esfuerzo
El equipo de desarrollo ha culminado la estimación detallada empleando el sistema de *story points*, proporcionando una base métrica sólida para la planificación de capacidades y la asignación de tareas en los sprints subsiguientes.

### 📌 Compromisos para la Próxima Reunión

Para la próxima reunión, el equipo se ha comprometido a avanzar en las siguientes actividades críticas de planificación:

- Realizar el cálculo del esfuerzo requerido por el equipo para cada requisito y funcionalidad.  
- Elaborar la estimación global del proyecto considerando alcance y recursos.  
- Definir la planificación temporal del proyecto, adaptada al proceso de desarrollo Scrum con sprints de 1 semana.  
- Calcular el coste total del proyecto basado en los costes horarios del equipo y las estimaciones de esfuerzo.  

---

### 📅 Próxima Reunión Diaria

**Fecha:** 04/10/2025  
**Hora:** 10:00 AM  
**Duración:** 15 minutos máximo  

---

## 📝 ACTA SEGUNDA REUNIÓN DIARIA SCRUM - PROYECTO RESOUND

**Fecha:** 04/10/2025  
**Hora:** 17:30 AM  
**Duración:** 120 minutos  

### 👥 Asistentes
- **Fernando Parra Salomón** (Scrum Master)  
- **Carlos Crespo Clemente** (Product Owner)  
- **Pablo Calderón Gómez** (DevOps/QA)  
- **Samuel Vivas Jiménez** (Tech Lead)  

---

### 🚀 Actualizaciones

#### 🔹 Cálculo de Esfuerzo por Requisito
Se ha finalizado el cálculo detallado del esfuerzo (en horas/hombre) para cada requisito y funcionalidad, utilizando como base los *story points* asignados.

#### 🔹 Estimación Global del Proyecto
Se ha elaborado una estimación global que considera el alcance total priorizado y la capacidad del equipo, estableciendo una previsión de sprints necesarios.

#### 🔹 Cálculo del Coste Total
Basándose en las estimaciones de esfuerzo y los costes horarios del equipo, se ha calculado el coste total proyectado del proyecto.

### 📌 Compromisos para la Próxima Reunión

Para la siguiente reunión se realizará la **migración del proyecto a Project Libre** y se llevará a cabo la **revisión de toda la documentación**.

---

### 📅 Próxima Reunión Diaria

**Fecha:** 08/10/2025  
**Hora:** 17:30 AM  
**Duración:** 120 minutos  

---

## 📝 ACTA TERCERA REUNIÓN DIARIA SCRUM - PROYECTO RESOUND

**Fecha:** 08/10/2025  
**Hora de Inicio:** 17:30 AM  
**Duración:** 120 minutos  

### 👥 Asistentes
- **Fernando Parra Salomón** (Scrum Master)  
- **Carlos Crespo Clemente** (Product Owner)  
- **Pablo Calderón Gómez** (DevOps/QA)  
- **Samuel Vivas Jiménez** (Tech Lead)  

---

### 🚀 Actualizaciones y Discusión

#### 🔹 Migración a Project Libre
Se ha finalizado la migración a *Project Libre*. El equipo verificó que la información de esfuerzos y dependencias se reflejara correctamente.

#### 🔹 Revisión de Documentación
Se confirmó que los documentos están completos, son consistentes entre sí y se almacenan en el repositorio designado.

---

### 📅 Próxima Reunión Diaria

**Fecha:** 15/10/2025  
**Hora:** 17:30 AM  
**Duración:** 120 minutos

## 📝 ACTA CUARTA REUNIÓN DIARIA SCRUM - PROYECTO RESOUND

**Fecha:** 15/10/2025  
**Hora de Inicio:** 17:30 AM  
**Duración:** 120 minutos  

### 👥 Asistentes
- **Fernando Parra Salomón** (Scrum Master)  
- **Carlos Crespo Clemente** (Product Owner)  
- **Pablo Calderón Gómez** (DevOps/QA)  
- **Samuel Vivas Jiménez** (Tech Lead)  

---

### 🚀 Actualizaciones y Discusión

#### 🔹 Uso de Épicas
Se han creado épicas en JIRA para agrupar tareas relacionadas y facilitar el seguimiento del avance por funcionalidades principales.

#### 🔹 Subtareas
Se ha establecido la creación de subtareas para detallar acciones específicas y dividir el trabajo entre varios miembros del equipo.

#### 🔹 Sprints
Se implementó la planificación en 3 Sprints de 1 semana cada uno y en ellos implementamos las tareas respectivas.

#### 🔹 Tareas de Gestión
Se incluyeron las tareas de gestión(Sprint Grooming,Planning,Review;Retrospective) en cada sprint.

#### 🔹 Inclusión de descripciones de tareas
Se ha incluido en la descripción de cada tarea su respectiva historia de usuario.

---

### 📅 Próxima Reunión Diaria

**Fecha:** 22/10/2025  
**Hora:** 17:30 AM  
**Duración:** 120 minutos

## 📝 ACTA QUINTA REUNIÓN DIARIA SCRUM - PROYECTO RESOUND

**Fecha:** 22/10/2025  
**Hora de Inicio:** 17:30 AM  
**Duración:** 120 minutos  

### 👥 Asistentes
- **Fernando Parra Salomón** (Scrum Master)  
- **Carlos Crespo Clemente** (Product Owner)  
- **Pablo Calderón Gómez** (DevOps/QA)  
- **Samuel Vivas Jiménez** (Tech Lead)  

---

### 🚀 Actualizaciones y Discusión

#### 🔹 Uso de Links para Secuenciar Tareas
Se han utilizado enlaces entre tareas en JIRA para establecer dependencias y definir el orden lógico de ejecución.

#### 🔹 Uso de Labels para Agrupar Tareas
Se implementaron etiquetas (labels) para clasificar y filtrar tareas según su tipo, módulo o prioridad, facilitando la búsqueda y organización.

#### 🔹 Codificación en los Nombres para Ordenar y Agrupar Tareas
Se aplicó un sistema de codificación en los nombres de las tareas para identificar fácilmente su relación con épicas o componentes específicos. (RF 1 / RF 1.1/ RF 2 / etc…)

#### 🔹 Informe de Entrega
Se elaboró el informe correspondiente a la entrega, detallando el progreso realizado.

---

### 📅 Próxima Reunión Diaria

**Fecha:** 29/10/2025  
**Hora:** 17:30 AM  
**Duración:** 120 minutos

---

## ACTA SEXTA REUNIÓN DIARIA SCRUM
**Fecha:** 29/10/2025  
**Hora de Inicio:** 17:30 PM  
**Duración:** 120 minutos  

### 👥 Asistentes
- Fernando Parra Salomón (Scrum Master)  
- Carlos Crespo Clemente (Product Owner)  
- Pablo Calderón Gómez (DevOps/QA)  
- Samuel Vivas Jiménez (Tech Lead)  

### 🚀 Actualizaciones y Discusión
- **Inicio Oficial del Proyecto:** Confirmación del comienzo del proyecto, definición de objetivos generales, alcance inicial y metodología de trabajo.  
- **Revisión de la Visión del Producto:** Repaso de características básicas y necesidades a cubrir.  
- **Definición Inicial del Backlog:** Organización preliminar de los primeros requisitos en el backlog.  
- **Planificación del Entorno de Trabajo:** Configuración de repositorio, tablero de tareas, documentación compartida y entorno de desarrollo.  
- **Organización del Primer Sprint:** Definición de tareas básicas de configuración, análisis y diseño del sprint inicial.  

**📅 Próxima Reunión Diaria:** 05/11/2025 – 17:30 PM – 120 minutos  

---

## ACTA SÉPTIMA REUNIÓN DIARIA SCRUM
**Fecha:** 05/11/2025  
**Hora de Inicio:** 17:30 PM  
**Duración:** 120 minutos  

### 👥 Asistentes
- Fernando Parra Salomón (Scrum Master)  
- Carlos Crespo Clemente (Product Owner)  
- Pablo Calderón Gómez (DevOps/QA)  
- Samuel Vivas Jiménez (Tech Lead)  

### 🚀 Actualizaciones y Discusión
- **Revisión del Estado del Sprint 1 (29 Oct – 5 Nov):** Sprint no completado satisfactoriamente.  
- **Causa y Análisis del Retraso:**
  - Configuración Inicial: Setup del entorno y herramientas tomó más tiempo del estimado.  
  - Bloqueos por Dependencias: Retrasos por espera de resolución de dependencias.  
- **Estado Actual de las Tareas (En Desarrollo):**
  - RF-1.1 Registro de oyente  
  - RF-1.2 Registro de artista  
  - RF-1.3 Inicio de sesión  
  - RF-3.1 Subida de canciones sueltas  
  - RF-3.2 Subida de álbumes  
- **Acciones:** Modificación de estimaciones de tiempo y reasignación de recursos según retrasos.  

**📅 Próxima Reunión Diaria:** 12/11/2025 – 17:30 PM – 120 minutos  

---

## ACTA OCTAVA REUNIÓN DIARIA SCRUM
**Fecha:** 12/11/2025  
**Hora de Inicio:** 17:30 PM  
**Duración:** 120 minutos  

### 👥 Asistentes
- Fernando Parra Salomón (Scrum Master)  
- Carlos Crespo Clemente (Product Owner)  
- Pablo Calderón Gómez (DevOps/QA)  
- Samuel Vivas Jiménez (Tech Lead)  

### 🚀 Actualizaciones y Discusión
- **Cierre y Finalización del Sprint 1:** Todas las tareas completadas y movidas a estado 'Finalizado'.  
- **Retrasos Generalizados:** Complejidad en integración y ajustes de herramientas causaron esfuerzo adicional.  
- **Inicio del Sprint 2:** Enfoque en gestión de precios y creación de listas de reproducción.  
- **Tareas Actuales del Sprint 2 (En Desarrollo):**
  - RF-2.1 Visualización y Modificación de perfil de Artista  
  - RF-2.2 Visualización y Modificación de perfil de Oyente  
  - RF-2.3 Eliminación de perfil de artista / oyente  
  - RF-6.2 Creación de listas de reproducción  
- **Ajustes Estratégicos y Recursos:** Reasignación de recursos para mantener ritmo de desarrollo.  

**📅 Próxima Reunión Diaria:** 19/11/2025 – 17:30 PM – 120 minutos  

---

## ACTA NOVENA REUNIÓN DIARIA SCRUM
**Fecha:** 19/11/2025  
**Hora de Inicio:** 17:30 PM  
**Duración:** 120 minutos  

### 👥 Asistentes
- Fernando Parra Salomón (Scrum Master)  
- Carlos Crespo Clemente (Product Owner)  
- Pablo Calderón Gómez (DevOps/QA)  
- Samuel Vivas Jiménez (Tech Lead)  

### 🚀 Actualizaciones y Discusión
- **Cierre Exitoso del Sprint 2:** Todas las tareas completadas y probadas.  
- **Balance de Retrasos y Ajustes:** Recalibración de estimaciones y movilización de recursos permitió cumplir con plazos ajustados.  
- **Inicio del Sprint 3:** Enfoque en funcionalidades de administración y gestión de contenido avanzado.  
- **Tareas Actuales del Sprint 3 (En Desarrollo):**
  - RF-4.1 Establecer precio de canciones y álbumes  
  - RF-4.2 Modificar precio de canciones y álbumes  
  - RF-4.3 Visualización de precios para oyentes  
  - RF-5.1 Compra de canciones sueltas  
  - RF-5.2 Compra de álbumes completos  
- **Próximos Pasos:** Mantener disciplina en seguimiento diario y aplicar estimaciones más realistas.  

**📅 Próxima Reunión Diaria:** 26/11/2025 – 17:30 PM – 120 minutos

---

# Mejora de Calidad del Código (SonarCloud)

En esta sección se detalla el trabajo individual realizado por cada miembro del equipo para analizar la calidad del código mediante **SonarCloud** y resolver las incidencias detectadas (Code Smells, Bugs, Vulnerabilities).

## Participante: Carlos Crespo Clemente
**Microservicio:** Usuarios (Backend Python/FastAPI)

Se realizó la conexión del repositorio con SonarCloud mediante GitHub Actions y se resolvieron las siguientes incidencias para mejorar la fiabilidad y mantenibilidad del código:

* **Duplicidad de Código (Code Smell):** Se detectó que el literal `"Artista no encontrado"` estaba duplicado en 3 ocasiones dentro del servicio.
    * *Solución:* Se definió una constante global `ARTIST_NOT_FOUND_MSG = "Artista no encontrado"` y se refactorizó el código para utilizarla en todas las excepciones.
* **Fiabilidad/Seguridad (Bug):** Uso de `datetime.utcnow()`, el cual está deprecado y puede causar problemas de zona horaria.
    * *Solución:* Se sustituyó por el estándar moderno `datetime.now(timezone.utc)`.
* **Consistencia de Tipos (Bug):** La función de guardado de avatar indicaba que retornaba `str` pero en algunos caminos devolvía `None`, generando una inconsistencia de tipos.
    * *Solución:* Se actualizó el *type hint* de la función a `Optional[str]` para reflejar correctamente el comportamiento.
* **Rendimiento (Code Smell):** Uso de la función síncrona `open()` dentro de una función asíncrona (`async def`), lo que bloqueaba el bucle de eventos del servidor.
    * *Solución:* Se instaló la librería `aiofiles` y se refactorizó la escritura del archivo para usar `async with aiofiles.open(...)`, permitiendo operaciones de entrada/salida no bloqueantes.

## Participante: Fernando Parra Salomón
**Microservicio:** Contenidos (Backend Python/FastAPI)

Se realizó la conexión del repositorio con SonarCloud mediante GitHub Actions y se resolvieron diversas incidencias de mantenibilidad y estándares de codificación para mejorar la salud general del proyecto. Las correcciones principales fueron:

* **Estándares de Naming (Code Smell):** Se detectó el uso de la convención *camelCase* en parámetros como `nomCancion` e `idAlbum`, lo cual incumple la guía de estilo PEP-8 de Python que requiere *snake_case*.
    * *Solución:* Se refactorizaron los parámetros y sus usos dentro de la lógica de negocio, renombrándolos a `nom_cancion` e `id_album` para garantizar la consistencia del lenguaje.

* **Duplicidad de Código (Code Smell):** El literal `"Canción no encontrada"` aparecía duplicado explícitamente en 3 puntos distintos del controlador de canciones.
    * *Solución:* Se definió una constante global `SONG_NOT_FOUND` al inicio del módulo y se sustituyeron las cadenas literales por esta referencia única, facilitando futuras modificaciones.

* **Rendimiento y Redundancia (Code Smell):** Se identificó una llamada redundante a `list()` dentro de una función `sorted()`, lo cual generaba una lista intermedia innecesaria en memoria.
    * *Solución:* Se eliminó el *casting* explícito, pasando el iterable directamente a la función de ordenación, optimizando así la ejecución.

* **Código Muerto (Code Smell):** Existencia de bloques de código antiguo comentado en el inicializador de rutas (`__init__.py`), lo que dificultaba la legibilidad y mantenimiento.
    * *Solución:* Se realizó una limpieza del archivo eliminando definitivamente el código obsoleto comentado ("Clean Code").

## Participante: Samuel Vivas Jiménez
**Microservicio:** Estadísticas (Backend Java/Spring Boot)

Se integró el repositorio con SonarCloud para el análisis estático de código y se resolvieron múltiples incidencias de seguridad, mantenibilidad y arquitectura para asegurar la robustez del servicio. A continuación, se detallan las mejoras principales:

* **Vulnerabilidad de Asignación Masiva (Security Vulnerability):** Se detectó el uso directo de entidades de persistencia (`ReproduccionDocument`) como argumentos en los controladores, lo que exponía la base de datos a modificaciones no autorizadas de campos sensibles.
    * *Solución:* Se implementaron DTOs (Data Transfer Objects) como `ReproduccionDTO`, `CompraDTO` y `EstadisticasRequestDTO` para desacoplar la capa de persistencia de la API pública y filtrar los datos de entrada de forma segura.

* **Seguridad y SSRF (Security Vulnerability):** En `ContenidoService`, la construcción de URLs para llamadas externas se hacía concatenando cadenas con datos del usuario (email), lo que generaba riesgo de *Path Traversal*.
    * *Solución:* Se refactorizó el uso de `RestTemplate` para utilizar *URI Templates* (placeholders), delegando la codificación y saneamiento de parámetros al framework.

* **Arquitectura e Inyección de Dependencias (Code Smell):** Se utilizaba *Field Injection* (`@Autowired` en atributos) en los controladores y servicios, lo cual dificulta el testing y permite estados inconsistentes (variables mutables).
    * *Solución:* Se migró a **Inyección por Constructor** en `EstadisticasApiController`, `ValoracionesApiController` y `EstadisticasUpdaterService`, declarando las dependencias como `final` para garantizar la inmutabilidad.

* **Gestión de Transacciones (Bug):** Métodos anotados con `@Transactional` dentro de `EstadisticasUpdaterService` eran invocados internamente mediante `this`, lo que provocaba que Spring ignorara la transacción (*bypass* del Proxy).
    * *Solución:* Se implementó la auto-inyección del servicio (`self`) utilizando `@Lazy` en el constructor para asegurar que las llamadas internas pasen por el proxy transaccional correctamente.

* **Mantenibilidad y Complejidad Cognitiva (Code Smell):** Métodos como `getEstadisticasCanciones` y `getEstadisticasAlbumes` superaban el umbral de complejidad cognitiva permitido (17 y 27 puntos), dificultando su lectura.
    * *Solución:* Se refactorizó la lógica extrayendo bloques de código a métodos privados auxiliares (`inicializarMapaCanciones`, `calcularReproducciones`, etc.), reduciendo la complejidad y mejorando la legibilidad.

* **Observabilidad y Buenas Prácticas (Code Smell):** Uso generalizado de `System.out.println` y `System.err` para trazas, lo cual no es adecuado para entornos productivos.
    * *Solución:* Se reemplazaron todas las salidas de consola por un **SLF4J Logger** debidamente configurado.

* **Modernización y Estándares (Code Smell):** Ausencia de comentarios en constructores vacíos requeridos por Jackson y uso de sintaxis antigua.
    * *Solución:* Se añadieron comentarios explicativos a los constructores vacíos de los DTOs y se modernizó la sintaxis de Java (`instanceof`, `Stream.toList()`).

## Participante: Pablo Calderón Gómez
Microservicio: Frontend

* **Accesibilidad / Validación HTML (WCAG 2.1):** La etiqueta <label> no estaba asociada a un control en el formulario de álbumes.
    * *Solución:* Se reemplazó la estructura <div> + <label> por <fieldset> + <legend> para agrupar semánticamente los controles de "Canciones del álbum".

* **Calidad de Código / Complejidad de Funciones:** Existían funciones anidadas con más de 4–5 niveles de profundidad (incumplimiento de la regla javascript:S2004).
    * *Solución:* Se extrajeron funciones internas en funciones independientes y reutilizables (como cargarCanciones, crearElementoCancion), y se reemplazaron los callbacks .then() por async/await. Esto redujo la profundidad de anidamiento de 5–6 a 2–3 niveles, mejorando la legibilidad y testabilidad.

* **Calidad de Código / Accesibilidad:** Existencia de 24 líneas de código HTML comentado innecesario y etiquetas <label> sin asociar en el formulario de subida de canciones.
    * *Solución:* Se eliminó todo el código comentado obsoleto siguiendo principios de Clean Code.

* **Accesibilidad / Contraste de Color (WCAG 2.1 AA):** El gradiente del botón .btn-send no cumplía el contraste mínimo de 4.5:1 (contenía valores 2.8:1 y 3.9:1).
    * *Solución:* Se oscurecieron los colores del gradiente (#667eea → #4c51bf y #764ba2 → #5a3d7a), alcanzando ratios de 5.2:1 y 5.8:1, garantizando accesibilidad para usuarios con discapacidad visual.

* **Mantenibilidad y Complejidad Cognitiva (Code Smell):** Métodos como getEstadisticasCanciones y getEstadisticasAlbumes superaban el umbral de complejidad cognitiva permitido (17 y 27 puntos), dificultando su lectura.
    * *Solución:* Se refactorizó la lógica extrayendo bloques de código a métodos privados auxiliares (inicializarMapaCanciones, calcularReproducciones, etc.), reduciendo la complejidad y mejorando la legibilidad