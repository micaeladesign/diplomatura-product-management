# M2 · U1 — Experiencia de Usuario

> **Módulo 2:** User Experience y Tecnologías en la era del Software
> Los principales aspectos del diseño de la experiencia del usuario con el producto y su entorno: empatía, clientes vs usuarios, Personas, User Journeys, el "por qué" de los problemas, desarrollo guiado por hipótesis, usabilidad, coherencia, accesibilidad e idioma.
> 👉 [Fichas de repaso](/modulo-2/unidad-1/fichas.md) · [Apuntes de clase 9/12](/modulo-2/unidad-1/clase-09-12.md)

## Objetivos de la unidad

- Conocer herramientas para entender las necesidades de los usuarios.
- Aprender a definir soluciones basadas en hipótesis.
- Entender los principios del diseño de interfaces de usuario.

## Mapa conceptual

```mermaid
mindmap
  root((Experiencia de Usuario))
    Empatía
      Comportamiento racional y emocional
      Factores del usuario, sociales, culturales, del producto
      UX como paraguas
    Clientes vs Usuarios
      Usuario usa, cliente paga
      CX incluye a UX
    Personas
      Alan Cooper
      Persona Grid y segmentación
      Primarias, secundarias, servidas, anti
    User Journeys
      Línea de tiempo emocional
      Divergencia
    Genoma de Contenido
      Señales de usuarios, contenido y uso
    Círculo Dorado
      Por qué, Para qué, Para cuántos
    Trazabilidad
      Registrar todo lo que hace el usuario
    Hipótesis
      HDD y método científico
      CREEMOS QUE, RESULTARÁ EN, EXITOSO CUANDO
    Interfaces
      Percepción, modelo mental, atención, memoria
      Carga cognitiva mínima
    Coherencia, Accesibilidad, Idioma
```

> **Idea fuerza de la unidad:** como PM buscamos el **mínimo esfuerzo mental (cognitivo)** del usuario y experiencias **agradables y significativas**. Para eso hay que entender a fondo **quién** usa el producto, **qué siente** y **por qué** tiene el problema, antes de saltar a la solución.

---

## 1. Empatía con el Usuario

En un mercado globalizado (por ejemplo, las app stores) se puede llegar, al menos en potencia, a muchísimas personas: en 2021 más de **3000 millones** tenían un smartphone. Eso cambió la forma de trabajar con usuarios:

- Con pocos usuarios en una sola región, la necesidad de customización y empatía es menor. En un mercado enorme crece (un ejemplo simple: **soportar varios idiomas**).
- El mercado es más grande, pero también hay **muchos más competidores**: presión por productos mejores y más cuidados.

**UX (User Experience)** es la **evolución y maduración del concepto de usabilidad**: no se limita a mejorar la productividad del usuario en las interacciones, sino que intenta resolver la **causa raíz** (el problema) que dio origen al producto.

En la interacción persona-tecnología, además del **comportamiento racional** (habilidades y procesos cognitivos) hay algo quizás más importante: el **comportamiento emocional**. Se puede ver desde **3 visiones**:

| Visión | Qué es |
|---|---|
| **Emociones durante la interacción** | Qué siente el usuario en cada interacción con el producto. |
| **Estado de "humor"** | Cómo se encuentra la persona en ese momento, mientras usa el producto. |
| **Sentimientos pre-asociados** | Conceptos y experiencias pasadas, por ejemplo expectativas sobre una marca. |

Las emociones **afectan la atención y el rendimiento** del usuario y, en consecuencia, **cómo valora el producto**. Por eso importa conocer sus estados emocionales y sus causas, sobre todo las que dependen del **diseño del producto** (lo que podemos trabajar como PMs). El diseño puede evocar emociones de forma **explícita** ("me encanta este producto") o **implícita** (la estética).

> **Definición de UX:** "la percepción, sensación, respuesta emocional, sentimiento, valoración y satisfacción del usuario respecto a un producto, resultado directo de la interacción con el mismo".

### Factores que condicionan la experiencia

