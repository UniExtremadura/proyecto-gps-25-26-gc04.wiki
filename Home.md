# Definición de la empresa de desarrollo software

**SoundSphere Labs** es la empresa innovadora que gestiona **Resound**, una plataforma digital diseñada para artistas y sellos independientes que buscan autonomía y una relación directa con su audiencia. Inspirada en el espíritu de plataformas como *Bandcamp*, Resound se erige como un espacio equitativo donde los creadores retienen el control total sobre su música, sus precios y los derechos de autor, fomentando una comunidad genuina en torno al descubrimiento musical.

Nos diferenciamos mediante una interfaz intuitiva, herramientas de marketing integradas y un modelo de *revenue share* excepcionalmente favorable para el artista, asegurando que la mayor parte de cada venta directa de discografías, merchandising y streams apoye directamente el crecimiento de las carreras musicales.

En esencia, nuestra misión va más allá de la distribución: **empoderamos a los músicos para que construyan un futuro sostenible con su arte en el centro del escenario.**

---

# Definición del equipo de trabajo

Los roles clave son: el **Product Owner** (define el “qué”), el **Scrum Master** (facilita el proceso) y el **Equipo de Desarrollo** (define el “cómo”).
# 

| **ROL**           | **TRABAJADOR**              | **COSTE/HORA** |
|-------------------|-----------------------------|----------------|
| *Product Owner*   | Carlos Crespo Clemente      | 25 €/h         |
| *Scrum Master*    | Fernando Parra Salomón      | 23 €/h         |
| *Tech Lead*       | Samuel Vivas Jiménez        | 30 €/h         |
| *DevOps/QA*       | Pablo Calderón Gómez        | 20 €/h         |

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

# Definición de los requisitos

## Requisitos funcionales
Los requisitos funcionales describen las funcionalidades que debe ofrecer el sistema **Resound** para cumplir con los objetivos del proyecto y las necesidades de los usuarios.

### ÉPICOS

#### RF1: Registro y autenticación de usuarios (artistas y oyentes)
- **Registro de oyente**
  - *Historia de usuario:* Como oyente, quiero crear una cuenta con mi email para poder acceder a la plataforma.
  - *Subtareas / Criterios:*
    - Ingresar nombre, email y contraseña.
    - Verificar la contraseña y usuario correctamente.

- **Registro de artista**
  - *Historia de usuario:* Como artista, quiero crear una cuenta con mis datos para poder subir música.
  - *Subtareas / Criterios:*
    - Ingresar nombre artístico, email y contraseña.
    - Verificar la contraseña y usuario correctamente.

- **Inicio de sesión**
  - *Historia de usuario:* Como usuario registrado (oyente o artista), quiero iniciar sesión para acceder a mi perfil.
  - *Subtareas / Criterios:*
    - Ingresar email y contraseña.
    - Validar credenciales contra la base de datos.

---

#### RF2: Creación y gestión de perfiles de artista
- **Edición de perfil de artista**
  - *Historia de usuario:* Como artista, quiero editar mi perfil para mantener mi información actualizada.
  - *Subtareas / Criterios:*
    - Modificar nombre artístico o imagen.
    - Validar campos obligatorios.
    - Guardar cambios en la base de datos.

- **Visualización de perfil de artista**
  - *Historia de usuario:* Como oyente, quiero visualizar el perfil de un artista para conocer su información y música.
  - *Subtareas / Criterios:*
    - Mostrar nombre artístico e imagen.
    - Listar canciones publicadas del artista.

- **Eliminación de perfil de artista**
  - *Historia de usuario:* Como artista, quiero poder eliminar mi perfil si ya no deseo usar la plataforma.
  - *Subtareas / Criterios:*
    - Confirmar la acción antes de eliminar.
    - Eliminar todos los datos asociados al perfil.

---

#### RF3: Subida de contenido musical (álbumes, canciones sueltas, demos)
- **Subida de canciones sueltas**
  - *Historia de usuario:* Como artista, quiero subir canciones individuales para que los oyentes puedan escucharlas en la plataforma.
  - *Subtareas / Criterios:*
    - Seleccionar archivo de audio en formato válido (mp3).
    - Ingresar título de la canción y género.
    - Subir portada opcional.
    - Validar tamaño máximo permitido del archivo.
    - Guardar la canción en el perfil del artista.

- **Subida de álbumes**
  - *Historia de usuario:* Como artista, quiero subir un álbum completo para que los oyentes puedan escuchar todas las canciones agrupadas.
  - *Subtareas / Criterios:*
    - Ingresar título del álbum y año de publicación.
    - Subir portada del álbum.
    - Subir múltiples canciones asociadas al álbum.
    - Guardar el álbum en el perfil del artista.

---

#### RF4: Gestión de precios
- **Establecer precio de canciones y álbumes**
  - *Historia de usuario:* Como artista, quiero definir el precio de mis canciones y álbumes para poder vender mi música en la plataforma.
  - *Subtareas / Criterios:*
    - Ingresar precio para cada canción o álbum.
    - Guardar el precio en la base de datos asociada al contenido.

- **Modificar precios de canciones y álbumes**
  - *Historia de usuario:* Como artista, quiero actualizar el precio de mi música para ajustar mis ventas según el mercado.
  - *Subtareas / Criterios:*
    - Seleccionar contenido existente.
    - Cambiar el precio y guardar los cambios.

- **Visualización de precios para oyentes**
  - *Historia de usuario:* Como oyente, quiero ver el precio de canciones y álbumes antes de comprarlos para decidir si los adquiero.
  - *Subtareas / Criterios:*
    - Mostrar precio junto al contenido.

---

#### RF5: Venta directa de música
- **Compra de canciones sueltas**
  - *Historia de usuario:* Como oyente, quiero comprar canciones individuales para poder escucharlas de manera permanente.
  - *Subtareas / Criterios:*
    - Seleccionar la canción deseada.
    - Realizar el pago mediante método disponible.
    - Confirmar la compra y agregar la canción a la biblioteca del usuario.

- **Compra de álbumes completos**
  - *Historia de usuario:* Como oyente, quiero comprar un álbum completo para obtener todas las canciones de un artista en un solo pago.
  - *Subtareas / Criterios:*
    - Seleccionar el álbum.
    - Ver el precio total y desglose de canciones si aplica.
    - Realizar el pago y recibir confirmación.
    - Agregar automáticamente todas las canciones del álbum a la biblioteca del usuario.

- **Recepción de comprobante de compra**
  - *Historia de usuario:* Como oyente, quiero recibir un comprobante de compra para tener constancia de mi transacción.
  - *Subtareas / Criterios:*
    - Enviar recibo o factura por correo electrónico.
    - Mostrar confirmación de compra en la interfaz.
