# M1 · U4 — Estrategia de Construcción del Producto

> **Módulo 1:** Introducción y Conceptos Fundacionales del Product Management
> Cómo se planifica un producto, desde la reunión diaria hasta la visión a varios años: backlog, roadmap, Planning Onion, canvases de negocio, historias de usuario, Story Mapping, Flow Framework y planificación ágil de releases. Cierra el Módulo 1.
> 👉 [Fichas de repaso](/modulo-1/unidad-4/fichas.md) · [Apuntes de la clase del 2/12](/modulo-1/unidad-4/clase-02-12.md)

## Objetivos de la unidad

- Entender las distintas formas y métodos para planificar un producto, su desarrollo y su evolución.
- Adquirir conocimientos sobre Planning Onion, Historias de Usuario y modelos de negocio o Canvases.
- Incorporar la visión del Flow Framework como marco de referencia para gestionar productos.

## Mapa conceptual

```mermaid
mindmap
  root((Estrategia de construcción))
    Backlog de Producto
      Lista única, pública y dinámica
      Prioridad única por valor
      Estimación y granularidad
    Product Roadmap
      Largo y corto plazo
      Por funcionalidades o por objetivos
      Internos y externos
      Caso Marvel
    Planning Onion
      Visión, Roadmap, Release
      Iteración, Diario
    Business Canvas
      Business Plan
      Business Model Canvas, 9 bloques
      Lean Canvas
    Historias de Usuario
      3 C
      COMO, QUIERO, PARA
    Story Mapping
      Backbone
      Walking Skeleton
      MVP y releases
    Flow Framework
      Features, Defects, Risks, Debt
      Métricas de flujo
    Releases ágiles
      Discovery y Delivery en paralelo
```

> **Idea fuerza de la unidad:** planificar es un trabajo en **varios niveles a la vez**. Lo operativo (el día, la iteración) y lo estratégico (el roadmap, la visión) conviven y se alimentan entre sí.

---

## 1. Backlog de Producto

El **Backlog de Producto** es una **lista única, pública y dinámica** con una secuencia **ordenada** de features (funcionalidades) del producto. Algunas tienen una estimación de alto nivel de esfuerzo o complejidad. Representa el **"Qué"** esperado del producto, sin preocuparse por el **"Cómo"**: es el **alcance**.

```mermaid
flowchart LR
  B((Backlog de<br/>Producto))
  B --- P["📢 Pública y única<br/>todos ven qué se hace<br/>y qué no"]
  B --- D["🔄 Dinámica<br/>siempre evoluciona,<br/>se suman ítems en<br/>cualquier momento"]
  B --- PR["🥇 Prioridad única<br/>no hay dos ítems con<br/>la misma prioridad"]
  B --- E["📏 Estimaciones<br/>más precisas arriba,<br/>opcionales abajo"]
  B --- G["🧩 Granularidad<br/>épicas grandes,<br/>historias chicas"]
```

| Característica | Qué significa |
|---|---|
| **Lista pública y única** | Da **visibilidad y transparencia**: cualquier persona interesada puede ver en qué trabaja el equipo y qué viene después, sin ambigüedad sobre qué se está haciendo y qué no. |
| **Dinamismo** | Las features cambian por cambios legales, de negocio o tecnológicos, mejor entendimiento del problema, feedback de usuarios o ideas que surgen del uso. Es **diametralmente opuesto** a la gestión tradicional, que busca evitar cambios al alcance. El backlog es "abierto": cualquiera puede sumar ítems, **con aprobación del Product Manager**. |
| **Priorización** | **SIEMPRE** una secuencia única: un ítem tiene más prioridad que otro, nunca empatan. Se prioriza por el **valor para el negocio** una vez implementado. |
| **Estimaciones** | Cada ítem suele tener una estimación aproximada de esfuerzo o complejidad. Son **más precisas para los más priorizados** y opcionales (con mucha incertidumbre) para los de abajo. Así no se gasta esfuerzo en ítems que quizás nunca se hagan, y se estima con más contexto cuando llega el momento. |
| **Granularidad** | Los ítems pueden tener tamaños distintos, pero conviene que sean parecidos a medida que se acerca su implementación (para no mezclar funcionalidades enormes con chiquitas). Los ítems chicos suelen escribirse como **Historias de Usuario**; los grandes se llaman **temas o Épicas**. |

**Criterios para cuantificar el valor de un ítem:**

- Beneficios medibles de implementarlo (dinero, cantidad de usuarios nuevos).
- Penalidades de no implementarlo en un momento dado, o **costo de posponerlo**.
- Riesgos de la implementación.
- Coherencia con la estrategia de negocio de la organización.
- Valor diferencial frente a la competencia.

