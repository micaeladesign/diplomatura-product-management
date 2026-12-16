# M2 · U2 — User Research y MVPs

> **Módulo 2:** User Experience y Tecnologías en la era del Software
> Marcos de trabajo basados en datos de usuario para generar una primera versión del producto: necesidades vs requerimientos, priorización (Kano, MoSCoW, valor vs complejidad, Pareto), investigación, funnel de ventas, MVP, Lean Startup, Lean UX y técnicas para experimentar y desplegar (A/B, Blue-Green, Canary, Concierge, Mystery Shopper, Feature Stub).
> 👉 [Fichas de repaso](/modulo-2/unidad-2/fichas.md) · [Apuntes de clase 16/12](/modulo-2/unidad-2/clase-16-12.md)

## Objetivos de la unidad

- Saber cómo diseñar y lanzar un producto en base a datos del usuario.
- Cómo priorizar lo más importante para el usuario.
- Entender cómo hacer un lanzamiento de producto.

## Mapa conceptual

```mermaid
mindmap
  root((User Research y MVPs))
    Necesidades vs Requerimientos
      PM Mozo
      Insatisfechas y no detectadas
      Alineación al negocio vs valor al cliente
    Priorizar
      Kano
      MoSCoW
      Valor vs Complejidad
      Pareto 80/20
    Investigar
      Cualitativo y cuantitativo
      Revisión de expertos
      Prueba a distancia
      Crowdsourcing
    Funnel de Ventas
      Conciencia, Interés, Consideración, Conversión
    MVP y MVF
      Validar, no crecer
    Lean Startup
      Crear, Medir, Aprender
      Pivotes
    Lean UX
      Design Thinking, Agile, Lean Startup
    Experimentar y desplegar
      A/B y Blue-Green
      Canary y Rolling
      Concierge
      Mystery Shopper
      Feature Stub
```

> **Idea fuerza de la unidad:** no construir lo que alguien **pide**, sino lo que el usuario **necesita**, priorizando y **validando con experimentos baratos** antes de invertir. Ninguna técnica sirve si no está claro **para qué** se usa.

---

## 1. Necesidades vs Requerimientos

Solemos **confundir los problemas de los usuarios con los requisitos internos**. Son temas igual de importantes, pero **muy diferentes**.

### El Anti-Product Manager o "Mozo"

```mermaid
flowchart LR
  N["🏢 Negocio<br/>lista larga, sin priorizar<br/>o todo con la misma prioridad"] --> PM["🍽️ PM 'Mozo'<br/>toma el pedido<br/>y lo lleva a cocina"] --> E["👩‍💻 Equipo<br/>construye lo que<br/>la empresa cree"]
  U["👤 Usuarios<br/>(se les pregunta qué<br/>construir: no son<br/>diseñadores)"] -.-> N
```

Su trabajo es **"recopilar requisitos"**: preguntarle al negocio qué construir. Consecuencias:

- Se construye lo que **la empresa piensa** que hace falta, no las necesidades reales.
- Diseños con datos **no representativos** (amigos, familiares o compañeros).
- La lista **cambia durante la construcción** por prioridades internas o caprichos: desarrollos frenados, más tiempo, menos calidad, más errores y **mal clima** por falta de previsibilidad.

Es el escenario "pre apocalíptico" de casi todas las empresas antes de abrazar **Agilidad, Design Thinking o Lean Startup**.

### Cómo llegan los requerimientos (mal)

| Forma | Problema |
|---|---|
| Lo que un sector necesita para funcionar | Interno, no siempre de valor para el usuario o el negocio. |
| "El usuario nos pide…" | No se sabe a qué necesidad responde ni con qué datos se decidió. A veces trae una ganancia estimada que nadie controla. |
| Con **fecha fin o esfuerzo fijado** | Por gente que nunca desarrolló. |
| Descripto en **5 palabras** | Nadie lo entiende, ni quien lo escribió. |
| **Soluciones vestidas de problemas** | "El cliente necesita una billetera virtual". La pregunta es **¿para qué?** → "para enviar plata a amigos cuando comparten gastos", que abre muchas soluciones. A veces solo se copió a la competencia. |
| En **lenguaje técnico** | Piezas de rompecabezas que no se sabe qué forman. |

### Lo que sí hay que buscar

| Tipo | Qué es |
|---|---|
| **Necesidades insatisfechas** | Problemas que el cliente **conoce y puede definir**. |
| **Necesidades no detectadas** | Frustraciones que los clientes **no saben que tienen**. |

**Ejemplo de necesidad no detectada:** la rueda es de la edad de piedra y la valija de **1880**, pero la **valija con ruedas** recién apareció en **1987**. Otras vivencias que esconden problemas: *"tengo que llevar la valija 15 minutos de punta a punta del aeropuerto"*, adelantar un tema en la casetera con FF, rehacer la hoja entera en la máquina de escribir por un error.