```mermaid
flowchart LR
  UX((Experiencia<br/>de Usuario))
  U["👤 Del usuario<br/>el estereotipo:<br/>de quién se trata"] --> UX
  S["👥 Sociales<br/>'todos tienen<br/>el producto X'"] --> UX
  C["🌐 Culturales<br/>'está de moda<br/>tener el producto X'"] --> UX
  P["📦 Del producto<br/>diseño, estética,<br/>características técnicas<br/>(lo que controlamos)"] --> UX
```

**UX como "paraguas":** por su visión holística, consolida todas las otras disciplinas (diseño técnico, publicidad, comunicación del producto, diseño gráfico, estrategia comercial…). Todo puede abordarse desde el punto de vista empático del usuario.

La cantidad de profesionales de UX creció de forma sostenida (gráfico de Nielsen Norman Group, *100 years of UX*): **llegó para quedarse**. Para un PM es esencial tener **al menos un profesional de UX muy cerca** al dar forma al producto.

## 2. Clientes vs Usuarios, en qué concentrarse

¿Son lo mismo? **No.**

| | Quién es |
|---|---|
| **Usuario** | Quien efectivamente **usa** el producto. |
| **Cliente** | Quien **paga** por el producto. |

En escenarios simples son la misma persona; en los reales suelen estar separados. **Ejemplo:** un streaming en un hogar (Netflix, Disney+): alguien paga, pero lo usan hijos, roommates o amigos a los que se les "presta".

Otros autores distinguen tres figuras:

- **Consumidor:** la persona que compra el producto.
- **Cliente:** la que compra habitualmente (un consumidor habitual).
- **Usuario:** la que usa el producto.

### CX vs UX

```mermaid
flowchart TB
  subgraph CX["🏢 CX · Customer Experience: todas las experiencias con la marca"]
    direction LR
    A["Servicio al cliente<br/>(soporte)"]
    B["Proceso de ventas"]
    C["Postventa"]
    D["Branding"]
    UX["🧑‍💻 UX<br/>interacción con<br/>el producto"]
  end
```

La **experiencia del cliente (CX)** es más general: la suma de todas las experiencias del cliente con una marca, en todos los canales y momentos. Es cómo percibe la marca, la confianza para seguir comprando y el hablar bien de ella. **UX es parte de CX.**

> En Producto nos centramos **casi exclusivamente en los usuarios**: son ellos los que van a influir en los clientes.

### Concepto de Persona y Segmentación

La técnica **"Persona"** la creó el desarrollador de software **Alan Cooper**: los primeros conceptos son de **1983** (prototipos con datos de entrevistas informales) y se popularizó con su libro ***The Inmates are Running the Asylum*** (1999).

**El principio:** definir un tipo de usuario creando un **personaje** que lo interprete. Así no pensamos en un **rol**, sino en un **individuo en particular**. Esa es su gran diferencia con los casos de uso o las historias de usuario, que están pensados para un rol (el "actor").

El personaje representa **objetivos y comportamiento hipotético** de alguien que creemos usuario. La información sale de **entrevistas**: características, metas, motivaciones, habilidades, capacidades, contexto socioeconómico, etc.

- Se generan **varias personas**, pero el foco va en **la más habitual**.
- Un buen número de referencia: **entre 3 y 5 personas** (tiene que ser finito).
- A veces sirven personas **"antagónicas"**: para las que **no** diseñamos, para validar los límites del alcance.

**Beneficios:**

- Facilita **priorizar** según qué tan bien una funcionalidad satisface a una o más personas.
- Da una **cara humana**, que genera más empatía.
- **Alinea al equipo** en un grupo de usuarios consistente y específico.

**Consejos de Alan Cooper:**

1. **No inventar personas: descubrirlas** como subproducto de la investigación de requerimientos.
2. Escribir personas **específicas**, no generales. Lo que tiene que ser flexible es el **diseño del producto**, no la persona.
3. Conocer los **objetivos** de las personas, para saber qué debe y qué no debe hacer el sistema.

> "Si no pensamos quiénes son nuestros usuarios, y cómo son ellos, es muy difícil que usen nuestro producto."

**Persona Grid:** hay decenas de plantillas; se puede usar una adaptada a la situación. La unidad muestra una grilla típica con foto y nombre, datos demográficos, objetivos, frustraciones, motivaciones y contexto, y un ejemplo de persona para **Disney+**.