**Ejemplo de granularidad:** "Contar con un módulo de Contabilidad" (épica) frente a "Agregar un filtro de Tipo de Producto al Reporte de Ventas" (historia).

> **Sin un norte claro, no se sabrá cuál es el próximo paso, o si el paso anterior fue correcto.**

## 2. Product Roadmap

En un **Roadmap** se especifican los futuros lanzamientos (fechas y próximas versiones del producto) y sus nuevas funcionalidades, con un **detalle a muy alto nivel**.

> "Los planes no valen nada, pero planear es esencial." (Dwight Eisenhower)

Lo importante es el **proceso de planificar** (pensar cómo evolucionará el producto), incluso más que el resultado final, que es el roadmap. En muchas organizaciones es **confidencial**: en manos de la competencia tiene valor.

> **El objetivo principal del Roadmap es comunicar cómo irá evolucionando un producto a lo largo del tiempo según la información actual.**

Ese pronóstico ayuda a **priorizar decisiones**, **calmar ansiedades**, alinearse con los usuarios y **negociar los recursos** para ejecutarlo.

### ¿Qué tan extenso tiene que ser?

**Depende:** de la audiencia, del objetivo, del contexto y de la fase del producto. La unidad lo divide en dos:

| | Largo plazo | Corto plazo |
|---|---|---|
| **Horizonte** | Más de un año | Hasta 2 o 3 meses (el release actual) |
| **Para qué** | Visualizar qué etapas tienen que ocurrir y en qué orden. Alinear la estrategia de negocio y organizar acuerdos y contratos que tardan. | Operativo: productos nuevos o que buscan innovación. Foco en objetivos concretos y acotados. |
| **Cómo se ve** | Suele dividirse por trimestre (**Q**, de *Quarter*) el primer año | Lo de releases posteriores es un **pronóstico o intención**, no un compromiso firme: se revisa según resultados y contexto |
| **Ejemplos** | OneDrive para empresas (Microsoft, Ignite 2016), rediseño de Google Calendar (2017), roadmap de **Facebook a más de 10 años** (F8 2016) para transmitir visión y alinear áreas | — |

### Por funcionalidades o por objetivos

```mermaid
flowchart LR
  subgraph F["Basado en funcionalidades"]
    direction TB
    F1["R1<br/>Funcionalidad 1<br/>Funcionalidad 2<br/>Funcionalidad 3"] --> F2["R2<br/>Funcionalidad 4<br/>Funcionalidad 5"]
  end
  subgraph O["Basado en objetivos"]
    direction TB
    O1["R1 · Objetivo 1<br/>funcionalidades a, b"] --> O2["R2 · Objetivo 2<br/>funcionalidades c, d, e"]
  end
```

| | Orientado a funcionalidades (features) | Orientado a objetivos |
|---|---|---|
| **Se ordena por** | Grupos de funcionalidades: "pagos con tarjeta", "envío a domicilio", "plazo fijo online" | Objetivos de valor: aumentar margen, ganar share de mercado, reducir deuda técnica, cambio tecnológico |
| **Qué fija** | El **QUÉ** y casi siempre también el **CÓMO** | Deja abierto **CÓMO** lograrlo: se pueden validar hipótesis y cambiar |
| **Cuándo sirve** | Entornos muy estables, dominios conocidos, cuando se puede anticipar todo (poco probable) | Incertidumbre, complejidad, innovación |
| **Riesgo** | Restringe la experimentación | Genera ansiedad o desconfianza en alta gerencia, proveedores o perfiles tradicionales por "falta de certeza" |

En el de funcionalidades, las features tienen que estar alineadas con la **visión y estrategia** del producto. Es el más usado en organizaciones tradicionales.

En el de objetivos, es **rol del PM** sumar a los desconfiados al proceso: dar feedback activo de resultados y usar métricas efectivas (por ejemplo **OKRs**) para decidir con datos (**data-driven**). El ejemplo de la unidad (Robbin Schuurman, Scrum.org) es un *Goal Oriented Product Roadmap* con filas de **fecha, nombre del release, objetivo, features y métricas**.

**¿Cuál elegir? La matriz de Roman Pichler:**

```mermaid
quadrantChart
  title Qué tipo de roadmap usar (Roman Pichler)
  x-axis Producto nuevo --> Producto maduro
  y-axis Mercado nuevo --> Mercado maduro
  quadrant-1 Orientado a funciones
  quadrant-2 Orientado a objetivos
  quadrant-3 Orientado a objetivos
  quadrant-4 Orientado a objetivos
```

