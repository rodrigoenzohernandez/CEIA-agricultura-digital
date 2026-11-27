# Trabajo final integrador

**Mentor:** Martín Horn (agrónomo, ex alumno de la materia). **Presentación:** última clase (08/12).

## Consigna

1. Individual o de a 2.
2. Proponer un **problema del sector agrícola** que pueda resolverse con las herramientas del posgrado (IA).
3. **No hay que resolverlo**, sino plantear posibles soluciones. Puede ser "ideal", sin datos reales.
4. Documento con la propuesta completa en **Google Docs**, compartido con los docentes y subido a un **Google Forms** (nombre, email, link) que pasa Lola a mitad de cursada.
5. Presentación personal de 10–15 min con cámara prendida y PPT (propuesta aprobada previamente por los docentes).

## Recomendaciones (clase 1)

- Arrancar **antes de la mitad de la cursada** (clase 3–4) para aprovechar las rondas de feedback con Martín.
- Se puede empezar con una idea amplia o varios temas candidatos e ir acotando el alcance con el ida y vuelta.
- Coherente con lo aprendido de agro y con lo que sabemos de tecnología. Puede reutilizarse para tesis o un proyecto real.

## Proceso (clase 2)

Según Lola:

1. Escribir la idea en un párrafo, en un archivo de Word.
2. Martín da feedback y se profundiza. Puede haber varias devoluciones (hasta cuatro, según el trabajo).
3. Con la propuesta aprobada, se arma la presentación en PDF para la clase final. Algunos llegaron a mostrar demos de aplicaciones.

Lola va a mandar ejemplos de trabajos finales anteriores en un mail aparte.

## Consejos (clase 3)

- Lola le pidió a Martín los trabajos de la edición anterior que más le llamaron la atención: muy dispares, "uno el opuesto del otro". Los va a mandar.
- Luciano Ciminari Smith (expositor, ex alumno) recomienda hacer como TP algo como su sistema para la técnica del insecto estéril, con un organismo como el INTA:
  - elegir una contraparte que responda rápido: su primer tema, con una empresa de EE. UU., se cayó porque tardaban 15 a 30 días en contestar;
  - controlar la captura de datos (cámara y lente fijas, fondo blanco) simplifica el modelo: una CNN de seis capas superó el 98 %;
  - medir el impacto en números del usuario: 100 horas de trabajo contra 4.

## Formulario y consejos (clase 4)

- Lola armó el **formulario** para cargar los trabajos, con las fechas límite ("las puse muy atrás", pero cuanto antes mejor) y ejemplos de trabajos de exalumnos. Lo iba a mandar el 11/11. Un alumno ya se escribió con Martín, pero la idea es hacerlo prolijo desde el formulario. Martín responde enseguida.
- Santiago Ferrando (expositor):
  - con IA generativa, una solución puntual se prototipa en unas 10 horas: animarse a probar lo que antes era caro;
  - probar en el agro modelos liberados para otra cosa: el de Meta que usó para dibujar rodales "no tenía casos de uso" en forestal;
  - para imágenes conviene entrenar un modelo propio: la generativa "inventa" y no se controla.

## Consejos (clase 5)

- Lola: el formulario lo armó Ariel y quedó con permiso de edición para todos: no tocarlo, solo subir los archivos. Martín contesta rápido. Al cierre pidió ir subiendo ideas y animarse a escribirles a los docentes, Pedro incluido: "todos súper disponibles".
- Sebastián Mazzilli: en una reunión replicó con Claude un modelo de fertilización que alguien quería vender caro. "Antes lo difícil era programar y ahora lo difícil es tener la idea": pensar qué valor agregado no se copia con un prompt.
- Pedro Lafluf (SIMA): con Claude armó un MVP en una semana, cuando antes llevaba 6 meses. Es una oportunidad para probar rápido y una amenaza, porque el cliente lo puede copiar. Lo que no se improvisa es la estructura de la base de datos, la escala y la seguridad.

## Proceso y consejos (clase 6)

- Lola: todavía no hace falta un PowerPoint. El ida y vuelta es por escrito con Martín, que lee lo que se sube al formulario y contesta por mail; la presentación se arma al final ("muchos la hacen unos días antes"). Los ejemplos tienen de 4 a 6 páginas, algunos 8. La materia es flexible: alcanza con una idea funcional y coherente que tenga las dos patas, la tecnología y la agricultura.
- Alejandro Palladino (expositor), para elegir qué desarrollar ("el agro está lleno de soluciones para problemas que no existen"):
  - una pregunta relevante, que sea un punto de dolor real del productor;
  - una respuesta contundente: los collares despegaron cuando midieron la rumia, no solo el movimiento;
  - expectativas alineadas con lo que la tecnología hace de verdad;
  - la tecnología se adapta a la estrategia del productor, no al revés;
  - el valor está en medir → decidir → actuar: medir para contar lo que pasó no sirve. "Lo que importa no es el dato, sino la pregunta."
  - en el campo, el hardware falla por las condiciones: a un alumno las vacas le comieron los cables del prototipo.
- ✎ Para la propuesta de FAMACHA: las cámaras de condición corporal existen hace 10 años y no se adoptaron porque nadie sabe qué hacer con el dato. Conviene que la foto termine en una decisión concreta: desparasitar o no a ese animal.

## Ideas

<!-- Anotar acá ideas que surjan en cada clase, con referencia a la clase -->