**Segmentación:** otra forma de entender a las personas es dividir el mercado potencial con un criterio. Por ejemplo, por edad: *el adolescente, el profesional con experiencia, el casi retirado/a, el retirado*. Sirve para arrancar la definición de personas.

## 3. Primary Personas, Secondary Personas y otras categorías

```mermaid
flowchart TB
  P1["❤️ Primary<br/>sin mejor alternativa o fan:<br/>nuestro público principal"]
  P2["🔁 Secondary<br/>nos eligen por ser mejor opción<br/>o por no conocer otra:<br/>pueden cambiarse fácil"]
  P3["🎯 Served<br/>no usan el producto,<br/>pero se ven afectados:<br/>los usuarios de nuestros usuarios"]
  P4["🚫 Anti-personas<br/>ni lo usan ni las afecta:<br/>no objetivo, dan contexto"]
  P1 --> P2 --> P3 --> P4
```

| Categoría | Quién es | Ejemplo o nota |
|---|---|---|
| **Primary personas** (primarias) | No tienen una solución mejor o son **fans** del producto. Nuestro **principal público objetivo**. | Son un público cautivo, **pero igual hay que cuidarlos**. |
| **Secondary personas** (secundarias) | Nos **eligen** sobre otro porque lo consideran mejor opción, o porque no conocen otro producto. | Un público que **puede variar fácilmente**. |
| **Served personas** ("servidas") | Los clientes de nuestros clientes o los usuarios de nuestros usuarios: **no usan** el producto pero **se ven afectados**. | El público al que se le muestra una presentación hecha con Google Docs: si falla, los afecta. |
| **Anti-personas** | **Ni usan ni se ven afectadas** por el producto. Público no objetivo y no alcanzable. | Se describen para dar **contexto** a las otras clases. |

## 4. User Journeys

El **User Journey** (camino o viaje del usuario) describe una **línea de tiempo** de cómo vive el usuario su experiencia en su situación actual. Incluye todos los eventos cuando quiere usar un producto o servicio: **alta u obtención, uso, reclamos, hasta la baja o descarte**. Los eventos van ordenados por dependencias, con su **impacto en el usuario: positivo, neutro o negativo**.

```mermaid
xychart-beta
  title "Ejemplo: cena en un restaurante (cómo se siente el usuario)"
  x-axis ["Reserva", "Llegada", "Espera mesa", "Pedido", "Comida", "Cuenta", "Salida"]
  y-axis "Emoción" -3 --> 3
  line [1, 2, -2, 1, 3, -1, 2]
```

*(Ilustrativo: el material muestra una cena en un restaurante y una visita real al museo Smithsonian.)*

**Cómo se dibuja** (no hay un modelo exacto, pero casi siempre hay un pasaje de estado en el tiempo):

- **Eje horizontal:** los momentos por los que pasa el usuario.
- **Eje vertical:** cómo **siente** cada experiencia, de lo más negativo a lo más positivo.
- Se marcan los **puntos críticos** y los puntos **visibles** para el usuario (interacción) e **invisibles** (procesos internos y del producto).

### Empatizar = divergencia

Esta etapa (**Empatizar**) termina con el problema **desglosado en su contexto** para los prototipos de usuario elegidos. Es una etapa de **expansión o divergencia**: el problema se amplía y aparecen otros que no teníamos.

**Ejemplo:**

> **Problema inicial:** "Disminución de accidentes de tránsito con peatones en la ciudad".
> **Se terminó con:** el peatón al cruzar avenidas · el pasajero al subir y bajar del colectivo · accidentes de peatones con ciclistas · chicos que salen de la escuela y cruzan la calle · etc.

⚠️ A veces en esta etapa ya se empiezan a recortar problemas porque no se pueden conocer todos los tipos de usuarios: es la **primera selección**.

## 5. Genoma de Contenido

Además de los usuarios, **el contenido** de un producto es muy importante. Aplica a productos que presentan contenidos: desde apps con rasgos de redes sociales (**Tinder, Instagram**) hasta las que concentran materiales digitales (**SlideShare, Pinterest**).

El **Genoma de Contenido** caracteriza los contenidos a partir de **señales** que vienen de tres fuentes:

```mermaid
flowchart LR
  U["👤 Usuarios"] --> G((Genoma de<br/>Contenido))
  C["📄 El contenido<br/>en sí"] --> G
  US["📊 El uso"] --> G
  G --> R["Entender mejor<br/>los contenidos<br/>del producto"]
```

## 6. Necesidades y Problemas versus Soluciones (círculo dorado)

Hay que invertir **mucho esfuerzo y foco en entender las necesidades y los problemas** de los usuarios. Parece obvio, pero siempre aparece la tendencia a **"diseñar inmediatamente la solución"** sin entender el problema a fondo, sin validar qué haremos y, sobre todo, **por qué**.

> **Secreto profesional de los buenos PMs:** usar todo lo posible las palabras mágicas **"¿Por qué?"**, después **"¿Para qué?"** y además **"¿Para cuántos?"**.

### El Círculo Dorado de Simon Sinek

```mermaid
flowchart LR
  W["❤️ WHY · Por qué<br/>muy pocas organizaciones<br/>lo tienen claro"] --> H["⚙️ HOW · Cómo"] --> WH["📦 WHAT · Qué<br/>casi todas saben<br/>qué hacen"]
```

La mayoría de las organizaciones tienen claro **qué hacen** (WHAT), pero muy pocas **por qué lo hacen** (WHY). Lanzamiento, funcionalidad, usuarios potenciales: todo importa **"una vez que hayamos entendido el centro del problema"**.

Preguntas que un PM tiene que hacerse:

- ¿Por qué el usuario tiene ese problema?
- ¿Por qué debería resolverlo yo?
- ¿Por qué debemos invertir en esta solución?
- ¿Por qué debería pagar por este producto?
- ¿Por qué mi equipo de desarrollo no quiere desarrollar esta alternativa?
- ¿Por qué mi propuesta de valor es diferente a la de mis competidores?

Todo esto es **muy anterior al "Solutioning"** (pensar alternativas de solución). Llegar a resolver lo central y no meros efectos requiere **mucha práctica**: no es una ciencia exacta.

> **"Saltar" a desarrollar un producto o una funcionalidad sin entender a detalle el "Porqué" está absolutamente desaconsejado.**

Conexión: el Círculo Dorado ya apareció en la [clase del 18/11](/modulo-1/unidad-2/clase-18-11.md), aplicado a la visión de una empresa.

## 7. Trazabilidad de las acciones de los Usuarios

Poder **monitorear y después reconstruir** las acciones de los usuarios: en un home banking o una app, ver exactamente **por dónde transita y dónde acciona**. Hoy se puede ver incluso **en línea**.

| | User Journey | Trazabilidad |
|---|---|---|
| **Qué busca** | **Diseñar**, normalmente de antemano, cómo debe ser la interacción (o describir lo que pasa habitualmente). | **Registrar todo lo que ocurre**, de un paso al siguiente, y poder **correlacionarlo**. |
| **Le importa** | Generar un buen viaje. | No el diseño, sino **establecer qué pasó y en qué orden**. |

**Ejemplo del smartphone:** qué apps se instalan, cuánto duran instaladas, cuánto y en qué horarios se usan, qué características del teléfono se usan y en qué orden, cada cuánto se apaga o se carga, cuánto pierde señal, cuándo usa wifi…

> **Cuanta más información tenga el PM, mejores serán sus decisiones** y las del equipo. La trazabilidad también es el **orden** de las acciones (qué primero, qué segundo, qué último).

## 8. Desarrollo Guiado por Hipótesis

En el **Hypothesis Driven Development (HDD)** todo lo que hacemos es un trabajo para **validar o descartar una idea**. No construimos funcionalidades para siempre: **evaluamos qué funciona y qué no**. Anda muy bien cuando el costo de desarrollo **no es tan alto** (por ejemplo, en software).

- Usa un **paradigma experimental** para probar empíricamente si una funcionalidad genera **retorno de inversión y satisfacción** de los usuarios.
- Pone el grueso de los recursos en **validar el producto en acción**, minimizando el análisis teórico y la planificación detallada, para decidir si conviene invertir más.
- Es difícil predecir la conducta de los usuarios: validar permite **avanzar bajando la incertidumbre** con aprendizaje.
- Requiere un **cambio de paradigma** y **libertad para experimentar**, sabiendo que varios experimentos se van a descartar. Tan importante como eso: **evidencia medible** para decidir y dirigir el roadmap.