Solo con **mercado maduro y producto maduro** conviene el roadmap por funciones. En los otros tres casos, por objetivos. Es una simplificación, pero sirve de guía: si tenemos un producto maduro en un mercado estable y queremos **rejuvenecerlo** con algo disruptivo, conviene pasar a objetivos hasta estabilizarse y después volver a un roadmap predictivo.

### Según su audiencia

| Tipo | Audiencia | En qué enfocarse |
|---|---|---|
| **Interno** | **Ejecutivos** | Estrategia, retorno de la inversión, posición en el mercado. Asegurar apoyo y financiamiento durante toda la construcción. |
| **Interno** | **Equipo que construye** | Más concreto y con plazo más corto. El PM tiene que ser muy transparente y **consensuar un roadmap creíble** en el que todos confíen. |
| **Interno** | **Equipo comercial** (si existe) | Generar interés y facilitar acuerdos, pero **sin fechas fijas ni alcance muy detallado** para que no prometan lo que puede no cumplirse. |
| **Externo** | Clientes, prospectos, usuarios interesados | **Beneficios** del producto, visual y fácil de entender, sin documentos largos. Evitar fechas específicas (sobre todo al principio) para no perder confianza ni quedar atados a un camino antes de aprender. |

### Caso Marvel (MCU)

Ejemplo de un roadmap que transmite visión y horizonte, pero se adapta:

```mermaid
flowchart LR
  A["Fines de 2014<br/>Se presenta la Fase 3<br/>del universo Marvel"] --> B["Inicio de 2015<br/>Acuerdo con Sony:<br/>entra Spiderman.<br/>Se ajusta sin perder<br/>la esencia"]
  B --> C["Mitad del roadmap<br/>Contrataciones, acuerdos,<br/>resultados de TV:<br/>se reordenan los<br/>últimos pasos"]
```

> Los cambios no son "errores": son **decisiones por aprendizaje o nuevas oportunidades**.

### Template de roadmap de portfolio

La unidad muestra un template tipo diagrama de Gantt para varios productos de un portfolio, por trimestre y mes, con:

- **Barras** por MVP, épica u objetivo de cada producto.
- **Habilitadores:** dependencias entre versiones de distintos productos (flechas entre filas).
- **Hito:** una fecha a tener en cuenta (Cyber Monday, una salida al mercado), marcada como línea vertical.

Se puede mantener con planillas de cálculo, Confluence o herramientas parecidas.

## 3. Planning Onion

Uno de los enfoques más aceptados de planificación: **cinco niveles de detalle**, desde la reunión diaria hasta la visión de largo plazo. Se basa en las **features** para generar **valor temprano**, apoyado en **Pareto**: el **80% del valor** lo da el **20% de las entregas**.

```mermaid
flowchart TB
  subgraph V["🌍 Visión · más de 3 años · se revisa cada ~6 meses o anual"]
    subgraph R["🗺️ Roadmap · se revisa semanal, mínimo una vez por mes"]
      subgraph RE["📦 Release · táctico: épicas, historias, flujos, wireframes"]
        subgraph I["🔁 Iteración · 2 a 4 semanas"]
          D["☀️ Diario · standup"]
        end
      end
    end
  end
```

| Capa | Horizonte y revisión | Qué se planifica |
|---|---|---|
| **Visión** | Más de 3 años. La más **estable**, pero se revisa cada ~6 meses o anualmente. | El futuro del producto a largo plazo. |
| **Roadmap** | Se revisa con más frecuencia que la visión: hasta **semanal**, como mínimo **mensual**. | Releases sin mucho detalle (menos todavía los más lejanos). |
| **Release** | Nivel **táctico**, se deriva del roadmap. | El **backlog de release**: épicas, historias de usuario, diagramas de flujo, bocetos y wireframes. |
| **Iteración** | Al inicio de cada ciclo de **2 a 4 semanas** como mucho. | Características y funcionalidades concretas dentro del release. |
| **Diario** | Todos los días. | **Standup** o reunión de sincronización: obstáculos, avances, plan de ultra corto plazo. |

> **Un buen Product Manager trabaja en multiniveles de planificación del Producto**, por ejemplo con el Planning Onion.

## 4. Business Canvas

Técnicas para lograr una visión de producto grande, inspiradora, concisa y compartida, de la más tradicional a la más innovadora.

```mermaid
flowchart LR
  BP["📄 Business Plan<br/>documento de 3 a 5 años,<br/>~40 páginas, teórico"] --> BMC["🧩 Business Model Canvas<br/>9 bloques en una hoja<br/>(Osterwalder)"]
  BMC --> LC["🚀 Lean Canvas<br/>adaptado a startups<br/>(Ash Maurya)"]
```