> Las **entrevistas** permiten detectar problemas que el usuario no sabía que tenía, o a los que estaba tan resignado que los olvidó. Entender su contexto, por qué hace lo que hace, qué valor tiene y **cuánto pagaría** es la clave. Si te llega un requerimiento "apocalíptico", profundizá hasta la necesidad y proponé con el equipo una **hipótesis de solución**.

### Diagrama de priorización simple

```mermaid
quadrantChart
  title Requerimientos relevados
  x-axis Poco valor al cliente --> Mucho valor al cliente
  y-axis "Poca alineación al negocio" --> "Mucha alineación al negocio"
  quadrant-1 Prioridad
  quadrant-2 Alineado, poco valor
  quadrant-3 Descartar
  quadrant-4 Valioso, poco alineado
```

- **Eje Y · Alineación al negocio:** a la estrategia del trimestre o del año. Si no hay estrategia clara, usar **lo que más beneficio económico genere**.
- **Eje X · Valor al cliente:** qué valor tiene resolver esa necesidad para el usuario.

*(Los nombres de los cuadrantes son nuestros; el material solo define los dos ejes.)*

## 2. Kano Análisis

En la primera etapa el foco es **Empatizar**. El **modelo Kano** (desarrollado en los **años '80** por **Noriaki Kano**) es una de las técnicas más importantes para **priorizar características**: estudia el impacto de mejorar distintas características en la **satisfacción** del usuario. Algunas mejoras solo mantienen las expectativas básicas; otras **enamoran** con mucho menos esfuerzo.

```mermaid
xychart-beta
  title "Modelo Kano (ilustrativo)"
  x-axis "Implementación: ausente → excelente" [0, 1, 2, 3, 4, 5]
  y-axis "Satisfacción" -5 --> 5
  line [-5, -2.5, -1, -0.3, 0, 0.1]
  line [-4, -2.4, -0.8, 0.8, 2.4, 4]
  line [0, 0.2, 0.8, 1.8, 3.2, 5]
```

*(Curva de abajo que llega a 0: **Obligatorias** · recta: **Desempeño** · curva que despega: **Atractivas**.)*

| Categoría | Qué es | Ejemplo |
|---|---|---|
| **Obligatorias** | Se asumen implícitas, no se piden, pero su **ausencia** genera gran insatisfacción. Una vez cubierto el estándar, invertir más **no suma** satisfacción: moderar la inversión. | Agua caliente en un hotel, wifi en un celular, sistema de sonido en un auto. |
| **Desempeño** | Relación **lineal**: bien implementada suma, mal implementada resta. Suelen ser las que piden los usuarios; compiten directo con otros productos. Un producto solo con Obligatorias + Desempeño es **"promedio"** y reemplazable (el diferencial tendrá que estar en otro lado, por ejemplo el precio). | La fragancia de un jabón; **qué tan buena** es la cama del hotel (la cama en sí es obligatoria). |
| **Atractivas** | **No esperadas**: si están, enorme satisfacción; si no, nadie se queja. Son **diferenciadoras**: incluso sin estar refinadas impactan. **Sin Obligatorias y Desempeño no suman nada.** | Pilas con medidor de carga, lavandina anti-salpicadura, el banco que avisa vencimientos. Una TV sin control remoto no se vende por más extra-resolución que tenga. |
| **Indiferentes** | Da igual que estén o no. Se implementan sin mirar al cliente: **suprimirlas** para ahorrar. Si hay muchas, tapan lo principal y pasan a ser indeseadas. | Decoración en la parte no visible de una mesa; asientos para 450 kg vendidos a personas de menos de 150 kg. |
| **Indeseadas** | El cliente **activamente no las quiere**: cuantas más, más insatisfacción. | Una picada de queso decorada con el dibujo de un ratón. |

### El impacto del tiempo

Las categorías **no son fijas**: con el tiempo bajan un escalón.

```mermaid
flowchart LR
  A["✨ Atractiva<br/>cámara en el celular<br/>(al principio)"] --> D["📈 Desempeño<br/>todos la esperan,<br/>cada vez mejor"] --> O["✅ Obligatoria<br/>hoy es mandataria"]
```

> En Silicon Valley se dice que **las ideas no valen nada: lo importante es la ejecución**.

### Priorización por MoSCoW

| Letra | Significado | Qué es |
|---|---|---|
| **M** | **Must have** (mandatoria) | Lo que **debe** estar para salir a producción. Clave para definir el **MVP**. |
| **S** | **Should have** (esperada) | Excede el MVP, no es crítica, pero da gran valor: **lo antes posible**. |
| **C** | **Could have** (deseable) | Aporta algo de valor y quizás es barata, pero **es lo primero que se saca** si falta tiempo o recursos. |
| **W** | **Won't have** (por ahora no) | Pedido pero excluido por el momento; se analiza a futuro. |

- Mantener un **balance**: si todo es Must, no se puede recortar alcance para llegar a la fecha.
- Reparto típico: **máximo 60% Must** y **20%** para cada uno de los otros.
- Ser **transparente** con los interesados: solo el **Must** es lo que el equipo asegura en el período.

### Equivalencia Kano ↔ MoSCoW

| MoSCoW | Kano |
|---|---|
| **Must** (debe) | Obligatorias |
| **Should** (debería) | Desempeño |
| **Could** (podría) | Atractivas |
| **Won't** (no tendrá) | Indeseadas, Indiferentes |

### Valor vs Complejidad de desarrollo

También llamado **impacto / dificultad**. Gráfico de dos ejes: el **valor** lo define el negocio; la **complejidad** la indica el equipo técnico y es **esfuerzo + incertidumbre**. Conviene usar valores **relativos**.

```mermaid
quadrantChart
  title Valor vs Complejidad
  x-axis Baja complejidad --> Alta complejidad
  y-axis Bajo valor --> Alto valor
  quadrant-1 "Priorizar entre sí"
  quadrant-2 Primera prioridad
  quadrant-3 "Priorizar entre sí"
  quadrant-4 Descartar
```

- **Alto valor · baja complejidad:** primera prioridad.
- **Bajo valor · alta complejidad:** se descarta del alcance.
- Los otros dos: priorizarlos entre sí buscando **cohesión**, máximo valor y mínimo costo.

## 3. Principio de Pareto o Regla del 80/20

**Vilfredo Pareto** (economista italiano, principios del siglo XX): en muchos eventos, **~80% de los efectos se deben a ~20% de las causas**. El 20% de los clientes hace el 80% de las ventas; el 20% del tiempo produce el 80% de los resultados.

- Sirve para **crecer en productividad sin aumentar mucho los recursos**.
- Según **Perry Marshall** (*80/20 Sales & Marketing*) es **exponencial**: el 20% del 20% (**4%** del total) da el 80% del 80% (**64%** del resultado), y así.
- Ese 20% se descubre **con el equipo**, sobre todo con quienes conocen el negocio y el contexto.
- En producto: tener información del grupo que representa el **80% de los consumidores**, para saber qué priorizar y qué hipótesis validar primero.

## 4. Observación Directa e Indirecta

**Research** es obtener información para decidir. En UX es crítico para entender contexto, usuarios y problema. El **tiempo** es clave: es dinero invertido y **costo de oportunidad** (descubrir tarde puede hacer perder la chance de ser el primero).

**Qué incluye una investigación:** reunirse con usuarios y potenciales usuarios target, reclutar, organizar (agendas, viajes, salas), tiempos muertos entre sesiones (**a veces la mitad del tiempo**), registrar, resumir y analizar datos, e informar a los interesados.

| | Cualitativo | Cuantitativo |
|---|---|---|
| **Cómo** | **Observación directa** | Información **indirecta**: encuestas, análisis, registros de datos |
| **Responde** | **¿Por qué?** ¿Cómo sucede? Detecta incoherencias entre **lo que se dice y lo que se hace** | **¿Qué?** y **¿Cuántos?** Útil para **priorizar** un tema |
| **Orden** | **Primero** | **Después** (con ida y vuelta si aparece algo inesperado) |

### Técnicas de bajo costo

| Técnica | Qué es | Ojo |
|---|---|---|
| **Revisión de expertos** | Un experto en UX (contratado si no hay) analiza la interfaz y la experiencia según los objetivos. | Mucho valor, **bajo costo y poco tiempo**. |
| **Prueba de usuarios a distancia** | Un grupo prueba el producto (digital o enviado por correo). Hay apps (por ejemplo **InVision**) que graban la sesión, la cara y la voz del usuario. | Baja costos. |
| **Crowdsourcing** | Usar redes sociales para que muchas personas prueben el producto o prototipo y opinen. | Los participantes **no son seleccionados**. Pensado para productos digitales. |

## 5. Funnel de Ventas

El **funnel de ventas** (embudo de ventas o de conversión) atrae potenciales clientes (**leads**) y los convierte en clientes. Es una herramienta de marketing, pero todo PM tiene que entenderla: da mucho **feedback sobre cómo ven el producto**. En algunos roles el PM es responsable también del funnel (Toyota diseña el auto y además vende y permite reservarlo desde su web; otros, como algunos teatros, lo tercerizan).

> No importa lo excelente que sea el marketing **si el producto no es adecuado para nadie: no se va a vender.**

La mayoría de los compradores empieza investigando en un **buscador (Google)** y se informa antes de comprar. Los embudos aprovechan ese comportamiento.

```mermaid
flowchart TB
  A["1 · Conciencia<br/>se da cuenta de que<br/>tiene un problema"] --> B["2 · Interés<br/>quiere entender el problema,<br/>busca soluciones"] --> C["3 · Consideración<br/>compara soluciones<br/>del mercado"] --> D["4 · Conversión<br/>compra"]
```

**Ejemplo: Toyota Corolla y Pedro**

| Etapa | Pedro | Ejemplo de métrica | Pregunta |
|---|---|---|---|
| Conciencia | No quiere viajar más en transporte público para no contagiarse. | 1.000 personas por día llegan a la web | ¿Es poco? ¿Por qué lo eligieron? |
| Interés | Investiga autos y su seguridad en autopista (YouTube, sitios especializados). | 600 hacen clic en detalles del Corolla | ¿Cuál es la expectativa? |
| Consideración | Ve que uno de los más seguros en su presupuesto es el Corolla. | 100 hacen clic en comprar · 20 empiezan a completar datos | ¿Qué los tentó? ¿Qué pasó con los que no completaron? |
| Conversión | Aprovecha el plan en cuotas. | **10** concretan | ¿Qué frenó a los demás? |

Pedro es un cliente "feliz": completó el embudo. **No todos lo hacen**, y cada etapa tiene sus indicadores para entender dónde se pierden.

## 6. MVP y MVF

**MVP (Minimum Viable Product):** la versión de un producto nuevo que permite **la máxima cantidad de aprendizaje validado con el menor esfuerzo**. Es de los términos más conocidos y **peor usados**.

> "Si no estás avergonzado por la primera versión de tu producto, lo lanzaste demasiado tarde." (**Reid Hoffman**, fundador de LinkedIn)

- Es una **herramienta de aprendizaje** sobre necesidades y comportamiento antes de invertir demasiado. Ningún análisis de mercado es 100% preciso.
- El foco es **validar, no crecer** (anti intuitivo: no es necesariamente el mismo producto que después escala). Por eso se propone el término **MVE (Minimum Viable Experiment)**: un experimento para aprender más que un producto para vender. *(El material se lo atribuye a "Steve Cohn".)*

**El foco del MVP es validar la hipótesis de valor, no meter la mayor cantidad de funcionalidades:**

| Terrible | Malo | Bien | Un MVP real |
|---|---|---|---|
| "¿Qué funcionalidades podemos construir?" | "¿Cuáles son las mínimas funcionalidades para brindar algo de valor?" | "¿Qué versión puedo construir que capture la mayor parte del valor?" | "**¿Cómo puedo validar mi proposición de valor?**" |

**Reglas de un MVP:**

1. Sirve para **validar o no una hipótesis** sobre el producto.
2. Sirve **al menos a una audiencia**.
3. Hace foco **al menos en un problema** de esa audiencia.
4. Brinda una **experiencia de usuario distinta**.
5. Se construye y sale al mercado **en un plazo corto**.

**MVF (Minimum Viable Feature):** igual que un MVP, pero **el producto ya existe** y lo nuevo es una característica.

Conexión: en [M1 · U4](/modulo-1/unidad-4/README.md) vimos cómo el MVP aparece en el Story Mapping, después del Walking Skeleton.

## 7. Lean Startup

Una **startup** es una organización nueva que busca innovar, con **altísimo riesgo** e incertidumbre. La mayoría fracasa por no encontrar el camino rápido; otras, más tarde, por no tener **"brújula organizacional"**.

- **Qué es:** un marco para crear startups o áreas que empiezan de cero, con el menor riesgo, dando valor al cliente y ganancia de forma efectiva y eficiente. Después se usó para productos innovadores **dentro de organizaciones establecidas**.
- **Base:** Lean, nacido en Japón (Toyota).
- **Objetivo:** con **mínima inversión y mínimo tiempo**, generar una startup sostenible, enfocada en **aprender del mercado**.
- **Por qué está en el temario:** no para crear startups, sino para adoptar su **adaptabilidad** en cualquier organización.

> "Debido al nivel de incertidumbre ocasionado por la era digital, hoy toda organización debe ser tratada como un Startup y cada empleado debe comportarse como un emprendedor."

```mermaid
flowchart LR
  C["🔨 CREAR<br/>MVP que valide<br/>2 hipótesis"] --> M["📏 MEDIR<br/>indicadores<br/>accionables"] --> A["🧠 APRENDER<br/>¿progresamos<br/>o pivotamos?"]
  A --> C
```

### Paso 1 · Crear

Un **MVP** que responda dos hipótesis. **Cualquier otro fin es desperdicio de tiempo y dinero. La calidad no es el foco.**

| Hipótesis | Pregunta |
|---|---|
| **De valor** | ¿Aporta valor? ¿Lo usarían? ¿Lo comprarían? |
| **De crecimiento** | ¿Se puede escalar en nuestro segmento? ¿Hay suficientes clientes? |

**Técnicas de MVP:**

- **Prueba de humo:** vender el producto sin haberlo fabricado, solo con marketing.
- **MVP en video:** explicar el producto en un video y recoger opiniones sin construir nada (lo usa **Samsung** con sus celulares).
- **Mago de Oz:** parece el producto real, pero **detrás hay una persona** haciendo el trabajo. Ejemplo: buscar a mano los clientes que compraban todos los meses y no compraron este mes, mandarles ofertas por mail y ver si compran en 10 días; a futuro, se automatiza.

### Paso 2 · Medir

- **Punto de partida:** para crecimiento, tasas de conversión, suscripción y prueba. Para valor, reacciones, **precio que pagarían** y satisfacción.
- Las preguntas tienen que ser **medibles**: son la **brújula** de la startup. Indicadores **claros, limitados y mejorados**.

| Indicadores vanidosos | Indicadores accionables |
|---|---|
| Parece que mejora, pero no. Ejemplo: entran más clientes a la tienda, pero **no se vende más**. | **Impactan en crecimiento o valor.** |

### Paso 3 · Aprender: ¿perseverar o pivotar?

**Pivotar** es un cambio en la hipótesis del producto. **Catálogo de pivotes:**

| Pivote | Qué cambia |
|---|---|
| **Segmento de consumidores** | El target: de B2B a B2C o al revés. |
| **Necesidad del consumidor** | La necesidad resuelta no es lo bastante importante: buscar otra. |
| **Acercamiento (Zoom In)** | **Una funcionalidad se convierte en el producto.** |
| **Alejamiento (Zoom Out)** | Lo contrario: hay que ampliar las funcionalidades. |
| **Arquitectura de negocio** | De alto margen y bajo volumen a bajo margen y alto volumen, o al revés. |
| **Captura de valor** | El modelo de negocio. |
| **Motor de crecimiento** | Cómo se adquieren usuarios: **viral** (por los propios usuarios), **pegajoso** (reteniendo), **remunerado** (pagando). |
| **Canal** | El canal de distribución. |
| **Tecnología** | La infraestructura tecnológica (solo recomendable en organizaciones consolidadas). |

> **Sin una hipótesis clara no se puede percibir el fracaso.** Y hay que percibirlo para cambiar de dirección en vez de seguir una ruta muerta sin saberlo.

## 8. Lean UX

El desafío es **no separar** la investigación y el diseño de UX de la construcción. Para eso está **Lean UX** (**Jeff Gothelf y Josh Seiden**).

```mermaid
flowchart TB
  L((Lean UX))
  DT["🎨 Design Thinking<br/>centrado en necesidades,<br/>iterar, colaborar,<br/>visión holística"] --> L
  AG["🔁 Marcos ágiles<br/>entregar valor rápido<br/>y regular, aprender<br/>de cada entrega"] --> L
  LS["🚀 Lean Startup<br/>crear, medir,<br/>aprender"] --> L
```

**Principios:**

- **Equipos multifuncionales** (para evitar la cascada o "big bang": diseñar todo, desarrollar todo, testear todo).
- **Equipos pequeños, dedicados y co-ubicados** (o virtuales si no se puede).
- **Progreso = resultados**, no documentación entregada.
- Equipos **centrados en problemas**.
- **Eliminar el desperdicio**.
- **Lotes pequeños**: no acumular ideas de diseño sin probar.
- **Descubrimiento continuo** de qué hacen los usuarios y por qué.
- **GOOB** (*Getting Out Of the Building*): el éxito depende de los usuarios, no del equipo.
- **Entendimiento común** del producto y los usuarios.
- **Evitar estrellas, gurús y ninjas** que rompen la cohesión.
- **Exteriorizar el trabajo**: mostrarlo a compañeros, colegas y clientes.
- **Hacer en lugar de analizar.**
- **Aprendizaje en lugar de crecimiento**: que funcione antes de escalarlo.
- **Permiso para equivocarse.**
- **Escapar de los negocios basados en entregables.**

### Proceso

- **Visión, marco y resultados:** el equipo se centra en **resultados (outcomes), no en funciones**.
- **Se reemplazan los requerimientos por suposiciones**, que se convierten en **hipótesis** para probar. La herramienta básica es la **declaración de hipótesis**: suposiciones, resultados, personajes y funciones.
- Se empieza por la **declaración del problema**, se examinan sus suposiciones implícitas y se transforman en hipótesis lo bastante específicas para probarlas.
- Las **personas** se crean en **pocas horas**, en un brainstorming con todo el equipo, y se ajustan a medida que se aprende.

Conexión: el **Lean UX Canvas** (de Gothelf) se vio en [M1 · U2](/modulo-1/unidad-2/README.md) y en la [clase del 9/12](/modulo-2/unidad-1/clase-09-12.md).

## 9. Testing A/B

También llamado **split testing** o **bucket testing**: comparar **dos (o más) versiones** de un producto, asignadas **al azar**, para ver cuál funciona mejor según una métrica. Uso clásico: **e-commerce** para subir la conversión, medido con herramientas como **Google Analytics** durante horas o días.

```mermaid
flowchart LR
  U["👥 Usuarios"] --> R{"Azar"}
  R -- "50%" --> A["A · Control<br/>botón en posición 1"]
  R -- "50%" --> B["B · Variación<br/>botón en posición 2"]
  A --> M["📊 ¿Cuál tuvo<br/>más clics?"]
  B --> M
```

- Elimina supuestos: decisiones **data-driven** y cambios con impacto positivo antes de expandirlos a todos.
- Algunos recomiendan no hacer **varios A/B sobre las mismas operaciones**; en la práctica se puede, **si se identifica bien cada resultado**.

### Implementación Azul-Verde (Blue-Green deployment)

Problema: pasar a producción minimizando el tiempo sin servicio (muchas apps tienen que andar **24x7**).

```mermaid
flowchart LR
  R["🌐 Router / DNS"] -- "tráfico actual" --> AZ["🔵 Azul<br/>producción"]
  R -. "al liberar,<br/>se redirige" .-> VE["🟢 Verde<br/>nueva versión"]
```

- **Dos ambientes iguales** que **se intercambian** el rol productivo. Al liberar, las solicitudes nuevas van al Verde y el Azul queda ocioso.
- La indisponibilidad no es cero (lo que tarda el redireccionamiento), pero es **mínima**.
- **Rollback muy simple**: volver al otro ambiente. A veces se dejan espejados un tiempo.
- En el próximo release se hace el cambio inverso: mantiene **aceitado** el proceso de recuperación.
- Variantes: ambientes totalmente independientes redirigidos por **DNS**, o intermedias (misma base de datos, redirección desde el webserver…). Muy usado en **entrega continua**, y más fácil con la nube. *(Fuente de la imagen: Martin Fowler.)*

## 10. Canary Release & Rolling Deployment

### Canary Release

Reduce el riesgo liberando la nueva versión a un **grupo chico de usuarios**, y después a **segmentos cada vez más grandes** hasta llegar a todos.

```mermaid
flowchart LR
  A["🐤 Grupo chico<br/>(internos, al azar,<br/>región, demografía)"] --> B["Segmento<br/>más grande"] --> C["100% de<br/>los usuarios"]
  A -. "si falla:<br/>rollback fácil" .-> X["Versión<br/>anterior"]
```

- Los primeros usuarios pueden ser **internos** (empleados y conocidos que reportan en detalle), **al azar** o por segmento.
- Valida el comportamiento **en producción, con datos reales**, con rollback fácil. Ejemplo: **Facebook**, que muestra los cambios a usuarios internos con todas las mediciones activas.
- A diferencia del **Azul-Verde**, **no requiere dos ambientes espejados**: usa la misma infraestructura (menos costo).

| | A/B Testing | Canary Release |
|---|---|---|
| **Para qué** | **Validar hipótesis** para decidir un cambio. | El cambio **ya está hecho**: probar su **estabilidad** en producción y poder deshacerlo. |

### Implementación progresiva (Rolling deployment)

El ambiente productivo está formado por **nodos** que se reparten la carga (con un **balanceador**). La nueva versión se instala **de a un servidor por vez**, evaluando el comportamiento.

- **Rollback simple:** dejar de usar los nodos nuevos y reinstalar la versión anterior.
- **Contra:** los cambios en la **base de datos** no son fáciles de revertir: evitarlos.

### Comparación rápida

| Técnica | ¿Dos ambientes? | ¿A quién le llega primero? | Fuerte en |
|---|---|---|---|
| **Blue-Green** | Sí, espejados | A todos de una vez (cambio de ambiente) | Mínima indisponibilidad, rollback inmediato |
| **Canary** | No | A un grupo chico, después a más | Validar en producción con pocos usuarios |
| **Rolling** | No (nodos) | Servidor por servidor | Ir incorporando de a poco sin duplicar infraestructura |

## 11. Concierge

**Conserje:** validar una hipótesis sobre una solución **todavía no desarrollada** creando una **experiencia temporal y manual**, con **personas como "motor"** en vez de tecnología.

| ✅ | ❌ |
|---|---|
| Muy popular por su **bajo costo** | **No sirve para analizar el impacto de escalar** a muchos más usuarios |
| Puesta en marcha **baja o media**, ejecución corta | |
| Evidencia **muy certera** | |
| Ideal para entender el **valor** de un producto o característica nueva | |

**Pasos:**

```mermaid
flowchart LR
  P["📝 Planificar<br/>período, cómo resolver<br/>a mano, qué datos, a<br/>cuántos usuarios, cambio<br/>temporal y cómo revertirlo"] --> E["▶️ Ejecutar<br/>corridas manuales,<br/>tomar datos, revisar<br/>si hay que ajustar<br/>o suspender"] --> T["🔎 Testear<br/>entrevistas, analizar,<br/>¿válida o inválida?,<br/>retrospectiva"]
```

**Caso real: bloqueo temporal de tarjeta de crédito**

- **Problema:** muchos perdían la tarjeta, la daban de baja por las dudas y después la encontraban. Para la empresa: costo de reimprimir y enviar. Para el usuario: quedarse sin tarjeta.
- **Solución definitiva (cara):** bloquear y desbloquear la tarjeta desde la app del banco.
- **Concierge:** a un grupo limitado se le permitió **bloquearla por teléfono** y volver a llamar para desbloquearla. No era un bloqueo real: se marcaba la tarjeta para **chequeo de datos** en cada compra. A las **72 h**, si no aparecía, se daba de baja.
- **Resultado:** el **35%** encontraba la tarjeta en **menos de 48 h**. Con la hipótesis validada, se justificó el desarrollo.

## 12. Mystery Shopper

**Cliente misterioso:** entender la **experiencia actual** de forma cualitativa, viviendo el proceso **de punta a punta**. **Objetivo:** detectar puntos fuertes y débiles de un servicio, producto u organización desde el punto de vista del usuario.

**Cómo funciona:** una persona o grupo llega como **un cliente más** y evalúa la calidad **sin decir que investiga**. Si lo descubren, se alteran las mediciones.

| Beneficios | Cuándo usarlo | Cuándo NO usarlo |
|---|---|---|
| Evaluar la calidad de un servicio, producto o empresa | Para comprender el contexto | **Cuando no tengo idea del problema:** el investigador quizás no es el usuario target y no ve lo mismo. Mejor **después de entrevistas**. |
| Evaluar a la competencia y hacer **benchmarking** | Para comparar con la competencia | **Para copiar ideas de la competencia** sin entender el problema: gran desperdicio. |
| Detectar oportunidades de mejora | Después de implementar un servicio | |
| Verificar el cumplimiento de procesos y pautas de atención | Para conocer a los usuarios target en su medio y el problema de cerca | |
| | Para ver lo que los usuarios **no reclaman** pero se puede mejorar | |

- Poco esfuerzo, rápido y muy efectivo para conocer un servicio.
- Casos: locales con sucursales (**Carrefour, McDonald's**, bancos, fintechs). Al empezar como PM: recorrer la **competencia** para conocer el mercado (y, obvio, el propio producto).
- Los **canales de distribución** también son parte de la experiencia: **un excelente producto puede fracasar solo por sus canales**. En digital: probar "hacer un reclamo" y medir tiempos y respuestas.

## 13. Feature Stub

Averiguar **rápido y barato** si hay interés en una funcionalidad nueva. Hacerlo "a la tradicional" (desarrollar todo y después medir) muchas veces termina en que **nadie hace clic**: miles o millones tirados.

**Cómo:** agregar un **botón o link** a la funcionalidad **antes de desarrollarla**. Después del clic se puede:

- Avisar que **no está disponible** por el momento.
- Dar un mensaje de **error** (el material no lo recomienda, pero se usa).
- Avisar que participó de un **censo de interés** y que le van a avisar si se desarrolla.
- Otras variantes.

| Cualidades | A tener en cuenta | Riesgos |
|---|---|---|
| Mínimo esfuerzo | **Medir** cuántos hacen clic | No usarlo sobre una funcionalidad **existente** |
| Muy económico | Entender **qué tipo de usuarios** hicieron clic (¿son los target?) | Medir el impacto del mensaje post clic para no dar una **mala experiencia** |
| **Fuerte evidencia de interés** | Definir un **grupo** y un **tiempo** para el experimento | **Deseable no es lo mismo que exitoso**: si la ejecución o la calidad fallan, se deja de usar |
| Poco tiempo de preparación y ejecución | **Avisar a soporte** por si hay reclamos | Si esa zona del producto **no tiene usuarios activos**, la feature nueva tampoco los tendrá |
| | Medir la **satisfacción** de los participantes | **Abusar**: una app llena de botones sin nada detrás daña todo el producto y la marca |
| | Opcional: contenido útil para resolver hoy la necesidad, una gratificación, invitar al piloto | |

**Casos:** empresas que lo usan antes de desarrollar o comercializar productos nuevos; y uso **interno** para priorizar qué funcionalidades construir según cuántos hacen clic.

> **Puente con la clase:** el Feature Stub es pariente del **Fake Door Test** del *pretotyping* de Alberto Savoia, que vimos en la [clase del 18/11](/modulo-1/unidad-2/clase-18-11.md).

## 14. Conclusiones

> Hay muchas herramientas, marcos y técnicas. **Ninguna tiene valor sin claridad sobre qué es lo importante** en el momento del producto en que estás. Antes de usar una, preguntate **para qué**: si te enseña algo que no sabés, o si solo suma **burocracia**.

### Mapa de técnicas: ¿qué quiero saber?

| Quiero… | Técnica |
|---|---|
| Entender la experiencia actual de punta a punta | **Mystery Shopper**, observación directa |
| Saber si hay interés en una funcionalidad | **Feature Stub**, prueba de humo, MVP en video |
| Validar el valor sin construir la tecnología | **Concierge**, Mago de Oz |
| Elegir entre dos versiones | **A/B Testing** |
| Liberar sin riesgo una versión ya decidida | **Canary**, **Rolling**, **Blue-Green** |
| Priorizar características | **Kano**, **MoSCoW**, **Valor vs Complejidad**, **Pareto** |

## Autores y referentes citados

| Persona o fuente | Por qué aparece |
|---|---|
| Noriaki Kano | Modelo Kano (años '80) |
| Vilfredo Pareto | Regla del 80/20 |
| Perry Marshall | *80/20 Sales & Marketing*: el 80/20 es exponencial (4% → 64%) |
| Reid Hoffman | "Si no estás avergonzado por la primera versión de tu producto, lo lanzaste demasiado tarde" |
| Eric Ries | Lean Startup: Crear, Medir, Aprender y catálogo de pivotes |
| Jeff Gothelf y Josh Seiden | *Lean UX: Applying Lean Principles to Improve User Experience* |
| Martin Fowler | Fuente de la imagen de Blue-Green deployment |
| Optimizely | Fuente de la imagen de A/B testing |
| Toyota | Ejemplo de funnel de ventas propio (Corolla) y origen de Lean |
| Samsung | Ejemplo de MVP en video |
| Facebook | Ejemplo de Canary Release con usuarios internos |
| Carrefour, McDonald's, bancos, fintechs | Usuarios de Mystery Shopper |
| InVision | App para pruebas de usuario a distancia |

## Preguntas de repaso

1. ¿Qué es el PM "Mozo" y qué problemas genera?
2. Nombrá formas "malas" en que llegan los requerimientos. ¿Qué es una solución vestida de problema?
3. ¿Qué diferencia hay entre una necesidad insatisfecha y una no detectada? Dá un ejemplo.
4. ¿Qué ejes tiene el diagrama simple de priorización de requerimientos?
5. Explicá las 5 categorías del modelo Kano con un ejemplo de cada una. ¿Cómo cambian con el tiempo?
6. ¿Qué significa cada letra de MoSCoW y cuál es el reparto típico? ¿Cómo se relaciona con Kano?
7. ¿Qué es la complejidad en la matriz Valor vs Complejidad? ¿Qué se hace con cada cuadrante?
8. ¿Qué dice el principio de Pareto y qué agrega Perry Marshall?
9. Compará investigación cualitativa y cuantitativa. ¿Cuál va primero?
10. ¿Cuáles son las etapas del funnel de ventas? ¿Por qué le importa al PM?
11. ¿Qué es un MVP? ¿Qué pregunta se hace un "MVP real"? ¿Qué es un MVF?
12. ¿Cuáles son los 3 pasos de Lean Startup y las 2 hipótesis que valida el MVP?
13. Nombrá 3 técnicas de MVP. ¿Qué es el Mago de Oz?
14. ¿Qué diferencia hay entre un indicador vanidoso y uno accionable?
15. ¿Qué es pivotar? Nombrá 4 tipos de pivote.
16. ¿En qué 3 pilares se basa Lean UX? Nombrá 5 de sus principios.
17. ¿Qué es un A/B test? ¿En qué se diferencia de un Canary Release?
18. Compará Blue-Green, Canary y Rolling deployment.
19. ¿Qué es Concierge y para qué no sirve? Contá el caso de la tarjeta.
20. ¿Qué es Mystery Shopper y cuándo NO conviene usarlo?
21. ¿Qué es un Feature Stub y cuáles son sus riesgos?

Respuestas en las [fichas de repaso](/modulo-2/unidad-2/fichas.md).