### El método científico, paso a paso

```mermaid
flowchart LR
  A["1 · Observar"] --> B["2 · Formular<br/>hipótesis"] --> C["3 · Diseñar el<br/>experimento"] --> D["4 · Definir<br/>indicadores"] --> E["5 · Realizar el<br/>experimento"] --> F["6 · Evaluar<br/>resultados"] --> G["7 · Aceptar o<br/>rechazar"]
  G -- "si hace falta,<br/>nueva hipótesis" --> B
```

### Formato de las hipótesis

| Formato historia de usuario | Formato hipótesis (historia de negocio) |
|---|---|
| **CÓMO** ‹rol› | **CREEMOS QUE** ‹esta capacidad› |
| **QUIERO** ‹objetivo/deseo› | **RESULTARÁ EN** ‹resultado/outcome› |
| **PARA QUÉ** ‹beneficio esperado› | **SERÁ CONSIDERADO EXITOSO CUANDO** ‹métrica/s› |

### Ejemplo: stock en tiempo real en un e-commerce

```mermaid
flowchart TB
  I["💡 Idea: mostrar cómo baja el stock<br/>en tiempo real para incentivar la compra"] --> T{"¿Camino tradicional<br/>o HDD?"}
  T -- "Tradicional" --> TR["Refinar, estimar<br/>y quizás desarrollar"]
  T -- "HDD" --> X["Experimento A/B con stock ficticio:<br/>desarrollo solo visual, patrón simple<br/>y fijo en algunos productos.<br/>Listo en menos de 48 h"]
  X --> M["Seguimiento 2 semanas:<br/>conversión +1,98%<br/>(se esperaba +5%)"]
  M --> D["Igual se suma al backlog:<br/>la inversión se recupera"]
```

- Umbral: si la conversión subía **más de 5%**, el aumento de rentabilidad pagaba el desarrollo en menos de un mes.
- Resultado: **+1,98%**, menor a lo esperado, pero el PO y el equipo deciden incluirlo igual sabiendo que la inversión se recupera.

> **CREEMOS QUE** visibilizar la disminución del stock en tiempo real
> **RESULTARÁ EN** una mayor conversión de operaciones
> **SERÁ CONSIDERADO EXITOSO CUANDO** la tasa de conversión de esos productos aumente un 5% o más

> **El desarrollo basado en hipótesis trabaja sobre nuevas ideas por medio de experimentos, iterando hasta llegar a un resultado o hasta comprobar que la idea original no era viable.**

## 9. Diseño de Interfaces, Usabilidad

### ¿Cuánto memoriza un usuario?

La **memoria de plazo medio** retiene elementos unos **30 segundos**. Con la cadena `AFBEIQAOXRTAFASSTTYBBA` recordamos **unas 5 letras** (a veces 7 u 8). Con la misma cadena en pares, `AF BE IQ AO XR TA…`, recordamos **unos 5 pares**: o sea, **más letras**.

> **Las habilidades cognitivas importan, y mucho.** La interfaz tiene que ser natural y sencilla y **reducir la carga cognitiva**: evitar códigos, abreviaturas y todo lo que exija un ejercicio intelectual, por simple que sea.

### Los 13 principios, en 4 grupos

```mermaid
flowchart TB
  subgraph PE["👁️ Percepción"]
    p1["1 Legibilidad"]
    p2["2 Límites absolutos"]
    p3["3 Procesamiento directo"]
    p4["4 Redundancia"]
    p5["5 Elementos distinguibles"]
  end
  subgraph MM["🧠 Modelo mental"]
    p6["6 Realismo pictórico"]
    p7["7 Parte móvil"]
  end
  subgraph AT["🎯 Atención"]
    p8["8 Minimizar esfuerzo<br/>de interacción"]
    p9["9 Compatibilidad<br/>por proximidad"]
    p10["10 Fuentes múltiples"]
  end
  subgraph ME["💾 Memoria"]
    p11["11 Información visual"]
    p12["12 Ayuda predictiva"]
    p13["13 Consistencia"]
  end
```