### Business Plan (Plan de Negocio)

Declara los objetivos y cómo se planea cumplirlos: contexto, estudios, análisis, conclusiones y datos de mercado. Foco en los próximos **3 a 5 años**, para mostrar sustentabilidad y estrategia. Es parecido a un **PRD**, pero centrado solo en el negocio.

**La contra:** puede terminar en un documento de **40 páginas** de hipótesis y conclusiones basadas en análisis teórico, con poca validación concreta y mucho esfuerzo para producirlo, leerlo y entenderlo. Por eso es un formato **un tanto anticuado**.

### Business Model Canvas (Cuadro de modelo de negocio)

Herramienta de gestión estratégica de **Alex Osterwalder** que estructura el plan de negocio de forma **simple, visual y rápida**. Es un estándar de la industria y está en herramientas online como Miro. El número indica el orden sugerido para completarlo:

| Alianzas Clave **(8)** | Actividades Clave **(6)** | Propuesta de Valor **(2)** | Relación con los Usuarios **(4)** | Segmentos de Usuarios **(1)** |
|:---:|:---:|:---:|:---:|:---:|
| | Recursos Clave **(7)** | | Canales **(3)** | |
| **Estructura de Costos (9)** | | | **Flujo de Ingresos (5)** | |

| # | Bloque | Pregunta clave |
|---|---|---|
| 1 | **Segmentos de usuarios** | ¿Quiénes son nuestros usuarios o clientes target? ¿Qué piensan, sienten y hacen? Mirar la **cantidad** de segmentos (un sitio de noticias como Infobae o Página/12 tiene dos mercados: lectores y empresas que publicitan) y su **composición** (los distintos tipos de "personas"). |
| 2 | **Propuesta de valor** | ¿Qué problemas o necesidades resolvemos? ¿Por qué nos elegirían sobre las alternativas? Lo más crítico o diferencial. |
| 3 | **Canales** | Medios para comunicar, promocionar, vender, comercializar y dar soporte (App Store, sitio web…). |
| 4 | **Relación con los usuarios** | ¿Cómo interactuamos? ¿Atención dedicada, centro de contacto o comunicación impersonal? Ojo: algunos tipos de contacto pueden tener costo extra. |
| 5 | **Flujo de ingresos** | ¿Cómo ganamos dinero con la propuesta de valor? Puede haber distintos flujos según segmento o servicio. |
| 6 | **Actividades clave** | Las tareas cruciales para que funcione el producto y el negocio. |
| 7 | **Recursos clave** | Los activos necesarios para las actividades clave. |
| 8 | **Alianzas clave** | Actividades y recursos importantes que no son parte de nuestro negocio y pueden o deben cubrirse con socios. |
| 9 | **Estructura de costos** | ¿Cómo se comportan los costos fijos y variables? Al escalar, ¿crecen lineal, exponencial, o hay fijos hasta cierto valor? |

> **Nota:** para los recursos clave, el material dice que se distinguen tres tipos: "Producto, Alcance e infraestructura". En el canvas original de Osterwalder los recursos clave se clasifican como **físicos, intelectuales, humanos y financieros**. Si lo preguntan, citá lo del material y aclará lo de Osterwalder.

### Lean Canvas

Adaptación del Business Model Canvas con el espíritu **Lean Startup**, creada por **Ash Maurya** (*Running Lean*, *Scaling Lean*). Busca que el canvas sea más **accionable** con la incertidumbre de una startup.

| ➕ Se agrega | Por qué |
|---|---|
| **Problema** | La mayoría de las startups fallan por gastar recursos en el producto equivocado. Alinea a todos en qué se busca resolver. "Un problema bien establecido es un problema mitad resuelto" (Charles Kettering). |
| **Solución** | Una vez entendido el problema. Mantenerla **chica** asegura estar alineados con el **MVP**. |
| **Ventajas diferenciales** | Algo que **no se puede copiar ni comprar fácilmente**: el diferencial clave sobre cualquier alternativa. |
| **Principales métricas** | "Lo que no puede medirse no puede gestionarse" (Peter Drucker). En una startup hacen falta mediciones claras y rápidas para validar hipótesis. |

| ➖ Se quita | Por qué |
|---|---|
| **Recursos clave** | En una startup la estructura es mínima y lo básico ya está claro: detallarlo no aporta. |
| **Actividades clave** | Si buscamos un MVP, las actividades clave son las necesarias para lograrlo: ni una más, ni una menos. |
| **Relación con los clientes** | Al empezar siempre hay que buscar relación **directa** con el cliente para maximizar feedback y validación. |
| **Alianzas clave** | Puede volverse crítico al optimizar el negocio, pero al principio se trata dentro de costos o canales. |

