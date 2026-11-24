# Clase 4 — Forestal

- **Docente:** Santiago Ferrando, de Uruguay. Ingeniero agrónomo; después sumó gestión de calidad y, lo último, una **maestría en ciencia de datos**. Trabajó en empresas forestales y desde **2019** es emprendedor, con una empresa que aplica estas tecnologías al sector. Vive en **Tacuarembó**, en el centro de Uruguay, y da dos materias en la universidad de ahí. Ya había dado esta clase otras veces: la primera, hace unos 3 años.
- **Fecha:** martes 10/11/2026. Primera clase de los **sistemas extensivos**.
- **Duración:** 01:16:45 h, sin recreo. Santiago expuso de 00:11:48 a 01:02:24; después hubo intercambio y preguntas, y terminó temprano.
- **Grabación:** *(falta el link)*
- **Material:** [slides](material/slides-forestal.pdf) · [notas Gemini](material/notas-gemini.txt) · [transcripción](material/transcripcion.txt)

> **Fuentes:** la transcripción completa y las 63 slides. Los tiempos `(hh:mm:ss)` indican dónde arranca cada tema en la grabación. Las secciones marcadas con ✎ son elaboración propia y no se dijeron en clase.
>
> **Sobre el PDF.** Es la "presentación nueva" que Lola le pidió a Santiago al final de la clase (archivo `Santiago_Ferrando_UBA_Nov_2026_v3`). Sigue el orden de lo que se mostró, pero:
> - Las slides de **casos** (problema, solución y tres cifras) traen números que no se dijeron, como el ahorro de CompassForest. Van en el texto como datos de la slide.
> - En **PlanifiKER.IA** la slide dice "MVP funcional, en validación con usuarios", y en clase Santiago dijo que "está en uso".
> - Las slides 52 y 53 (trampas inteligentes con INIA Tacuarembó) no se comentaron: están en el [anexo](#anexo-slides-del-pdf-que-no-se-comentaron).
> - Al principio Santiago compartía la ventana y no se veían las slides: forestación 4.0 se explicó casi sin verla (00:19:58 a 00:23:41). Hubo cortes de audio, y apagó la cámara para mejorar la conexión (00:36:55).

---

## Repaso rápido para el examen

**El sector**
- **Forestal abre los sistemas extensivos.** En Uruguay hay mucha más forestación que en Argentina (Lola).
- **Argentina** tiene forestación en todo el territorio y muy diversa: más selvática en **Misiones**, más seca en otras zonas del norte, y la **Patagonia**. **Entre Ríos y Corrientes** son dos polos importantes: producción para **biomasa** y **madera aserrada** (las tablas para construir en Buenos Aires salen de ahí).
- **Uruguay** es chico, pero relevante: la **inversión extranjera** lo tecnificó y es **referente en implementación de tecnologías**. Está muy vinculado con **Brasil, líder mundial en celulosa**.
- **Celulosa:** fibra que se saca de la madera. Se usa para **papel, ropa y pañales** (es lo que absorbe). Cada vez hay más fábricas.
- **La forestación no innova primero:** toma tecnología de sectores que invierten más por metro cuadrado (**agricultura, cannabis**) y la adapta. "Lo que ellos están haciendo, yo en 3 años lo voy a tener que hacer en forestal."

**Del sensor a la decisión**
- **MIT NANDA (2025): el 95 % de las organizaciones no obtiene retorno medible** de su inversión en IA generativa (USD 30.000–40.000 millones). La diferencia está en **llevar la IA a la operación y a la decisión**. El sector forestal genera muchos datos, pero hay una brecha entre las herramientas, los datos y la operación.
- **Qué cambió** desde las primeras ediciones de la clase: la **IA generativa** en los procesos y los **chips** (Nvidia), que hacen útiles sensores antes limitados. Las tecnologías no son nuevas (estaciones meteorológicas y deep learning tienen décadas): lo nuevo es que **se pueden integrar en el campo**.

| | Forestación 4.0 | Forestación 5.0 |
|---|---|---|
| Foco | Conectar máquinas | Conectar decisiones |
| Rol de la IA | Analiza datos | Propone, interpreta y colabora |
| Personas | Operan los sistemas | Deciden con la IA como asistente |
| Objetivo | Eficiencia y productividad | Productividad + ambiente + resiliencia |
| Organización | Digitalizada | Aprende de sus propios datos |

- **4.0** (lleva ~una década): digitalización de operaciones, automatización, datos en tiempo real, integración máquina-sistema, optimización con datos. **5.0:** IA como asistente, humano + tecnología, sostenibilidad, organizaciones cognitivas y **agentes**. Ninguna empresa es 100 % 5.0, pero muchas tienen varias partes.
- **Ciclo forestal:** el **planeamiento** (inventario) está por encima de **vivero** → **silvicultura** → **cosecha** → **logística**. Turno: **7–8 años** como mínimo (ciclo corto); en general, **20 a 30 años** en el Cono Sur.

**Casos por etapa**

| Etapa | Tecnología | Datos clave |
|---|---|---|
| Vivero | Celulares con **modelos embebidos**, cámaras térmicas, alertas por WhatsApp/Telegram, tableros | % de afectación por hoja y **ratio de severidad** en video. Varias redes: una separa hoja o tallo del síntoma y otras clasifican cada síntoma. **Oídio**: el problema con más imágenes (+400). Viene del **cannabis**. |
| Silvicultura | **Drones** | Carga: **10 kg (2016) → 100 kg (2026)**. Multiespectral y térmico → **ML clásico** (regresiones). **Radar** (Brasil): humedad del suelo en profundidad y **hormigueros**. |
| | **Computadoras a bordo** | El tractor sigue una **prescripción**. **Tránsito controlado** (Aapresid) contra la compactación. |
| | **Sarapicos geolocalizadores** | Precisión media **0,85 m** (submétrica), **+35 %** entre versiones, **46 días** de desvío máximo con la fecha administrativa. **PCA + K-Means** para las zonas de mortalidad. Un plantín cuesta ~**medio dólar**. |
| | **PlanifiKER.IA** (LLM) | Planificación de controles: **de horas a minutos** y proyección de las metas. |
| | QR, riego planta a planta, malezas, estación meteorológica, trampa de insectos | Plantas cada **2 m** en filas a **4 m**: se riega cada planta (**edge computing**). Internet satelital: **100 %** de Uruguay. |
| Cosecha | **SmartHarvest** (tablero HPR + agente) | De horas a minutos, alertas **por operador**, en producción. |
| | Visión por computadora | Volumen de pilas con el **celular** (deep learning + **LiDAR** del iPhone/iPad Pro), **rajaduras** del eucalipto, **corteza** en camiones y en el cabezal. |
| | **CompassForest** | Rutas de extracción hasta el **borde de camino**: 20–25 % de ahorro, ~US$1/m³ (slide). |
| Planeamiento | Inventario con fotos y drones **LiDAR** | **Diámetro + altura → volumen**. Un dron vuela **3.000–4.000 ha por día**. **SmartHarvest Geodatos:** 8 capas en una grilla de **30 × 30 m** (Sentinel-2 y Landsat). |
| Monitoreo | **Percepción remota** y **Satellites on Fire** (Argentina) | Datos **cada 10 minutos** de toda América; detecta incendios **35 minutos antes que NASA FIRMS** en promedio; también deforestación. |
| Agentes | Rodales, validación de operaciones, alertas | Un **modelo liberado por Meta** dibuja los rodales. Agente en 4 pasos: carga SGF → validación → fecha de control → alertas (WhatsApp y email). Tablero + **Telegram**: 0 instalación, US$0. |

**Síntesis y preguntas**
- "El futuro forestal no lo definirá quien tenga más datos, sino quien logre convertirlos en mejores decisiones." La **4.0 conectó las máquinas**; la **5.0 conecta datos, decisiones, personas e IA**. **El desafío ya no es digitalizar: es aprender a pensar distinto.**
- **Pensar distinto:** con IA generativa, una solución para una empresa de 5 personas se arma en **~10 horas**. Animarse a probar y prototipar lo que antes era caro.
- **Drones de 100 kg:** necesitan un operador, pero **el vuelo es autónomo** (con plan de vuelo previo); las personas los recargan. Los fabricantes **abren el SDK**.
- **¿Entrenar o consumir modelos?** **Conviven:** la **visión por computadora** se sigue entrenando con datos propios (la generativa "inventa" con imágenes); la **generativa** sirve para aplicaciones puntuales.

---

## 0. Inicio de la clase (00:00:01)

- Lola entró 7 minutos tarde: la plataforma le pidió todas las credenciales de nuevo.
- **Multiple choice de la clase 3 (fruticultura):** con siete respuestas compartió los resultados (00:02:17). "Dio súper bien": **lo hicieron perfecto**, así que no hubo nada que discutir.
- **Hoy empiezan los extensivos, con forestal.** Santiago es "un experto de Uruguay", donde hay mucho más forestal que en Argentina, y tiene una empresa del rubro. Da la clase entera: la mitad sobre qué es la forestación y la otra sobre lo que hace su empresa (en la práctica fueron juntas).
- **Encuesta de terminología (00:08:30):** azul = sí, rojo = no estoy seguro, anaranjado = no. Unas seis respuestas, "medio parejas". Por lo que dijo Santiago después, preguntaba por **celulosa** y **percepción remota**, que algunos no conocían. Ver el glosario.
- Lola propuso un recreo a la hora, pero no hizo falta: "de teoría no va a haber mucho".

## 1. El expositor (00:11:48)

- Uruguayo, **ingeniero agrónomo**, 47 años. Fue sumando **gestión de calidad** y, lo último, una **maestría en ciencia de datos**: hoy trabaja sobre todo en ciencia de datos.
- Trabajó en **empresas forestales** y desde **2019 es emprendedor y empresario** (00:14:15). Vive en **Tacuarembó**, en el centro de Uruguay, y da dos materias en la universidad, "siempre muy vinculado a la producción": su perfil es del **mundo privado**.
- Trabaja en Uruguay y en otras partes del mundo. Lo que muestra son cosas que aplican desde su emprendimiento o que fue a buscar afuera para implementarlas en el sector.

## 2. La forestación en la región y la celulosa (00:13:06)

- Hace poco estuvo en unas **jornadas forestales en Entre Ríos** (00:11:48).
- **Argentina tiene forestación en todo el territorio, muy diversa:** el norte, con diferencias internas (más selvático en **Misiones**, más seco y árido en otras zonas), y el sur, la **Patagonia**. Son muchos ecosistemas, y su forestación no está tan relacionada.
- **Entre Ríos y Corrientes** son dos polos importantes: producción para **biomasa** y **madera aserrada**. Las tablas para la construcción de "un edificio en Buenos Aires" vienen de ahí.
- **Uruguay** es chico como país, pero relevante en términos forestales gracias a una **inversión extranjera muy importante**, que le permitió tecnificarse mucho: en algunos temas es **referente, sobre todo en implementación de tecnologías** (00:15:25).
- Está muy vinculado con **Brasil, el líder mundial en producción de celulosa**.
- **Celulosa:** una **fibra que se saca de la madera** (forma parte de ella). Con ella se hace el **papel**, **ropa** y los **pañales**: lo que absorbe adentro es celulosa. Es "un componente central en la vida de los seres humanos", y cada vez hay más fábricas, no solo para papel.

## 3. "Del sensor a la decisión": ¿la IA vale la pena? (00:16:34)

- La presentación se llama **"Del sensor a la decisión"** ("IA aplicada al ciclo forestal: casos reales"). Los conceptos de base son los de la primera vez que la dio, hace unos 3 años, pero hubo **cambios importantes**:
  - la **IA generativa**, hoy muy implicada en los procesos;
  - el desarrollo de la **industria de los chips** ("Nvidia and Company"), que hace que ciertos sensores, antes muy limitados, hoy tengan mucho más uso en lo forestal y en la agricultura.
- **Estudio del MIT** del año anterior: el **95 %** de las organizaciones que invirtieron mucho dinero en **IA generativa** no obtiene **resultados medibles**. La slide 2 cita MIT NANDA, *The GenAI Divide: State of AI in Business 2025*, con una inversión empresarial estimada de **USD 30.000–40.000 millones**: "La diferencia no está en tener IA, sino en llevarla a la operación y a la decisión."
- **Por qué importa en forestal** (00:17:49): el sector **genera muchos datos**, y uno piensa que con la generativa los va a poder explotar. Pero hay un **gap entre las herramientas, los datos y la operación**: llevar eso a mejores decisiones es complejo, en todos los sectores.
- **Temario (slide 3):** forestación 4.0 vs. 5.0, el ciclo forestal, vivero, silvicultura, cosecha, planeamiento e inventario, monitoreo y protección, agentes de IA y control de procesos, y síntesis.

## 4. Forestación 4.0 y 5.0 (00:19:58)

- "Escuchamos siempre 4.0, ahora 5.0... vamos a llegar al 10.0": se aplica a la agricultura y a muchos sectores, pero las diferencias "no son menores".
- **Forestación 4.0:** tiene una década. Es una gestión basada en la **digitalización de las operaciones**: automatización, datos en tiempo real, integración de las máquinas con los sistemas. En forestación hay **maquinaria muy integrada**: un árbol lo corta una máquina, un camión transporta la madera, hay equipos que preparan la tierra. Según la slide 4:
  1. **Digitalización de operaciones:** sensores, maquinaria conectada, GPS, drones y captura masiva de datos.
  2. **Automatización y eficiencia:** reducir tiempos, errores y costos con sistemas automáticos.
  3. **Datos en tiempo real:** monitoreo continuo de cosecha, logística, viveros y silvicultura.
  4. **Integración máquina-sistema:** equipos conectados entre sí y con plataformas de gestión.
  5. **Optimización basada en datos:** analytics e IA para mejorar la productividad y la planificación.
- **Forestación 5.0** (00:23:41): no es muy distinta de la 4.0, "pero muy distinta en el fondo", porque **integra la IA**, y no solo la generativa. Entran los **agentes**, la integración de las partes del proceso y el **feedback entre áreas**.
  - **Ejemplo:** una estación meteorológica indica que falta agua en una plantación y manda una señal para **no tomar la decisión de plantar**. "No les voy a decir que hoy eso ya está, pero es lo que se está tratando de hacer."
  - En **Brasil** ya hay **máquinas operadas a distancia**, como en la minería: cortan árboles solas en el bosque mientras una persona las maneja **desde un simulador en la ciudad**.
  - Según la slide 5:
    1. **IA como asistente de decisiones:** no solo analiza; propone, interpreta y colabora con las personas.
    2. **Humano + tecnología:** amplifica capacidades humanas en lugar de solo automatizar tareas.
    3. **Sostenibilidad inteligente:** integra productividad, ambiente, biodiversidad y resiliencia.
    4. **Organizaciones cognitivas:** aprenden continuamente de sus propios datos.
    5. **Agentes y sistemas autónomos:** IA generativa y agentes que analizan, coordinan y recomiendan en tiempo real.
- **Ninguna empresa tiene todo junto**, pero muchas ya tienen varias de estas cosas (00:24:51).
- **El rol de la IA cambió:** en la 4.0 era análisis de datos (análisis exploratorios, dashboards, **Power BI con código Python** atrás). Hoy es **interpretación, propuesta y copiloto** de las personas, que trabajan con asistentes. "Parece una sutileza", pero está generando cambios importantes. La comparación completa está en la tabla del repaso (slide 6).

## 5. El ciclo forestal (00:24:51)

Ya lo había adelantado en el temario (00:17:49); acá lo explica con el diagrama.

- **Vivero** (*nursery*): el primer eslabón, donde se producen las plantas que se van a transformar en árboles. "Como la guardería o la maternidad de un hospital."
- **Silvicultura:** poner el plantín en el campo y hacer que crezca y se transforme en madera, en un bosque.
- **Cosecha** (*harvesting*): cortar los árboles para transformarlos.
- **Logística:** transportar la madera a su destino.
- **Planificación e inventario:** cuantificar cómo viene creciendo el bosque y **proyectar a largo plazo**. Hace falta porque el ciclo es largo: un árbol de **7–8 años** ya se puede cortar para algunos destinos (ciclo corto), pero en general en el Cono Sur son **20, 25 y hasta 30 años**.
- **Monitoreo y protección:** mientras crecen, los bosques reciben ataques de plagas e incendios.
- "Ese es el ciclo de una empresa forestal típica en cualquier parte del mundo."

![Ciclo forestal](img/slide-07-ciclo-forestal.jpg)
*Slide 7: el ciclo forestal: el planeamiento (planning) está por encima del vivero, la silvicultura, la cosecha y la logística.*

## 6. Vivero: diagnóstico con IA (00:26:19)

- **Antes:** se recorría el vivero y personas con muchos años de experiencia miraban y decidían: a una planta enferma se le aplica un producto; a una con poco riego, más agua. Era **muy control humano**.
- **Ahora:** **celulares con modelos embebidos** (00:27:21):
  - modelos que, con imágenes, determinan si hay una **infección**;
  - **cámaras térmicas** para ver si una planta muestra **estrés fisiológico**, en tiempo real;
  - **alertas** con modelos de lenguaje, también embebidos en el celular y conectados a **WhatsApp o Telegram**, para decidir rápido;
  - todo en un **tablero** para seguirlo en el día a día y en la semana.
- Pasa en **Uruguay, Brasil y Chile**, los países más avanzados en lo forestal.
- La slide 9 ("Estandarizar la captura de información, dándole visibilidad con fotos a lo que todos encuentran") ordena las herramientas por frecuencia:
  - **trazabilidad diaria de problemas** (salud de plantas e irrigación), en **tiempo real**;
  - **alertas personalizadas** (WhatsApp, SMS, email, Teams), **diarias o periódicas**. La de ejemplo, de "Adaviv Insights", lista problemas nuevos en un sector ("Room 2Norte"): *Paratrioza*, *Fusarium*, *Rhizoctonia* y médula negra, con cuántas plantas pasaron de verde a amarillo y el porcentaje del sector afectado (por ejemplo, 31 plantas, 2,34 %);
  - **visibilidad 360° de problemas**, **semanal**: un tablero que compara salas por polinización, densidad, pulgón (*bhang aphid*) y *Botrytis*, con tendencias. ✎ El *bhang aphid* es el pulgón del cannabis: encaja con lo que dijo Santiago de que estas herramientas vienen de ese cultivo.

![Apps de vivero](img/slide-09-apps-vivero.jpg)
*Slide 9: trazabilidad en tiempo real con el celular, alertas personalizadas y un tablero semanal.*

- **Ejemplo** (00:28:35; slide 10, "diagnósticos objetivos del problema, minimizando la dependencia al ojo experto"):
  - a la izquierda, un modelo de **detección** que da el **porcentaje de afectación de cada hoja** por un hongo: 1,42 %, 1,61 %, 19,61 %, 25,94 %, 66,23 %, 74,9 %, 84,88 % y 98,94 %;
  - a la derecha, el **video** de una persona que camina por el vivero mientras el modelo calcula un **ratio de severidad** que **dispara alertas**. Tiene tres paneles: original, canopeo y "Oídio — Ratio 42.99 — Severity 1".
  - Son modelos de **visión por computadora** integrados al monitoreo de la sanidad y el estrés de los plantines.

![Detección de severidad](img/slide-10-deteccion-severidad.jpg)
*Slide 10: el porcentaje de afectación de cada hoja y el ratio de severidad del oídio sobre el video del vivero.*

- **Cómo se entrenan** (00:29:42): se cargan imágenes y se **validan con un experto**; con eso se entrenan **redes neuronales que clasifican**. En general son **varios modelos**: uno primero **separa la hoja o el tallo del síntoma**, y después otros trabajan cada síntoma. Detectan **hongos, enfermedades e insectos**.
- **Problemas más frecuentes** (slide 11): **oídio, más de 400**; restos de poda, 282; agresividad de poda, 270; lagarta, 260; ácaro, 187; cochinilla, 139. Según Santiago, son las **cantidades de imágenes** tomadas para entrenar el modelo en cada problema.
- **Clases de detección** (slides 12 a 14), muchas con **niveles de gravedad**:
  - trips (en brote; leve, moderado), cochinilla (en hojas y en tallos; leve, moderada, grave), ácaro (en hojas adultas; leve, moderado, grave), oídio (en brote leve; moderado, grave), pulgón (en brotes) y mosca blanca (en brotes);
  - *Botrytis* (en hoja), *Pestalotiopsis*, *Ctenarytaina*, heridas abiertas, **abarquillamiento** (3 pares de hojas), pares de hojas afectadas y **planta sana**.
- **Ya está funcionando**, y va a ser cada vez más común en los **invernáculos**.
- **No viene de la forestación:** se usaba en **cannabis** hace uno o dos años (00:30:52). La forestación suele tomar iniciativas de sectores "que tienen más inversión por metro cuadrado" y las adapta a sus problemas.

## 7. Silvicultura: drones (00:30:52)

- **Silvicultura** es cuando el plantín del vivero se pone en el campo.
- Los **drones** son una tecnología muy fuerte desde hace años, **sobre todo desde 2019**. No solo toman imágenes: **aplican productos químicos y fertilizan**, cosas que antes hacían un tractor o una persona.
- **Carga:** empezaron con **10 kg** y hoy cargan **100 kg**: un dron de 10 kg en **2016** y uno de 100 kg en **2026**, "10 veces más" en 10 años.

![Dron pulverizador](img/slide-16-dron-pulverizador.jpg)
*Slide 16: un dron (UAV) de aplicación en una plantación.*

- **Imágenes** (00:32:03): antes un dron de imagen era tomar fotos. Hoy toman imágenes **multiespectrales** (ven otras bandas, "más allá del ojo") y **térmicas**.
  - Se encontraron **correlaciones** entre los índices de esos sensores y la **severidad de enfermedades** o de **déficit de nutrientes**.
  - Quien trabaja con datos puede usarlos para entrenar **modelos de machine learning clásico**, como **regresiones** o modelos de decisión, que predicen cómo está una plantación.
  - En la slide 17, la severidad (%) **baja con el índice de clorofila** (CI; **R² = 0,75**) y **sube con la diferencia de temperatura entre el canopeo y el aire** (Tc − Ta; **R² = 0,67**). Los mapas muestran la severidad por árbol (0–45, 46–60, 61–70 y 71–100 %) y la temperatura (13 a 18 °C).

![Severidad, índice espectral y térmico](img/slide-17-espectral-y-termico.jpg)
*Slide 17: regresiones de la severidad contra un índice espectral y uno térmico, y mapas de severidad y temperatura.*

- **Radar** (00:33:40): una empresa **brasileña** le pone un **radar al dron** y encuentra **zonas con mucha humedad del suelo en profundidad**, e incluso **hormigueros**.
  - El radar **traspasa el suelo y el dosel** del bosque, así que se puede entrenar para ver cosas por debajo.
  - **Bandas** (slide 19): los sensores **ópticos** ven la superficie; los radares de **bandas X y C** llegan al dosel; la **banda L**, a **0,5 m** bajo tierra; la **banda P**, a **10 m**, donde están los hormigueros.
  - **Caso:** buscaron los hormigueros a mano y después vieron con el dron si había correlación. Según la transcripción, se equivocó en uno.

![Dron con radar](img/slide-18-dron-con-radar.jpg)
*Slide 18: el dron con radar y un mapa de humedad del suelo ("Umidade do solo", 16/07/2020).*

![Bandas de radar](img/slide-19-bandas-de-radar.jpg)
*Slide 19: hasta dónde llega cada sensor: ópticos, radares de bandas X y C (dosel), banda L (0,5 m) y banda P (10 m), donde están los hormigueros ("formigueiros").*

![Hormigueros en la imagen de radar](img/slide-20-radar-hormigueros.jpg)
*Slide 20: la imagen de radar de la plantación con los puntos marcados.*

- **Lo importante del dron** (00:34:42): hoy se le puede poner **cualquier sensor arriba**, algo imposible hace 10 años. Se volvió una tecnología central para seguir una plantación forestal.

## 8. Silvicultura: computadoras a bordo y tránsito controlado (00:34:42)

- Antes un tractor era convencional; hoy **no se concibe sin una computadora a bordo**, que registra lo que hace y lo **guía**.
- Hay tractores en el sector forestal que **siguen una prescripción previa**, precargada en la computadora. "La silvicultura, que antes era muy manual, hoy tiene drones y equipos con computadoras."
- La slide 21 muestra pantallas de **Hexagon Agriculture**: la actividad en curso ("Spraying"), el piloto automático, el estado del GNSS, la hora de inicio y la duración, y una pantalla de calibración de profundidad.

![Computadoras a bordo](img/slide-21-computadoras-a-bordo.jpg)
*Slide 21: pantallas de las computadoras a bordo de los tractores.*

- **Un caso de Argentina, de la agricultura** (00:35:52): en el congreso de **Aapresid** se mostró el **tránsito controlado agrícola**. La cosechadora le marca el camino al que junta la cosecha, y **solo circulan por esas huellas** para **cuidar el suelo**. Es posible porque las computadoras de los tractores **se comunican entre sí** y uno sigue al otro. Hoy se hace también en forestación.

![Tránsito controlado](img/slide-22-transito-controlado.jpg)
*Slide 22: tránsito controlado: las máquinas van por la huella y no pisan el resto del lote.*

- Mostró un esquema de tips para reducir la compactación, al que llamó "un árbol de decisión" (00:36:55):
  - **presión de inflado** de los neumáticos → según la carga y la velocidad;
  - **recambio de neumáticos** → radiales o radiales de alta flotación (los diagonales aparecen en rojo);
  - **ordenamiento de las líneas de guiado** → huellas coincidentes;
  - **autodescargable** → evitar movimientos innecesarios, descargar en las cabeceras, solo salir de la huella para descargar y colocar una bandeja de captación;
  - y, cortado en la slide, la **alta humedad del suelo**.

![Tips contra la compactación](img/slide-23-compactacion.jpg)
*Slide 23: qué se puede hacer ya para reducir la compactación del suelo.*

- **La agricultura marca el camino:** Santiago no es agrícola, pero fue al congreso porque "lo que ellos están haciendo, yo en 3 años lo voy a tener que hacer en forestal". Además, la agricultura "hace algunas macanas" y aprende rápido, y eso le ahorra errores a la forestación; por ejemplo, la tecnología para **no compactar el suelo** (00:37:48).

## 9. Silvicultura: geolocalización de plantines (00:37:48)

- **Problema:** antes no se sabía con precisión **dónde quedaba plantado cada árbol**. Geolocalizar es saber "centímetro a centímetro" en qué lugar quedó.
- **Por qué importa:** un plantín cuesta **alrededor de medio dólar** y se plantan miles: "no lo ves chiquito, pero al final, cuando suma, son un montón de dólares".
- Según la slide 24, la falta de **trazabilidad** en la plantación y la **reposición** impide identificar las causas de **mortalidad** de los plantines y mejorar la supervivencia. Era un problema en Uruguay.
- **Solución** (00:38:52): los plantadores usan un **tubo**, el **sarapico** (así lo llama la slide): ponen la planta adentro y lo clavan en el suelo. Es trabajo manual, pero le agregaron un equipo que, en cada plantación, **genera un punto de referencia** que se manda a la **nube** y se ve en un **mapa**.
  - Flujo (slide 25): captura y carga automática de datos → procesamiento → datos disponibles en ArcGIS Online, una web app, Field Maps (mapeo móvil), ArcGIS Enterprise y ArcGIS Pro.
  - La slide 24 muestra el visor web "Montes del Plata STA logger data", con las líneas plantadas sobre la imagen satelital. ✎ Montes del Plata es una empresa forestal y de celulosa de Uruguay.

![Mapa de plantación](img/slide-24-mapa-de-plantacion.jpg)
*Slide 24: las líneas de plantación registradas, en un visor web de Esri.*

![Sarapicos](img/slide-25-sarapicos.jpg)
*Slide 25: los plantadores con los sarapicos, los equipos y el flujo de los datos hasta ArcGIS.*

- **Análisis:** cruzaron los puntos con **datos de clima y de suelo** para buscar correlaciones; por ejemplo, con árboles **bien plantados que igual se morían**. Hicieron mapas con zonas **rojas** (murieron muchos) y **naranjas** (murieron menos, pero murieron), para buscar una explicación y **patrones**.
  - En la slide 26, un **heatmap de correlación** entre la cantidad de reposiciones y el clima de los 7 días previos: **lluvia acumulada −0,55**, **temperatura media +0,56**, **humedad relativa −0,60** y **viento −0,51**. ✎ Hubo más reposiciones después de días más cálidos y secos; son correlaciones moderadas.
  - También, para el rodal 1024, un boxplot de reposiciones por grilla (mediana 2, máximo 12) y el conteo de las grillas críticas: 35 con 5 reposiciones, 27 con 6 y cada vez menos, hasta una con 12. Y mapas de **reposiciones** y de **árboles por cada 126 m²**.

![Análisis de reposiciones](img/slide-26-analisis-reposiciones.jpg)
*Slide 26: la correlación de las reposiciones con el clima, su distribución por grilla y los mapas por rodal.*

- **Resultados** (00:39:58; slide 27, "Caso: Sarapicos geolocalizadores"):

| Cifra | Qué es |
|---|---|
| **0,85 m** | precisión promedio de geolocalización (**submétrica**) |
| **35 %** | mejora de precisión entre versiones del equipo |
| **46 días** | desvío máximo entre la fecha real y la administrativa (dato de la slide) |

- Usaron algoritmos **clásicos de machine learning**: **PCA** y **clustering (K-Means)**, que marcan las zonas críticas, y las cruzaron con el **sistema de gestión forestal**.
- Con la **generativa** se sumó soporte para quienes controlan: saber **cuándo hay que ir a controlar y cuándo no**, con modelos desarrollados con estos datos.

## 10. Silvicultura: PlanifiKER.IA y trazabilidad (00:41:12)

- "Antes hacer un sistema para que lo usaran 10 personas no era posible. Hoy, con la IA generativa, es posible."
- **PlanifiKER.IA:** una **aplicación web hecha con IA generativa** (ChatGPT, Claude, Gemini).
  - **Problema:** la planificación **mensual y semanal de los controles** era manual. Se llegaba tarde a ver si una planta se murió, no se cruzaba lo planificado con lo ejecutado y **los desvíos se detectaban tarde**.
  - **Solución** (slide 28): un "sistema de inteligencia operativa con LLM" que planifica, sigue y proyecta el cumplimiento de los controles de calidad, con **chat en lenguaje natural** y **mapa por núcleo y predio**.
  - **Resultados:** **de horas a minutos** para armar la planificación semanal, y **proyección** de la probabilidad de cumplir las metas antes de que se desvíen. La slide dice "**MVP** funcional, en validación con usuarios"; en clase dijo que está en uso "en casi todas las empresas de servicios, por lo menos de Uruguay".
  - Son aplicaciones para casos muy puntuales, "pero están solucionando cosas que antes no eran solucionables".
- **Trazabilidad** (00:42:30): mapas de trazabilidad de la plantación, y un **QR** que viene con la planta desde el vivero y dice **qué genética** se planta en cada lugar.

![Trazabilidad](img/slide-29-trazabilidad-qr.jpg)
*Slide 29: el QR en las bandejas del vivero, la plantación y un mapa de la plantación por colores.*

## 11. Silvicultura: visión por computadora e IoT en el campo (00:42:30)

- Hoy los modelos de **deep learning** de visión se entrenan muy bien **con muchas menos imágenes**.
- **Riego planta a planta:** una máquina que ya trabaja en la región, no solo en Uruguay, **riega los arbolitos**. Se planta **uno cada 2 m, en filas separadas por 4 m**: no se puede regar todo el campo como en la agricultura, hay que regar cada árbol.
  - Un sensor detecta la planta y da la señal de regar: **el agua cae solo sobre la planta** (00:43:37).
  - Es la integración de **robótica** (brazos que se ajustan) con detección e IA **en el lugar**: **edge computing**, el procesamiento se hace en el campo.
  - ✎ Con 2 × 4 m, cada planta ocupa 8 m²: unas **1.250 plantas por hectárea**.

![Riego localizado](img/slide-30-riego-localizado.jpg)
*Slide 30: la máquina que detecta cada plantín y lo riega.*

- **Control de malezas:** varias empresas argentinas trabajan con tractores con **cámaras** que detectan los distintos tipos de malezas con visión por computadora. La slide 31 muestra tres configuraciones de cámara (frontal, horizontal y lateral) y la segmentación de las malezas.

![Control de malezas](img/slide-31-control-de-malezas.jpg)
*Slide 31: las configuraciones de la cámara en el tractor y la detección de malezas.*

- **Estación meteorológica:** mide viento (veleta y anemómetro), humedad relativa y temperatura, y lluvia (pluviómetro), con un panel solar. Está **conectada a estos tractores**, y con ella se hacen modelos que dicen **cuándo regar** y **cuándo entrar al campo**.

![Estación meteorológica](img/slide-32-estacion-meteorologica.jpg)
*Slide 32: IoT y ciencia de datos: la máquina de riego y la estación meteorológica.*

- **Conectividad** (00:44:39): todo esto funciona con internet. En Uruguay hay internet por antenas y ahora **internet satelital**: hay **conexión en el 100 % del país**.
- "La idea no es que se acuerden de toda esta tecnología." Las tecnologías **no son nuevas** (una estación meteorológica tiene décadas, el deep learning también), pero antes **no se podían implementar ni integrar** en el campo.
- **Trampa de insectos:** el insecto **se posa**; un **sensor infrarrojo** le indica a una **cámara** que saque una foto; después la trampa **se mueve y lo captura** en un vaso. Hay **procesamiento de imagen, reconocimiento automático y envío de datos** a modelos que dicen **cuándo una plaga está causando problemas** (00:45:45).
  - Está **sola en el campo**: nadie va a controlarla. Hace 10 años no era posible: no había internet ni un chip que procesara en tiempo real.

![Trampa de insectos](img/slide-33-trampa-de-insectos.jpg)
*Slide 33: la trampa en una plantación de eucaliptos y la secuencia de captura. Imagen rearmada: en el PDF la secuencia queda cortada en el borde de la slide.*

## 12. Cosecha: los datos de las máquinas (00:45:45)

- Para Santiago es la etapa **más importante**: todo lo anterior es para llegar a un bosque que se pueda cosechar.
- **Ya no hay personas con motosierra o hacha: cortan máquinas.** Y esas máquinas tienen computadoras que registran todo: a qué hora empezó y terminó, cuántas maderas sacó, cuántos cortes hizo y dónde.
- **Todas las empresas del mundo tienen tableros** para ver esa información (00:47:02).

![Big data en la cosecha](img/slide-35-big-data.jpg)
*Slide 35: la computadora de la máquina y un tablero de Power BI.*

- **Caso SmartHarvest** ("cosecha inteligente"; slide 36):
  - **Problema:** el análisis de la producción de la cosecha (volumen, calidad, rendimiento) era **manual y lento**, y **las caídas de rendimiento se detectaban tarde**.
  - **Solución:** un tablero que consolida los **reportes HPR** de las cosechadoras, con un **agente de IA conversacional** (un chatbot) y un **parte semanal generado automáticamente**. Lo procesan agentes, en tiempo real.
  - **Resultados:** **de horas a minutos** para analizar la producción diaria; **alertas automáticas de desvíos de calidad por operador**; **en producción**, en uso diario.
  - Un **operador** puede saber cuánto está produciendo y **compararse con los demás** el mismo día. Viene de la **agricultura**, donde la cosechadora ya informaba lo que cosechaba.
  - ✎ HPR es el archivo de producción de la cosechadora (*harvested production*) del estándar StanForD.
- **Mapa de productividad** (slide 37): **cuántos árboles se cortaron por hectárea**, en colores. Son celdas de 25 × 25 m sobre un rodal de demostración de **42,7 ha**: 41.382 árboles procesados, promedio **969 árboles/ha** (mínimo 412, máximo 1.347; coeficiente de variación 18,2 %). La slide aclara que son **datos ficticios** para mostrar el concepto.

![Mapa de productividad](img/slide-37-mapa-de-productividad.jpg)
*Slide 37: la densidad de árboles cosechados por celda de 25 × 25 m.*

## 13. Planeamiento con IA generativa (00:48:18)

- Hay **equipos que solo hacen planificación táctica y estratégica** del bosque, a 20 o 30 años. Antes toda esta información era **improcesable**: hacían falta cinco personas.
- Hoy, si se tiene un **sistema de información geográfica** con mapas y llega esta información, la **IA generativa** permite integrarla y **decidir rápido**: "en la semana, antes de que la cosa se complique".
- **Caso SmartHarvest Geodatos** (slide 38):
  - **Problema:** los **datos árbol a árbol de la cosecha casi nunca se usan para planificar**, y la cartografía de gabinete en SIG es manual y lenta.
  - **Solución:** con los datos de cosecha y el **shapefile de rodales**, genera automáticamente capas listas para **QGIS, ArcGIS o Google Earth Engine**.
  - **8 capas** (1 de puntos y 7 rasters: volumen, VMI, factor de forma, DAP, altura…); **minutos** en lugar de días de trabajo de gabinete; grilla de **30 × 30 m**, compatible con **Sentinel-2 y Landsat**.
- **Una nueva línea de largada** (00:49:30): antes había **incumbentes**, empresas con mucha trayectoria en ciertos campos, como los mapas o los GPS. Hoy sistemas nuevos con IA generativa se ponen a su nivel, y las empresas hacen **sus propios sistemas** con su equipo, que sabe mucho del negocio.
  - Es una **democratización**, "relativa, porque hay que pagarla", pero **ya no están ciertas barreras de entrada**.

## 14. Cosecha: visión por computadora (00:49:30)

- **Medir la madera en el borde de camino:** se apila para que un camión se la lleve, y hay que saber **cuánta madera salió**. Entre los troncos hay **aire**, así que hacía falta tecnología para ver cuánta madera hay adentro (00:50:34).
  - Hoy se mide **con el celular, en tiempo real**, con modelos de **deep learning** y con el **LiDAR**: un sensor láser que Apple incluyó hace unos años en el **iPhone** y el **iPad** (sobre todo en la línea **Pro**). El láser rebota contra las superficies y permite medir en 3D, con **realidad aumentada**.
  - "Dudo que las personas que le pusieron ese sensor se hubiesen imaginado todo lo que se iba a generar alrededor."

![Volumen con el celular](img/slide-39-volumen-con-celular.jpg)
*Slide 39: medición de una pila de madera con el celular.*

- **Madera rajada** (00:51:52), un problema del **eucalipto**: a la izquierda la foto real; a la derecha, la **red neuronal** que calcula el **porcentaje rajado** y decide si la madera **se puede mandar a la industria**. Antes quedaba **a criterio del ojo** de la persona.

![Rajaduras](img/slide-40-rajaduras.jpg)
*Slide 40: un rollo de eucalipto rajado y la segmentación de la red.*

- **Corteza:** en la carga del camión, en azul, los **pedazos de corteza**, que la industria no quiere. Un modelo de deep learning la reconoce y dice si la carga se puede enviar a la planta.
- **Cabezal de la cosechadora:** corta el árbol y lo **descorteza**; con una cámara se puede ver si está haciendo bien su trabajo.

![Corteza](img/slide-41-corteza.jpg)
*Slide 41: la corteza detectada en la carga de un camión y el cabezal de la cosechadora.*

## 15. Cosecha: CompassForest y la extracción (00:52:56)

- Cuando la máquina corta los árboles, los rollos **quedan adentro del bosque**: tiene que venir **otra máquina a sacarlos al borde de camino**.
- Hay **software "como un Google Maps para moverse adentro de un campo"** que **optimiza las rutas**: la madera sale más rápido, con **menos combustible**, y el operador se preocupa menos por el camino y más por manejar bien la máquina.
- **Caso CompassForest** (slide 42; las cifras no se leyeron en clase):
  - **Problema:** la **distancia de extracción define el pago a las empresas extractoras**, y hoy se calcula a mano con SIG y personal muy calificado: es lento y subjetivo.
  - **Solución:** una plataforma **webGIS** que estima el **ángulo de plantación con visión por computadora**, **optimiza las rutas** hasta el borde de camino y genera la **microplanificación**.
  - **20–25 %** de ahorro estimado en los costos logísticos de extracción, equivalente a **~US$1 por m³** extraído; impacto potencial de **más de 10 millones de m³ por año** a escala país.

## 16. Planeamiento: inventarios (00:52:56)

- **Inventariar** es medir los árboles: el **diámetro** y la **altura**, y con eso **proyectar cuánta madera** va a haber. Antes lo hacían **personas** (slide 43: dos técnicas en un pinar y un hipsómetro **Haglöf Vertex 5** con su transpondedor).

![Inventario manual](img/slide-43-inventario-manual.jpg)
*Slide 43: el inventario a campo y el hipsómetro Vertex 5.*

- **Hoy hay aplicaciones con fotos:** personas que no saben tanto de árboles van al campo, toman imágenes y proyectan el volumen (00:53:59).

![Inventario con fotos](img/slide-44-inventario-con-fotos.jpg)
*Slide 44: el inventario con la cámara del celular.*

- **Drones con cámaras y LiDAR** (el mismo sensor del iPhone): en **un día vuelan 3.000 a 4.000 ha** y dicen **cuánta madera** tiene el bosque, con **mapas** del **diámetro promedio** (zonas más gruesas y más finas) y de la **altura**.
  - Slide 45: la **nube de puntos** LiDAR de una plantación ("datos normalizados"). Slide 46: el dron con el sensor en una camioneta y un equipo en un trípode. Slide 47: mapas por celda del **DAP medio** y de la **altura máxima** de dos rodales.

![Nube de puntos LiDAR](img/slide-45-nube-de-puntos-lidar.jpg)
*Slide 45: la nube de puntos LiDAR normalizada de una plantación.*

![Dron con LiDAR](img/slide-46-dron-lidar.jpg)
*Slide 46: el dron con el sensor y un equipo en trípode.*

![Mapas de DAP y altura](img/slide-47-mapas-dap-y-altura.jpg)
*Slide 47: mapas por celda del DAP medio y de la altura máxima de los rodales.*

- **Lo importante no es el dron en sí**, sino lo que permitió: **ponerle sensores** y **baterías más grandes** para volar más tiempo. Hoy es **insustituible** en el sector forestal; "lamentablemente en las guerras se está viendo el rol que tienen" (00:55:00).
- Hay **un rango de equipos** para cada necesidad (slide 48): para **contar plantines y árboles jóvenes** (hasta 10 m) sirven todos (DJI Mavic Pro 2, Phantom 4 Pro, Phantom 4 RTK, Matrice 300 con cámara Zenmuse P1, y Wingtra One y Trinity F90+ con cámara Sony RX1); para **contar árboles adultos y medir su altura**, todos menos los Phantom 4.

![Drones para inventario](img/slide-48-drones.jpg)
*Slide 48: qué drones sirven para contar plantines y para contar y medir árboles adultos.*

- **Mapas:** antes iba un **agrimensor**; hoy un dron hace un vuelo, se bajan los datos y se genera un mapa que dice cuántas hectáreas tiene el bosque.

![Mapa con dron](img/slide-49-mapa-con-dron.jpg)
*Slide 49: el mapa de un bosque hecho con dron.*

## 17. Percepción remota (00:55:00)

- Era uno de los términos de la encuesta que no se conocían.
- **Percepción remota** es todo lo que se percibe a distancia; el caso clásico son los **satélites**. Con información satelital se generan **índices** que muestran, por ejemplo, **desde el cielo** que un bosque se prendió fuego. Los **drones** también son percepción remota.
- **Un incendio grande en Uruguay** (00:56:04): a la derecha, el bosque quemado; a la izquierda, el **mapa satelital con índices**. En **rojo**, donde más se quemó: ahí habrá que **cortar y replantar**.

![Incendio](img/slide-50-incendio.jpg)
*Slide 50: el mapa de severidad del incendio por rodal y el bosque de eucaliptos quemado.*

- **Monitoreo de un cultivo:** verde es que está "precioso"; amarillo, riesgoso; naranja, "tirando a horrible"; rojo, "horrible". Con un satélite se puede monitorear **sin ir al campo**. Hay satélites que pasan **todos los días** y otros **una vez por semana**.
  - La slide 51 (estado del cultivo: lote 1, soja, 25/07/2017) usa una leyenda de **actividad fotosintética**: rojo, nula a muy baja; naranja, baja; amarillo, media; verde, alta.

![Estado del cultivo](img/slide-51-estado-del-cultivo.jpg)
*Slide 51: el estado del cultivo según la actividad fotosintética.*

## 18. Monitoreo y protección: Satellites on Fire (00:56:04)

- **Satellites on Fire** es una empresa **argentina**; Santiago conoce a su fundador y al equipo. "Si no la conocen, búsquenla" (00:57:21).
- **Nació de un problema:** saber **cuándo se inicia un fuego** con información de **satélites**, sin depender de una persona o de una cámara.
- Los métodos tradicionales (slide 54):
  - **llamadas** de vecinos o bomberos: llegan **sin coordenadas precisas ni contexto**, y es difícil saber dónde es y cómo llegar;
  - **cámaras en torres:** poca visibilidad de noche o con niebla, y falta de geolocalización;
  - **imágenes satelitales tradicionales (NASA FIRMS):** alertas que llegan **horas o incluso días** después del inicio del fuego.

![Satellites on Fire: el problema](img/slide-54-satellites-on-fire-problema.jpg)
*Slide 54: por qué las alertas tradicionales llegan tarde.*

- **Qué hace:**
  - además del **riesgo de incendio**, dice **cuánta área se quemó** y ayuda a diseñar **estrategias de protección**;
  - tiene información **cada 10 minutos en toda América**: tu campo y **el del vecino**;
  - uno de sus algoritmos está validado: detecta **35 minutos antes que el algoritmo de la NASA (NASA FIRMS)**, en promedio. "Fue un logro importantísimo."
- **Más datos de la slide 55:**
  - **Prevención:** analiza el **área quemada en los últimos 10 años** y cuántas hectáreas se podrían haber salvado; consultoría para elegir la estrategia; **rayos**, la principal causa natural de los incendios forestales, con detecciones **cada 20 segundos**. En el ejemplo, el área quemada sube de ~170 ha en 2014 a más de 1.100 ha en 2023.
  - **Detección con cámaras** ópticas o térmicas en torres, que rotan **360°**: detectan incendios **en los primeros 3 minutos**, con más certeza que el satélite, y las alertas las supervisan expertos.
  - **Alertas 24/7** por WhatsApp, email, push o SMS.
  - **Monitoreo inteligente:** información meteorológica y **predicción de la propagación** con IA, según la meteorología, la topografía y la vegetación.

![Satellites on Fire](img/slide-55-satellites-on-fire.jpg)
*Slide 55: prevención, detección por satélites y cámaras, alertas y predicción de la propagación.*

- **Deforestación** (00:58:41): también detectan la **tala ilegal** de un bosque, para monitorear selvas y plantaciones protegidas. En la slide 56: alertas satelitales de cambios en la cobertura arbórea, combinando plataformas como **Global Forest Watch**, con **10 m** de resolución; el usuario confirma si fue un evento real.

![Deforestación](img/slide-56-deforestacion.jpg)
*Slide 56: las alertas de deforestación, con la probabilidad y la pregunta de validación.*

- Son herramientas que ya estaban; con la IA y el **conocimiento del problema** se volvieron soluciones que hoy se implementan en el sector forestal.

## 19. Agentes de IA y control de procesos (00:58:41)

- "Hoy ya no se habla de asistentes, se habla de **agentes**": IA integrada que **trabaja 24/7** y ejecuta acciones determinadas, mano a mano con las personas.
- **Rodales:** un modelo que, **con indicaciones**, dibuja el **rodal**. En la imagen, arriba el bosque en pie y abajo el cortado; el modelo encierra lo que habría que **replantar**. Antes lo hacía un **dibujante**; hoy lo hacen solos, pero **un experto los va corrigiendo y entrenando** (00:59:56).
  - Es un **modelo liberado por Meta** que no se usaba en forestal: lo probaron y funciona (01:04:51). ✎ Probablemente SAM (*Segment Anything*).
  - A la derecha de la slide hay una captura de la galería de *Artifacts* de Claude, con herramientas como "Seguimiento DGF — CSV para Google…", "Project Dashboard Generator" y "Sistema Multi-Agente con Orquestador". No la comentó.

![Rodales](img/slide-58-rodales.jpg)
*Slide 58: los rodales delimitados sobre la imagen y herramientas armadas con IA generativa.*

- "Esto ya no es una moda, vino para quedarse": sin esto integrado en los procesos no se alcanza a la competencia.
- **Carga y validación de tareas** (slide 59, "La solución en 4 pasos. Agentes de IA automatizando tareas"):

| Paso | Qué hace |
|---|---|
| 1. Carga SGF | Las empresas de servicios suben el **reporte semanal de operaciones** del sistema de gestión forestal. |
| 2. Validación | El agente valida las operaciones (preparar el suelo, plantar…): solo las **aprobadas**, con **fecha de ejecución** y **rodal** asignado. |
| 3. Fecha de control | Calcula el **plazo** según la regla de cada tipo de operación. |
| 4. Alertas | **WhatsApp** al responsable de campo si hay atraso; **email** al supervisor. |

- "Todo esto hoy está agentizado, con herramientas que están disponibles para todos" (01:01:08).
- **Caso Tableros y alertas** (slide 60): agentes que controlan procesos del campo y avisan por **Telegram** (o WhatsApp).
  - **Problema:** el seguimiento de las tareas de campo vive disperso en **planillas sin alertas**, e instalar software técnico no siempre es viable para el cliente.
  - **Solución:** un **tablero HTML generado desde una planilla** y alertas por Telegram **según la criticidad**; el sistema recoge las respuestas y actualiza el seguimiento.
  - **0 instalación** (el cliente recibe un ejecutable listo para usar), **US$0** de costo recurrente (corre en la propia PC) y **loop cerrado**: alerta → respuesta → seguimiento, sin intervención. La captura muestra el resumen del bot: tareas vencidas, que vencen hoy, en plazo y completadas, las críticas y el estado por persona.
- Hay una **integración muy fuerte** entre las oficinas de control central y el campo, con avisos automatizados.

![Alertas por Telegram](img/slide-60-alertas-telegram.jpg)
*Slide 60: el resumen diario del bot de Telegram y las cifras del caso.*

## 20. Síntesis (01:01:08)

- Hace 3 años se decía "hay que tener los datos". Hoy **no alcanza con tenerlos**: importa quién logra **transformarlos en mejores decisiones, y más rápido**. "El futuro forestal no lo definirá quien tenga más datos, sino quien logre convertirlos en mejores decisiones."
- La **forestación 4.0**, la de la primera presentación, **conectó las máquinas**; la **5.0 conecta datos, decisiones, personas e IA**.
- Quizás ninguna empresa es totalmente 5.0, pero muchas tienen mucho de eso en su operación diaria (01:02:24).
- **"El desafío ya no es digitalizar. El desafío es aprender a pensar distinto."** Con su formación, los alumnos van a ser parte de esto, y el sector forestal es una fuente de trabajo.

## 21. ¿Qué es pensar distinto? (01:02:24)

- Lola preguntó cómo se encara eso (01:03:42). Santiago:
  - La **IA generativa** permite plantearse cosas que antes no se hacían. Antes, **una solución para una empresa de cinco personas no era viable**; hoy sí, porque **en muy pocas horas** se desarrolla algo y se genera capacidad dentro de la organización para seguir desarrollando.
  - Antes la respuesta era "andá a tal plataforma", una solución genérica que no se adaptaba al caso. Ahora es "lo podemos hacer", y "de repente **con 10 horas lo tenés**" (01:04:51).
  - **Animarse a probar y a prototipar** lo que antes era muy caro.
  - **Modelos liberados:** el de los rodales es un modelo que liberó **Meta**; no se usaba en forestal y "no había casos de uso".
  - "Se barajó y se dio de vuelta": quien siga pensando con la lógica de siempre va a **llegar tarde** y quedar afuera (01:05:54).
- **Gabriel Quiroga** (01:07:06): su **tesis** se demoró un par de meses porque encuentra **papers que hacen cosas parecidas** y tiene que leerlos: "no termina nunca", porque las cosas van mucho más rápido.
- Lola: los ingenieros van a tener que **cambiar el mindset**.

## 22. Preguntas (01:08:23)

- **Gabriel: ¿los drones de 100 kg son teleoperados o autónomos?**
  - **Necesitan un operador, pero funcionan solos:** se hace una **planificación de vuelo previa** y despegan y hacen el trabajo solos. **La operación de vuelo es totalmente autónoma**; las personas los **recargan** y les cargan el producto (fertilizante, o agua para un químico).
  - Las empresas de drones eran **muy cerradas**, porque son equipos pesados de alto riesgo: "si se te caen arriba te pueden matar". Hoy **abren el SDK** para que uno programe un uso y lo integre a su tecnología; por ejemplo, un software que **detecte los árboles y aplique solo sobre cada uno**, algo que al fabricante no le es rentable desarrollar (01:10:06).
  - En la guerra de **Rusia** hay drones que operan **sin GPS**, con otras referencias, para no ser derribados. Eso va a llegar a los drones de trabajo y va a cambiar las reglas del juego (01:11:10).
- **Rodrigo Hernández: ¿todavía entrenan modelos o consumen los del mercado?**
  - **Conviven los dos mundos** (01:12:44):
    - **Deep learning propio:** siguen **entrenando con datos de los clientes** para ciertos problemas, como las enfermedades del vivero. En **visión por computadora** el entrenamiento sigue siendo importante.
    - **IA generativa:** muy buena para **aplicaciones y soluciones puntuales** para clientes.
  - Con imágenes, los modelos generativos "siguen siendo grandes **inventores**": no son confiables. Además, **no los entrenás vos**: son tan grandes que dependés de lo que te dan. A veces anda y muchas veces no, y terminás en las redes que sí podés entrenar (01:13:56).
  - **Entrenar hoy es mucho más barato** que antes: la máquina de riego, cuando empezó, "no tiene nada que ver" con la de hoy.

## 23. Cierre (01:13:56)

- Terminaron **temprano**. Lola le pidió a Santiago la **presentación nueva** para mandarla.
- **TP final:** Lola armó el **formulario** para cargar los trabajos. Un alumno ya se escribió con Martín, pero la idea es hacerlo prolijo desde el formulario. Ahí están las **fechas límite** ("las puse muy atrás", pero cuanto antes mejor) y **ejemplos de trabajos de exalumnos**: lo manda **al día siguiente**. **Martín está disponible** y responde enseguida (01:15:23).
- **Próxima clase:** martes 17/11 (según el cronograma, anuales, con Sebastián Mazzilli).

## Anexo: slides del PDF que no se comentaron

Después de la percepción remota, Santiago dijo "voy a ir avanzando acá porque quiero ir a ese caso" (00:57:21) y pasó directo a Satellites on Fire. Quedaron sin comentar:

**Monitoreo y protección (slide 52):** "Plagas, incendios y deforestación: de la alerta que llega tarde a la detección temprana con sensores, satélites e IA."

**Caso: Trampas inteligentes, con INIA Tacuarembó (slide 53)**
- **Problema:** monitorear plagas con inspección manual es caro, lento y poco escalable. La **defoliación severa** puede reducir **hasta 50 % el crecimiento anual**.
- **Solución:** trampas con **feromonas y luz** que reconocen los insectos **con IA en el propio dispositivo**, con IoT, **energía solar** y **modelos fenológicos en la nube**.
- **30–50 imágenes** alcanzan para **reentrenar el modelo ante una plaga nueva**, y **1 visita por mes** alcanza para el mantenimiento.
- Las capturas de ejemplo miden cada insecto: "Unknown", 5,4 × 2,1 mm (25/05/2026), y "Unknown", 7,3 × 3,9 mm (04/06/2026).
- ✎ Es distinta de la trampa de la slide 33, que captura al insecto en un vaso: esta lo atrae con feromonas y luz.

![Trampas inteligentes](img/slide-53-trampas-inia.jpg)
*Slide 53 (no comentada): la trampa en una plantación de eucaliptos y dos insectos fotografiados y medidos.*

## Correcciones de la transcripción automática

| Dice la transcripción | Es |
|---|---|
| lse posgrados | Lola (la cuenta del LSE, que organiza el posgrado) |
| Santiago Ferr | Santiago Ferrando |
| superb | "súper bien" (el resultado del multiple choice) |
| ciudad Ríos | Entre Ríos |
| hay corrientes | y Corrientes |
| madera cerrado | madera aserrada |
| Patagoña | Patagonia |
| civilicultura, cicultura, civicultura, laicultura | silvicultura |
| forcal, frestación, enforestación, enfrentación | forestal, forestación, en forestación |
| centro forestal, centro foral, seor | sector forestal |
| sector frutal | sector forestal |
| La frustración no es la primera en innovar | la forestación no es la primera en innovar |
| la idea genativa, negativas, asignativa | la IA generativa |
| alevero, libero | el vivero |
| plantiles | plantines |
| Telviando | Telegram (✎ probable) |
| el lagartos | la lagarta (una de las plagas del vivero) |
| por cuadrado | por metro cuadrado |
| el dosel de un B | el dosel de un bosque |
| hornilleros | hormigueros |
| le invocó en uno el error | se equivocó en uno (✎ probable) |
| Presid Argentina | Aapresid |
| trastores | tractores |
| computing | (edge) computing |
| control de malas | control de malezas |
| estación metrológica | estación meteorológica |
| anten | antenas |
| Planifiker | PlanifiKER.IA |
| Smart Harvest | SmartHarvest |
| liher, liar, lider | LiDAR |
| laster | láser |
| eucalipsus | eucaliptus |
| dipling | deep learning |
| cortesis | corteza |
| compafores | CompassForest |
| gris mensor | agrimensor |
| NASA Firms | NASA FIRMS |
| CPS | GPS |
| subestino | su destino |
| ra base | otra base |

## ✎ Relevancia para IA / ideas de TP

**Casos de la clase que sirven de punto de partida:**
- Visión en el vivero: severidad por hoja y por video, con redes en cascada (órgano → síntoma) y la validación de un experto.
- Geolocalización de la plantación cruzada con clima y suelo para explicar la mortalidad (PCA, K-Means).
- Aplicaciones puntuales con IA generativa, como PlanifiKER.IA: "con 10 horas lo tenés".
- Volumen de la madera apilada con el celular (deep learning + LiDAR); rajaduras y corteza por visión.
- Rutas de extracción (CompassForest) e inventario con drones LiDAR.
- Detección temprana de incendios y de deforestación por satélite (Satellites on Fire).
- Agentes que validan reportes y alertan por WhatsApp o Telegram.
- Programar sobre el **SDK** de un dron (por ejemplo, aplicar solo sobre cada árbol).
- Probar en forestal modelos liberados para otra cosa, como el de Meta para los rodales: "no había casos de uso".

**Lecturas propias desde IA:**
- **Supervivencia de plantines:** predecir la mortalidad y la reposición con el punto GPS de cada plantín, el clima de los días siguientes y el suelo. Las correlaciones de la slide 26 (|r| ≈ 0,5–0,6) piden sumar variables de suelo y de manejo.
- **Reentrenamiento con pocos datos en el borde:** clasificar una plaga nueva con 30–50 imágenes en la misma trampa (few-shot, transfer learning).
- **Segmentación con modelos fundacionales:** SAM sobre Sentinel-2 o sobre vuelos de dron para delimitar rodales, áreas quemadas o lo que hay que replantar.
- **Series temporales de las máquinas:** detectar caídas de rendimiento por operador en los HPR antes del parte semanal.
- **Optimización:** las rutas de extracción como un problema de caminos mínimos sobre un grafo, condicionado por el ángulo de plantación.
- **Fusión de sensores:** combinar multiespectral, térmico y radar para estimar el estrés y las plagas del suelo, como los hormigueros.
- **Generativa contra modelo propio:** la advertencia de Santiago ("la generativa inventa" con imágenes) es un buen eje para comparar los dos enfoques en la misma tarea.

## ✎ Glosario

**Sector y ciclo forestal**
- **Forestación:** plantar árboles para producir madera; en la región, sobre todo eucaliptos y pinos.
- **Celulosa:** fibra de la madera; materia prima del papel y de productos como pañales y ropa.
- **Madera aserrada:** tablas y tirantes cortados en un aserradero, para la construcción.
- **Biomasa:** madera usada para generar energía.
- **Vivero:** donde se producen los plantines.
- **Plantín:** la planta joven que sale del vivero para plantarse.
- **Silvicultura:** plantar y manejar el bosque para que crezca y dé madera.
- **Cosecha forestal:** cortar los árboles; hoy, con máquinas cosechadoras.
- **Cabezal:** la parte de la cosechadora que agarra, corta y descorteza el árbol.
- **Extracción:** sacar los rollos cortados desde adentro del bosque hasta el borde de camino.
- **Borde de camino:** donde se apila la madera para que la cargue un camión.
- **Rodal:** unidad de manejo del bosque: un área homogénea (misma especie, edad y manejo).
- **Turno:** los años entre la plantación y la cosecha.
- **Reposición:** volver a plantar donde murió un plantín.
- **Sarapico:** el tubo plantador que se clava en el suelo para poner el plantín.
- **Inventario forestal:** medir los árboles para estimar el volumen de madera y proyectar el crecimiento.
- **DAP:** diámetro a la altura del pecho (1,3 m).
- **VMI:** volumen medio individual (por árbol).
- **Factor de forma:** relación entre el volumen real del árbol y el de un cilindro con el mismo DAP y la misma altura.
- **Hipsómetro:** instrumento para medir la altura de los árboles, como el Vertex.
- **Agrimensor:** profesional que mide terrenos y hace planos.
- **Defoliación:** pérdida de hojas, por ejemplo por plagas.
- **Compactación:** suelo apretado por el tránsito de las máquinas, que dificulta el paso de las raíces y del agua.
- **Tránsito controlado:** circular siempre por las mismas huellas para no compactar el resto del lote.

**Sanidad del vivero**
- **Oídio:** hongo que forma un polvillo blanco sobre las hojas.
- ***Botrytis*:** hongo del moho gris.
- ***Pestalotiopsis*:** hongo que mancha las hojas.
- **Cochinilla, ácaro, trips, pulgón, mosca blanca:** plagas que chupan la savia.
- **Lagarta:** oruga que come las hojas.
- ***Ctenarytaina*:** psílido (insecto chupador) del eucalipto.
- **Abarquillamiento:** hojas enruladas.

**Tecnología**
- **UAV:** vehículo aéreo no tripulado (dron).
- **Multiespectral:** sensor que capta varias bandas, incluidas algunas que el ojo no ve, como el infrarrojo cercano.
- **Cámara térmica:** mide la temperatura de las superficies. Una planta estresada transpira menos y se calienta.
- **Índice de clorofila:** índice espectral relacionado con el contenido de clorofila de las hojas.
- **Radar (bandas X, C, L y P):** sensor activo de microondas; cuanto más larga es la onda, más penetra.
- **LiDAR:** sensor láser que mide distancias y arma una nube de puntos en 3D.
- **Nube de puntos normalizada:** con las alturas medidas sobre el suelo y no sobre el nivel del mar.
- **GNSS / GPS / RTK:** posicionamiento satelital. RTK corrige la posición con una base para lograr precisión centimétrica.
- **Percepción remota:** obtener información a distancia, con satélites o drones.
- **Sentinel-2 / Landsat:** satélites de observación de la Tierra, de 10 m y 30 m de resolución.
- **NASA FIRMS:** el sistema de la NASA que publica los focos de calor detectados por satélite.
- **Global Forest Watch:** plataforma de monitoreo de bosques con alertas de deforestación.
- **SIG / webGIS:** sistema de información geográfica / en la web.
- **Shapefile:** formato de archivo de capas vectoriales (por ejemplo, los polígonos de los rodales).
- **QGIS / ArcGIS / Google Earth Engine:** herramientas SIG: libre, comercial y en la nube de Google.
- **HPR:** reporte de producción de la cosechadora (estándar StanForD).
- **Computadora a bordo:** la de la máquina, que registra y guía la operación.
- **Prescripción:** el plan de trabajo precargado que sigue la máquina.
- **Edge computing:** procesar en el dispositivo, en el campo, sin mandar todo a la nube.
- **Modelo embebido:** un modelo que corre dentro del celular o del dispositivo.
- **IoT:** dispositivos conectados que mandan datos, como estaciones y trampas.
- **SDK:** kit de desarrollo para programar sobre un equipo o una plataforma.
- **Agente de IA:** IA que ejecuta tareas sola (validar, calcular, alertar), con personas que validan y deciden.
- **LLM:** modelo de lenguaje grande, como ChatGPT, Claude o Gemini.
- **MVP:** producto mínimo viable.
- **Incumbente:** empresa establecida en un mercado.
- **PCA:** análisis de componentes principales.
- **K-Means:** algoritmo de clustering que agrupa los datos en *k* grupos.
- **R²:** proporción de la variabilidad que explica una regresión.

## ✎ Preguntas de práctica

1. ¿Qué dos provincias argentinas son polos forestales y qué producen?
2. ¿Por qué Uruguay es relevante en forestación? ¿Con qué país está muy vinculado y por qué?
3. ¿Qué es la celulosa y para qué se usa?
4. ¿Qué dice el estudio del MIT que citó Santiago y qué conclusión saca para el sector forestal?
5. ¿Qué dos cambios tecnológicos hicieron cambiar la presentación desde la primera vez?
6. Comparar la forestación 4.0 y la 5.0 en foco, rol de la IA, personas, objetivo y organización.
7. Dar el ejemplo de la estación meteorológica para la 5.0 y el de las máquinas de Brasil.
8. ¿Cuáles son las etapas del ciclo forestal y cuál está por encima de todas?
9. ¿Cuánto dura un turno forestal?
10. ¿Cómo se monitoreaba un vivero antes y cómo se hace ahora?
11. ¿Cómo se organizan los modelos de diagnóstico del vivero y cómo se entrenan?
12. ¿Cuál es el problema con más imágenes en el vivero? ¿De qué cultivo vienen estas herramientas?
13. ¿Cuánto cargaba un dron en 2016 y cuánto en 2026? ¿Qué hacen, además de tomar imágenes?
14. ¿Qué relación hay entre la severidad y los índices espectral y térmico? ¿Con qué modelos se trabaja?
15. ¿Qué detecta el dron con radar? ¿Qué banda llega más profundo?
16. ¿Qué es el tránsito controlado y de dónde viene el ejemplo?
17. ¿Qué problema resuelven los sarapicos geolocalizadores y cuáles son sus tres cifras?
18. ¿Cómo analizaron la mortalidad de los plantines?
19. ¿Qué es PlanifiKER.IA, qué problema resuelve y con qué herramientas se hizo?
20. ¿Por qué hay que regar planta por planta? ¿Qué es el edge computing en ese ejemplo?
21. ¿Cómo funciona la trampa de insectos de la clase? ¿Por qué no era posible hace 10 años?
22. ¿Qué datos genera una cosechadora y qué hace SmartHarvest con ellos?
23. ¿Qué capas genera SmartHarvest Geodatos y por qué la grilla es de 30 × 30 m?
24. ¿Por qué es difícil medir la madera apilada y cómo se hace hoy con el celular?
25. ¿Qué problemas de calidad de la madera se detectan con visión por computadora?
26. ¿Qué optimiza CompassForest y cuánto ahorraría?
27. ¿Qué se mide en un inventario forestal y cómo cambió con los drones?
28. ¿Qué es la percepción remota? Dar los dos ejemplos de la clase.
29. ¿Qué hace Satellites on Fire y qué ventaja tiene sobre NASA FIRMS?
30. ¿Qué hace el modelo de los rodales y de dónde salió?
31. Describir los 4 pasos del agente de control de operaciones.
32. ¿Cuál es la síntesis de la clase?
33. ¿Los drones de 100 kg son autónomos? ¿Qué se está abriendo en esa industria?
34. Según Santiago, ¿conviene entrenar modelos propios o usar los del mercado?

<details>
<summary>Respuestas</summary>

1. Entre Ríos y Corrientes: producción para biomasa y madera aserrada (las tablas para la construcción en Buenos Aires).
2. Porque la inversión extranjera lo tecnificó y es referente en implementación de tecnologías. Con Brasil, líder mundial en producción de celulosa.
3. Una fibra que se saca de la madera. Se usa para papel, ropa y pañales, donde es lo que absorbe.
4. Que el 95 % de las organizaciones que invirtieron en IA generativa no obtiene retorno medible (MIT NANDA, 2025). La diferencia está en llevar la IA a la operación y a la decisión: el sector forestal genera muchos datos, pero hay una brecha entre las herramientas, los datos y la operación.
5. La IA generativa en los procesos y el desarrollo de los chips (Nvidia), que hace útiles sensores que antes eran limitados.
6. 4.0: conectar máquinas; la IA analiza datos; las personas operan los sistemas; eficiencia y productividad; organización digitalizada. 5.0: conectar decisiones; la IA propone, interpreta y colabora; las personas deciden con la IA como asistente; productividad + ambiente + resiliencia; la organización aprende de sus propios datos.
7. Una estación meteorológica que detecta falta de agua manda una señal para no plantar (feedback entre áreas). En Brasil hay máquinas que cortan árboles solas en el bosque, manejadas a distancia desde un simulador en la ciudad.
8. Vivero, silvicultura, cosecha y logística, con el planeamiento (inventario) por encima.
9. Como mínimo 7–8 años en un ciclo corto; en general, 20 a 30 años en el Cono Sur.
10. Antes, personas con experiencia recorrían el vivero y decidían a ojo. Ahora, celulares con modelos embebidos (visión y cámaras térmicas), alertas por WhatsApp o Telegram y tableros.
11. Varias redes neuronales: una separa la hoja o el tallo del síntoma y otras clasifican cada síntoma, con niveles de gravedad. Se entrenan con imágenes validadas por un experto.
12. El oídio, con más de 400. Del cannabis.
13. 10 kg y 100 kg. Aplican productos químicos y fertilizan.
14. La severidad baja con el índice de clorofila (R² = 0,75) y sube con la diferencia de temperatura entre el canopeo y el aire (R² = 0,67). Con machine learning clásico: regresiones y modelos de decisión.
15. La humedad del suelo en profundidad y los hormigueros. La banda P, hasta 10 m.
16. Que las máquinas circulen solo por las huellas, comunicándose entre sí, para no compactar el suelo. De la agricultura: el congreso de Aapresid, en Argentina.
17. La falta de trazabilidad: no se sabía dónde ni cuándo se plantaba y se reponía, así que no se podía explicar la mortalidad. 0,85 m de precisión promedio, 35 % de mejora entre versiones y 46 días de desvío máximo entre la fecha real y la administrativa.
18. Cruzaron los puntos con clima y suelo, hicieron mapas de zonas con mucha y poca mortalidad y usaron PCA y clustering K-Means.
19. Una aplicación web hecha con IA generativa (ChatGPT, Claude, Gemini) para planificar los controles de calidad. Reemplaza la planificación manual, que detectaba tarde los desvíos: pasa de horas a minutos y proyecta si se van a cumplir las metas.
20. Porque se planta uno cada 2 m en filas a 4 m, y regar todo el campo desperdicia agua. La máquina detecta la planta y riega en el lugar, con el procesamiento en el campo.
21. El insecto se posa, un sensor infrarrojo dispara la cámara y la trampa lo captura en un vaso; la imagen se reconoce y se manda a modelos de plagas. Antes no había internet en el campo ni chips para procesar en tiempo real.
22. La hora de inicio y fin, cuántas maderas y cortes, y dónde cortó. SmartHarvest consolida los reportes HPR en un tablero con un agente conversacional, un parte semanal automático y alertas por operador.
23. 1 capa de puntos y 7 rasters (volumen, VMI, factor de forma, DAP, altura…). La grilla es compatible con Sentinel-2 y Landsat.
24. Porque entre los troncos hay aire. Con deep learning y con el LiDAR del iPhone o el iPad Pro, con realidad aumentada.
25. Las rajaduras del eucalipto (el porcentaje rajado), la corteza en la carga del camión y el descortezado que hace el cabezal.
26. Las rutas de extracción hasta el borde de camino, que definen el pago a las extractoras. Entre 20 y 25 % de los costos logísticos de extracción, ~US$1/m³.
27. El diámetro y la altura, para proyectar el volumen. Un dron con LiDAR vuela 3.000–4.000 ha por día y genera mapas de volumen, diámetro y altura.
28. Percibir a distancia, con satélites o drones. El mapa de severidad del incendio en Uruguay y el monitoreo del estado de un cultivo por colores.
29. Detecta incendios con satélites (y cámaras), da el riesgo y el área quemada, alerta y monitorea la deforestación. Tiene datos cada 10 minutos de toda América y detecta 35 minutos antes que NASA FIRMS, en promedio.
30. Con indicaciones, dibuja el rodal y lo que hay que replantar, y un experto lo corrige. Es un modelo liberado por Meta que no se usaba en forestal.
31. Carga del reporte semanal del SGF → validación (solo aprobadas, con fecha y rodal) → cálculo del plazo según el tipo de operación → alertas por WhatsApp al responsable de campo y por email al supervisor.
32. La 4.0 conectó las máquinas; la 5.0 conecta datos, decisiones, personas e IA. El desafío ya no es digitalizar, sino aprender a pensar distinto: gana quien convierte los datos en mejores decisiones.
33. El vuelo es autónomo, con un plan previo, pero un operador los recarga. Las empresas abren el SDK para que se programen aplicaciones propias.
34. Conviven: la visión por computadora se sigue entrenando con datos propios, porque la generativa "inventa" con imágenes y no se controla; la generativa sirve para aplicaciones puntuales. Además, entrenar es mucho más barato que antes.

</details>