| # | Principio | Qué dice | Ejemplo |
|---|---|---|---|
| | **Percepción** | | |
| 1 | **Legibilidad** | Si no se pueden diferenciar los elementos, la interfaz no sirve. | Problemas de color, o "todo luce igual". |
| 2 | **Límites absolutos** | No hacer que el usuario juzgue una variable por **una sola** dimensión (color, tamaño, volumen). | "Rojo" puede significar cosas distintas según el contexto: no atarlo a un único concepto. |
| 3 | **Procesamiento directo** | Las señales se interpretan directo: si contradicen lo esperado, hay conflicto. | Un semáforo con la luz verde arriba de la roja. |
| 4 | **Redundancia** | Una señal repetida se entiende mejor. | Siempre el mismo sonido reconocible ante un error. |
| 5 | **Elementos distinguibles** | Eliminar similitudes innecesarias y remarcar diferencias. | ABA 1977 vs ABA 1980; 52 vs 53. |
| | **Modelo mental** | | |
| 6 | **Realismo pictórico** | La interfaz se ve como la variable que representa. | Temperatura alta más arriba que la baja. |
| 7 | **Parte móvil** | Lo que se mueve, se mueve como espera el usuario. | El volumen sube girando en sentido horario. |
| | **Atención** | | |
| 8 | **Minimizar el esfuerzo de interacción** | Lo más frecuente, más cerca. | No desparramar los indicadores por todo el tablero de un auto. |
| 9 | **Compatibilidad por proximidad** | Si dos elementos están juntos es porque se relacionan. | Las flechas de cambiar álbum (>>) cerca de las de cambiar canción (>). |
| 10 | **Fuentes múltiples** | Visual y auditivo a la vez refuerzan la atención. | Indicador visual y sonoro al mismo tiempo. |
| | **Memoria** | | |
| 11 | **Información visual** | El usuario no tiene que recordar cómo usarlo: el diseño lo guía. | El gráfico que indica cómo abrir un paquete. |
| 12 | **Ayuda predictiva** | Lo proactivo es más efectivo que lo reactivo. | El cartel que avisa que más adelante viene una bifurcación. |
| 13 | **Consistencia** | Los viejos hábitos se transfieren fácil: la memoria de largo plazo recuerda interfaces viejas. | Cuanto más lo aprovechemos, más intuitiva la interfaz. |

**Truco para acordarse:** *"Pe-Mo-A-Me"*: **Pe**rcepción (5), **Mo**delo mental (2), **A**tención (3), **Me**moria (3).

## 10. Coherencia de Diseño y Experiencia de Usuario

Hay que evitar el famoso **"Frankie"** (por Frankenstein): un producto que se ve como una **suma de partes que no hacen un todo**. Por ejemplo: un set de colores en una parte y otro en otra; acciones muy simples en una sección y muy complicadas en otra; mucho de algo en un lugar y nada en otro.

- El diseño y la experiencia tienen que ser **armoniosos**: el mismo nivel de calidad y eficiencia **en cada paso del User Journey**.
- El usuario percibe el producto como **una experiencia completa y única**, desde la contratación hasta el cierre.

```mermaid
flowchart LR
  A["🔗 Contratación"] --- B["🔗 Uso"] --- C["⚠️ Soporte<br/>(eslabón débil)"] --- D["🔗 Cierre"]
```

> **La cadena es tan fuerte como su eslabón más débil.** El departamento impecable con una pérdida de agua bajo la bacha; el mejor televisor con el botón de apagado del control roto; el auto con una puerta que no cierra bien.

## 11. Accesibilidad

Para la RAE, accesibilidad es "calidad de ser de fácil acceso". En producto: **el grado en que cualquier producto puede ser usado por todos los usuarios posibles**, independientemente de sus capacidades técnicas, cognitivas o físicas. La idea es **igualar condiciones**.