**Truco para acordarse:** el Lean Canvas cambia lo **operativo** (recursos, actividades, relación, alianzas) por lo que una startup **no sabe todavía** (problema, solución, diferencial, métricas).

## 5. Historias de Usuario

Las **historias de usuario** (*user stories*) vienen de **eXtreme Programming (XP)** y describen **ítems de valor para el usuario**. Son muy populares en el desarrollo de productos, sobre todo de software.

> "Narrar historias revela significado sin cometer el error de definirlo." (Hannah Arendt)

**Mike Cohn** (*User Stories Applied*): en lugar de usar el backlog para describir funcionalidades, temas a investigar, defectos y demás, el backlog **debe describir ítems de valor para el usuario**. No es obligatorio usarlas, pero ayudan a que el backlog sea **entendible por todos**.

### Las 3 C (Ron Jeffries)

```mermaid
flowchart LR
  C1["🃏 Card · Tarjeta<br/>antes físicas,<br/>hoy virtuales"] --> C2["💬 Conversación<br/>tarjeta chica a propósito:<br/>es una invitación a<br/>conversar, no una<br/>especificación"] --> C3["✅ Confirmación<br/>cómo se valida que está<br/>terminada: criterios<br/>de aceptación"]
```

### Formato estándar

No hay estructura obligatoria, pero esta se volvió el estándar:

> **COMO** rol o usuario
> **QUIERO** objetivo o meta
> **PARA** razón o motivación

**Ejemplo:**

> **COMO** cliente del e-commerce
> **QUIERO** acceder fácilmente a los elementos del carrito de compras
> **PARA** conocer y modificar mi selección de compra actual

El formato orienta sobre qué información tiene que tener la historia, pero es una herramienta a discreción: el objetivo es **entender el alcance** de una funcionalidad o de parte de ella.

## 6. Story Mapping

Un backlog en forma de **lista** es limitado para ver rápido los temas, encontrar agrupaciones y priorizar entre ellos. El **User Story Mapping** de **Jeff Patton** visualiza el backlog en **dos dimensiones**: a lo ancho, el flujo del usuario en el tiempo; a lo alto, la prioridad.

| | Actividad 1 | | Actividad 2 | Actividad 3 | |
|---|---|---|---|---|---|
| **Backbone** | Tarea | Tarea | Tarea | Tarea | Tarea |
| **MVP** | Historia | Historia | Historia | Historia | Historia |
| ― ― ― | ― ― ― | ― ― ― | ― ― ― | ― ― ― | ― ― ― |
| **Release 1** | Historia | | Historia | Historia | |
| ― ― ― | ― ― ― | ― ― ― | ― ― ― | ― ― ― | ― ― ― |
| **⬇ Prioridad** | Historia | | | Historia | |

*(→ el tiempo corre de izquierda a derecha; ↓ cuanto más abajo, menos prioridad. Las líneas son los cortes de release.)*

### Los 6 pasos

```mermaid
flowchart TB
  P1["1 · Conversar el problema<br/>y armar la columna vertebral<br/>(backbone): actividades y tareas"] --> P2["2 · Descomponer cada actividad<br/>en historias de alto nivel o épicas<br/>(todavía sin priorizar)"]
  P2 --> P3["3 · Priorizar<br/>más arriba = más prioridad,<br/>considerando valor y costo"]
  P3 --> P4["4 · Walking Skeleton<br/>el flujo completo de la<br/>forma más simple"]
  P4 --> P5["5 · Extender al MVP<br/>sumarle 'músculos' para<br/>llegar a la viabilidad"]
  P5 --> P6["6 · Próximos releases<br/>roadmap de mayor plazo,<br/>no escrito en piedra"]
```

1. **Conversar sobre el problema** con los involucrados (con Personas o un taller de relevamiento). El resultado es el flujo de alto nivel: roles, acciones y lugares del proceso. Ejemplo: *"llega un usuario y hace un pedido; hay que buscar los productos en el depósito y preparar la entrega mientras se le hace una factura que debe pagar"*. Eso da la **columna vertebral (backbone)**: una fila de **actividades** del usuario, seguida por una fila de **tareas**.
2. **Descomponer** cada actividad en historias de muy alto nivel (a veces épicas). Sin preocuparse todavía por priorizar: la idea es que aparezcan temas para conversar.
3. **Priorizar** bajando el nivel de abstracción: se ordena físicamente por **cercanía al encabezado** (más arriba, más prioritario), asociando valor con costo o complejidad.
4. **Walking Skeleton** ("esqueleto andante", de **Alistair Cockburn**): el primer nivel de ítems críticos que **completa el flujo de la forma más simple** y que más valor entrega (al usuario o en aprendizaje). Suele usarse para feedback **interno** y confirmar viabilidad.
5. **Extender al MVP:** el esqueleto es todavía más básico que un MVP y no alcanza la "viabilidad" (le faltan **músculos** para moverse). Se agrega lo mínimo necesario para tener el MVP.
6. **Definir los próximos releases** según las prioridades. Da un roadmap de mayor plazo, que **no queda escrito en piedra**: el feedback marca los ajustes.