- (Clase 1, sugeridas por la docente) Monitoreo de humedad de granos en cosecha/almacenamiento; predicción de materia seca para ajustar carga; aplicación selectiva de insumos; alertas asociadas a medidas de manejo; chatbots con datos robustos para productores sin asesor; integración/interoperabilidad de datos prediales.
- (Clase 1, propias) NDVI/anomalías para zonas de manejo; pronóstico de heladas/estrés térmico; modelos predictivos para feedlots.
- (Clase 2, sugeridas por la docente) Automatizar los laterales de los invernáculos con sensores; detección temprana de enfermedades por visión (manchas); clasificar en el almacenamiento frutos con daño que el ojo no ve; estimar la maduración con sensores de temperatura en lugar de etileno; tecnologías baratas para productores familiares (malezas, lavado con menos agua, riego); herramientas para la transición agroecológica; monitoreo del compostaje.
- (Clase 2, ejercicio) Marketplace para escalonar cosechas (Tomás); app de balcón con diagnóstico por foto y sensores (Gonzalo); trampas con cámara para insectos móviles, como la mosca blanca (Rodrigo); conteo de racimos y detección de botritis (Facundo).
- (Clase 2, propias) Predicción de la vida postcosecha con datos de la cadena de frío; pronóstico de oferta y precios en mercados para decidir cuándo cosechar; modelos livianos en el borde que funcionen sin internet.
- (Clase 3, sugeridas en clase) Recomendar variedades con variables ambientales y pronósticos (tesis con el INTA en durazneros); medir el rojo en la pulpa del durazno; visión en la planta de empaque para detectar fruta enferma antes de exportar; riego automático con sensores de humedad y estaciones meteorológicas; poda selectiva y cosecha mecanizada (Georgina); plataforma de cosecha de manzana autónoma con brazo de 2 GDL y una red que detecte madurez (Gonzalo); separar sexos por visión en otras plagas sin método de separación, como SITIA (Luciano).
- (Clase 3, propias) Alertas de helada según el estadio fenológico y modelos de horas de frío; conteo de flores y frutos para planificar el raleo; detectar larvas de *D. suzukii* dentro de la fruta antes de cerrar un contenedor; contar machos fértiles y estériles en las trampas adhesivas de la TIE; predecir la vida útil en atmósfera controlada; optimizar recorridos de robots de cosecha o poda.
- (Clase 4, casos de Santiago) Diagnóstico de plagas y enfermedades del vivero por visión (severidad por hoja y por video); geolocalizar los plantines y explicar la mortalidad con clima y suelo; aplicaciones puntuales con IA generativa para planificar y controlar operaciones; volumen de madera apilada con el celular (deep learning + LiDAR); detectar rajaduras y corteza; optimizar rutas de extracción; inventario con drones LiDAR; detección temprana de incendios por satélite; agentes que validan reportes y alertan por WhatsApp o Telegram; aplicaciones sobre el SDK de los drones.
- (Clase 4, propias) Predecir la reposición de plantines con clima, suelo y la ubicación de cada planta; reentrenar la clasificación de una plaga nueva con 30–50 imágenes en la misma trampa; SAM sobre Sentinel-2 o vuelos de dron para delimitar rodales y áreas quemadas; detectar caídas de rendimiento por operador en los reportes HPR; comparar un modelo propio contra uno generativo en la misma tarea con imágenes.
- (Clase 5, casos de la clase) Aplicación selectiva de herbicidas con visión, que distinga la maleza y no solo verde/no verde, a velocidad de trabajo (Mazzilli); estimar el rendimiento con NDVI desde los 60 días de la siembra, como el modelo de SIMA con NASA Harvest; semáforo de condiciones de aplicación cruzando las órdenes con las estaciones meteorológicas (el MVP de Pedro); detectar silobolsas por satélite como garantía de créditos; alertas zonales cuando un vecino marca una plaga peligrosa; la temperatura satelital como predictor de enfermedades, que "nunca se transformó en un predictor".
- (Clase 5, propias) Normalizar los insumos que cargan los productores contra el registro oficial (principio activo, concentración); estimar el rendimiento por zona tomando solo lo sembrado y usar el radar Sentinel-1 cuando hay nubes; clasificar cultivos de primera, de segunda y de servicio con series satelitales; modelar la dispersión de la chicharrita y las royas con los monitoreos de la región; indicadores de degradación del suelo (pH, cationes, balance de nutrientes) para acreditar un manejo sostenible.
- (Clase 6, casos de la clase) Alertas de enfermedad con collares (menos de 400 minutos de rumia al día 3–4 posparto → hipocalcemia subclínica); pesaje con dos cámaras para la curva de engorde en feedlot (Emmanuel, con Bioter); predicción del consumo de materia seca a 7 días con los datos del mixer (Facundo, Feed Manager); integrar los 4 o 5 programas del tambo con un LLM para preguntar en lenguaje natural; consumo individual por reconocimiento facial en el comedero; reglas para las puertas apartadoras.
- (Clase 6, propias) Anomalías en las series de rumia y actividad contra la línea de base de cada vaca; clasificar qué enfermedad es combinando el collar, la producción y la conductividad eléctrica del robot; visión para el bienestar (perching, barro, espera en el corral); balance entre la oferta de pasto (drones, NDVI) y la demanda del rodeo para decidir suplementos y reservas.