- Se incluye como un punto más del diseño, muchas veces a través del **Diseño Universal**: productos aptos para el mayor número de usuarios **sin adaptaciones**. Ejemplo básico: que se pueda usar igual con **cualquiera de las dos manos**.
- No es solo sobre discapacidad, aunque se asocie: **favorece a todos los usuarios** porque da mejores diseños.
- Para discapacidades: interfaces **perceptibles, operables y comprensibles** de distintas maneras. Ejemplo web: lectura por **síntesis de voz**, **personalizar** la visualización (tamaño de letra, colores) y navegar **sin mouse** (teclado o pantalla táctil).

> **Pensarla de antemano:** hacer accesible un producto ya construido suele ser complejo y a veces **imposible** (pensemos dónde está el volante de un auto).

## 12. Idioma de un Producto

El lenguaje de un producto tiene grandes implicancias: **no siempre se puede traducir de forma simple**.

| Problema | Ejemplo |
|---|---|
| **Espacio** para nombrar algo | Español: *Rebaja* · Inglés: *Sale* · Alemán: *Sonderangebot* o *Schlussverkauf* |
| **Otro alfabeto** | Japonés: 出てくる (el ejemplo del material) |
| **Fechas y números** | 1/12/21 es el **1 de diciembre** en Latinoamérica y el **12 de enero** en Estados Unidos |

> La gestión de idiomas y **localizaciones** puede ser más compleja y relevante de lo que parece.

## 13. Conclusiones

- Hay mucho detrás del diseño de experiencia de usuario, **mucho más que el diseño de interfaces**.
- El PM busca el **mínimo esfuerzo cognitivo** del usuario y experiencias **agradables y significativas**.
- Es más que recomendable contar con **(al menos) un profesional de UX (UXD)** al lado del PM.
- El PM tiene que tener una **formación mínima en UX** para trabajar mejor con ese profesional y tener mejores herramientas para definir y mantener productos.

## Autores y referentes citados

| Persona o fuente | Por qué aparece |
|---|---|
| Alan Cooper | Creador de la técnica de Personas; *The Inmates are Running the Asylum* (1999) |
| Simon Sinek | El Círculo Dorado: WHY, HOW, WHAT |
| Nielsen Norman Group | *100 years of UX*: crecimiento de los profesionales de UX |
| Netflix, Disney+ | Ejemplo de cliente que paga vs usuarios que usan; persona de Disney+ |
| Google Docs | Ejemplo de served persona |
| Tinder, Instagram, SlideShare, Pinterest | Productos de contenido (Genoma de Contenido) |
| Museo Smithsonian | Ejemplo real de User Journey |
| Real Academia Española | Definición de accesibilidad |

## Preguntas de repaso

1. ¿Qué es UX y en qué se diferencia de la usabilidad?
2. ¿Desde qué 3 visiones se puede observar el comportamiento emocional del usuario?
3. ¿Qué factores condicionan la experiencia de usuario? ¿Cuál controlamos?
4. ¿Qué diferencia hay entre usuario, cliente y consumidor? ¿Y entre CX y UX?
5. ¿Quién creó la técnica de Personas y en qué se diferencia de un rol o actor?
6. ¿Cuántas personas conviene tener y qué consejos da Alan Cooper?
7. Explicá las 4 categorías de personas con un ejemplo de cada una.
8. ¿Qué muestra un User Journey en cada eje? ¿Por qué Empatizar es una etapa de divergencia?
9. ¿Qué es el Genoma de Contenido y de dónde vienen sus señales?
10. ¿Cuáles son las "palabras mágicas" del PM y cómo se relacionan con el Círculo Dorado?
11. ¿En qué se diferencia la trazabilidad del User Journey?
12. ¿Qué es el HDD y cuándo funciona mejor? Escribí una hipótesis con el formato CREEMOS QUE…
13. Contá el caso del stock en tiempo real. ¿Por qué se implementó aunque no llegó al 5%?
14. Nombrá los 4 grupos de principios de diseño de interfaces y un principio de cada uno.
15. ¿Qué es un "Frankie" y qué tiene que ver la cadena de eslabones?
16. ¿Qué es la accesibilidad y por qué conviene pensarla de antemano?
17. ¿Qué problemas puede traer el idioma de un producto?

Respuestas en las [fichas de repaso](/modulo-2/unidad-1/fichas.md).