El ejemplo real de la unidad es un story map en una pared con **3 viajes (journeys)** distintos, los **cortes de releases** marcados y una zona de **riesgos e hipótesis** explícitos.

> **Walking Skeleton vs MVP:** el esqueleto camina (el flujo anda de punta a punta) pero no es viable; el MVP ya tiene lo mínimo para que un usuario real lo use y aprendamos.

## 7. Features, Bugs, Risk/Compliance y Technical Debt (The Flow Framework®)

**The Flow Framework®** es un marco creado por el **Dr. Mik Kersten** para el trabajo ágil y orientado a productos centrados en software, en todo tipo de organizaciones pero con foco en las **grandes**.

- Nació para ser **100% escalable** y no se apoya en otro framework (no necesita Scrum, por ejemplo).
- Está **inspirado en Lean**.
- Busca dar **visibilidad y un marco de gestión** al desarrollo de productos con o de software.

### Los 4 pilares del trabajo

La idea central: **todo el trabajo de un producto se divide en 4 tipos**.

```mermaid
flowchart TB
  T((Todo el trabajo<br/>de un producto))
  T --- F["✨ Features<br/>valor directo al usuario<br/>y al negocio"]
  T --- D["🐞 Defects<br/>calidad de lo que<br/>se entrega"]
  T --- R["🛡️ Risks<br/>seguridad, regulaciones,<br/>gobernanza"]
  T --- DB["⛓️ Debt<br/>todo lo que hace al<br/>equipo más lento"]
```

| Pilar | Qué es | Si el PM no invierte… |
|---|---|---|
| **Features** (funcionalidad) | El trabajo que hay que hacer: la funcionalidad que queremos en el producto, por ejemplo como historias de usuario. | El producto **pierde relevancia** y momento de mercado. |
| **Defects** (defectos) | No existe software sin defectos: al liberar una funcionalidad, trae "errores". Son los clásicos defectos de calidad. | El producto es defectuoso, afecta a los usuarios y **pierde reputación** y momento de mercado. |
| **Risks** (riesgos) | Lo que "rodea" a la funcionalidad sin ser crear features ni corregir defectos: **seguridad, cumplimiento de regulaciones y normas, temas administrativos y de gobernanza**. | Pone "justamente" **en riesgo** su reputación y la del producto. Algo puede pasar y va a pasar, incluso con **problemas legales**. |
| **Debt** (deuda técnica) | Todo lo que hace al equipo o al trabajo **más lento e ineficiente**, ahora o a futuro: soluciones que funcionan hoy pero no escalan, no poder diagnosticar bien los defectos, etc. | A mediano o largo plazo **cae la capacidad de entregar features y resolver defectos**. Es como hacer deporte con el cuerpo "atado". |

> **Según el Flow Framework, un producto exitoso tiene que invertir tiempo, de forma cuantificable, en los 4 pilares.**

> **En organizaciones poco maduras y de corta visión solo se mira a los Features.** El desarrollo de un producto es mucho más amplio: Defectos, Riesgos y Deuda Técnica merecen igual atención.

Un punto fuerte: permite **medir y explicar a sponsors e interesados** cómo se divide el trabajo y en qué invertir. Por ejemplo, si se posterga mucho la deuda técnica, crece y pone en riesgo las nuevas funcionalidades.

### Métricas del Flow Framework

```mermaid
flowchart LR
  DIS["Flow Distribution<br/>¿cómo repartimos<br/>el trabajo?"] --> VEL["Flow Velocity<br/>¿cuánto entregamos?"]
  VEL --> TIM["Flow Time<br/>¿cuánto tarda<br/>cada ítem?"]
  TIM --> LOA["Flow Load<br/>¿cuánto hay<br/>en curso? (WIP)"]
  LOA --> EFF["Flow Efficiency<br/>¿cuánto tiempo<br/>esperamos?"]
  EFF --> BIZ["Business Results<br/>Value · Cost ·<br/>Quality · Happiness"]
```

| Métrica | Qué mide |
|---|---|
| **Flow Distribution** (distribución) | Cómo se reparte el trabajo entre los 4 pilares. La primera y más intuitiva. Un producto **nuevo** se enfoca en Features y después da lugar a Riesgos y Deuda; uno **maduro** hace un poco de cada pilar todo el tiempo. |
| **Flow Velocity** (velocidad) | El tamaño de lo que efectivamente **se entrega**, por pilar y en total. Complementa a la distribución: una divide el trabajo, la otra mide lo entregado. |
| **Flow Time** (tiempo de ciclo) | El clásico **cycle time / lead time**: desde que un ítem está listo para trabajarse hasta que está terminado. Por pilar y en total. |
| **Flow Load** (carga o WIP) | El **trabajo en curso**, para no sobrecargar a las personas ni al equipo. |
| **Flow Efficiency** (eficiencia) | Tiempo **productivo** sobre tiempo de **espera**. Similar a lo que se mira en Lean. |
| **Connect to Business Results** | Conectar con resultados de negocio: **Value** (facturación o cantidad de usuarios del producto o feature), **Cost** (cuánto costó desarrollar un ítem, sea feature, deuda, riesgo o defecto), **Quality** (cualitativa: reputación, prestigio) y **Happiness** (cualitativa: valor no monetario, cómo la organización valora un ítem, por ejemplo algo que nunca se había podido hacer). |

> Puente con Lean: Flow Load y Flow Efficiency son el **WIP** y el **tiempo de espera** que ya vimos como desperdicio en [LSS · Puente con Product](/lean-six-sigma/puente-product.md).

## 8. Planificación Ágil de Releases

El roadmap expresa la **estrategia** y muestra los hitos en que dividimos el "viaje". **Ejemplo del viaje por Europa:** en el roadmap van los vuelos (inicio, fin y escalas); las visitas entre vuelos son segmentos más chicos que se planifican después, con más detalle, prioridades y margen para cambiar sobre la marcha. Esos segmentos son los **releases**, y en esta etapa se describen con sus **objetivos y/o funcionalidades** esperadas.

El **plan de release** expresa cómo se espera alcanzar los objetivos con definiciones más concretas. Suele haber **varios releases dentro de un roadmap de 3 a 6 meses**. Foco: **¿qué debe realizarse?**

### Discovery y Delivery

```mermaid
flowchart LR
  subgraph DIS["🔍 Discovery · descubrir"]
    direction TB
    d1["¿Qué necesitan los usuarios?"] --> d2["¿Qué hipótesis son<br/>las más riesgosas?"]
  end
  subgraph DEL["🚚 Delivery · entregar"]
    direction TB
    e1["Construir"] --> e2["Entregar un producto<br/>de calidad"]
  end
  DIS <-- "en paralelo,<br/>se retroalimentan" --> DEL
```

Todo producto tiene dos ciclos (**tracks** o "vías"):

- **Discovery:** descubrir qué necesitan los usuarios, con al menos un mínimo de exploración para saber qué hipótesis son las más riesgosas y hacia dónde ir.
- **Delivery:** la construcción en sí, donde se suele poner más esfuerzo de gestión. Su tarea es entregar un producto de calidad.

> ⚠️ Es muy común verlos como **etapas secuenciales**, pero **no lo son: ocurren en paralelo**.

**¿Quién hace cada cosa?**

- El **Product Manager** valida y define la **dirección** del producto. No está solo, y en la construcción en sí solo da soporte al equipo.
- El **Equipo** (idealmente **cross-funcional y auto-organizado**) tiene el **ownership** del desarrollo. Así los dos ciclos se retroalimentan.
- **Diseño (UXD) y desarrollo trabajan a la par**, en interacción constante: para que lo construido sea lo diseñado, para entender las limitaciones técnicas al diseñar y para que todos entiendan **el porqué** de un camino y no otro.

**¿Esto no genera retrabajo?** Solo si creemos que ajustar una funcionalidad según el aprendizaje empírico no tiene valor. La alternativa es invertir meses en una versión "final", algo contradictorio: **ningún producto exitoso está en su versión final hasta que deja de usarse**.

> **No queremos maximizar la "eficiencia" para implementar ideas que nadie validó** en forma de productos o funcionalidades que nadie necesitaba. Buscamos **acortar el ciclo** (y el costo) entre la idea y la cocreación de valor. Y no está "validado" hasta que lo usan **usuarios reales, en el mundo real, con resultados de negocio reales** (Marty Cagan, *Discovery vs Delivery*).

> **Elegí siempre la hipótesis, riesgo o pregunta que más te asusta**, identificá el experimento para aprender, hacelo y usá ese aprendizaje para cambiar lo necesario o avanzar sobre lo validado (Jeff Patton, *Dual Track Development*).

## 9. Conclusiones

- Planificar un producto es algo **serio y grande**: hay cuestiones **operativas y tácticas** y otras de **horizonte largo**, hasta de años. Ambas se complementan y conviven todo el tiempo.
- El PM tiene que invertir tiempo considerable para que el producto cubra **todos los frentes**: la funcionalidad de corto plazo, los defectos y las cuestiones estratégicas.
- Hay muchos modelos para ayudar, desde **Canvases** hasta marcos con foco en software como el **Flow Framework**.

```mermaid
flowchart LR
  V["Visión"] --> C["Canvas<br/>modelo de negocio"]
  C --> RM["Roadmap<br/>por objetivos o features"]
  RM --> SM["Story Map<br/>MVP y releases"]
  SM --> BL["Backlog priorizado<br/>historias de usuario"]
  BL --> IT["Iteraciones y día a día<br/>4 pilares del Flow Framework"]
  IT -. aprendizaje: discovery + delivery .-> RM
```

### Cierre del Módulo 1

Con esta unidad se completa el recorrido del módulo: **por qué** productos y ágil (U1), **qué** producto y para quién (U2), **cómo** idearlo, validarlo y lanzarlo (U3) y **cómo planificar su construcción** (U4).

---

## Autores y referentes citados

| Persona o fuente | Por qué aparece |
|---|---|
| Dwight Eisenhower | "Los planes no valen nada, pero planear es esencial" |
| Roman Pichler | Matriz para elegir roadmap por funcionalidades o por objetivos |
| Robbin Schuurman (Scrum.org, 2017) | Ejemplo de *Goal Oriented Product Roadmap* |
| Alex Osterwalder | Creador del Business Model Canvas |
| Ash Maurya | Creador del Lean Canvas (*Running Lean*, *Scaling Lean*) |
| Charles Kettering | "Un problema bien establecido es un problema mitad resuelto" |
| Peter Drucker | "Lo que no puede medirse no puede gestionarse" |
| Hannah Arendt | "Narrar historias revela significado sin cometer el error de definirlo" |
| Mike Cohn | *User Stories Applied*: el backlog debe describir ítems de valor para el usuario |
| Ron Jeffries | Las 3 C de las historias de usuario |
| Jeff Patton | *User Story Mapping* y *Dual Track Development* |
| Alistair Cockburn | Walking Skeleton (esqueleto andante) |
| Mik Kersten | Creador de The Flow Framework® |
| Marty Cagan | *Discovery vs Delivery*: validado = usuarios reales, mundo real, resultados reales |
| Microsoft, Google, Facebook | Ejemplos de roadmaps de largo plazo (OneDrive, Google Calendar, Facebook a 10 años) |
| Marvel Cinematic Universe | Caso de roadmap externo que se adapta sin perder la esencia |

## Preguntas de repaso

1. ¿Qué es el Backlog de Producto y cuáles son sus cinco características?
2. ¿Por qué no puede haber dos ítems del backlog con la misma prioridad? ¿Con qué criterios se mide el valor?
3. ¿Por qué las estimaciones son más precisas arriba del backlog?
4. ¿Cuál es el objetivo principal de un roadmap?
5. ¿Qué diferencia hay entre un roadmap de largo y uno de corto plazo?
6. Compará el roadmap orientado a funcionalidades con el orientado a objetivos. ¿Cuándo conviene cada uno según Pichler?
7. ¿Qué tiene que tener en cuenta el PM al presentar el roadmap a ejecutivos, al equipo, a comerciales y a clientes?
8. ¿Qué enseña el caso Marvel sobre los roadmaps?
9. ¿Cuáles son las cinco capas del Planning Onion y con qué frecuencia se revisa cada una?
10. ¿Por qué el Business Plan se considera anticuado?
11. Nombrá los 9 bloques del Business Model Canvas en su orden sugerido.
12. ¿Qué agrega y qué quita el Lean Canvas, y por qué?
13. ¿Cuáles son las 3 C de las historias de usuario? Escribí una con el formato estándar.
14. ¿Qué resuelve el Story Mapping que un backlog en lista no resuelve? Nombrá sus 6 pasos.
15. ¿Qué diferencia hay entre Walking Skeleton y MVP?
16. ¿Cuáles son los 4 pilares del Flow Framework y qué pasa si no se invierte en cada uno?
17. Nombrá las métricas del Flow Framework.
18. ¿Discovery y Delivery son etapas secuenciales? ¿Quién hace cada uno?
19. ¿Por qué el enfoque ágil de releases no es "retrabajo"?

Respuestas en las [fichas de repaso](/modulo-1/unidad-4/fichas.md).
