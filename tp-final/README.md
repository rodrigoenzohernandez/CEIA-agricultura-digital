# Trabajo final integrador

**Mentor:** Martín Horn (agrónomo, ex alumno de la materia). **Presentación:** última clase (08/12).

## Consigna

1. Individual o de a 2.
2. Proponer un **problema del sector agrícola** que pueda resolverse con las herramientas del posgrado (IA).
3. **No hay que resolverlo**, sino plantear posibles soluciones. Puede ser "ideal", sin datos reales.
4. Documento con la propuesta completa en **Google Docs**, compartido con los docentes y subido a un **Google Forms** (nombre, email, link) que pasa Lola a mitad de cursada.
5. Presentación personal de 10–15 min con cámara prendida y PPT (propuesta aprobada previamente por los docentes).

## Entrega

[Formulario de entrega](https://docs.google.com/forms/d/e/1FAIpQLSfVQYLUpnSgb1hpRW4iRzs5MJ5nQLtqq4tazklHzhDf6xPdMw/viewform). Pide iniciar sesión con Google y registra el nombre, el email y la foto de la cuenta.

| Qué | Plazo | Archivo |
|---|---|---|
| Primera versión de la propuesta | **martes 24/11** (máximo plazo) | `TF-<APELLIDO>-<NRO DE VERSIÓN>.docx` |
| Versión final de la propuesta | martes 01/12 | ídem, con el número de versión siguiente |
| Presentación final aprobada | viernes 04/12 | `PRESENTACIÓN-<APELLIDO>-<NRO DE VERSIÓN>.pdf` |

- Cada archivo, hasta 10 MB. Si la propuesta recibe comentarios, se vuelve a completar el mismo formulario con la versión nueva.
- Campos: email; integrante 1 (nombre y apellido, email, institución o empresa); integrante 2, opcional; título del trabajo final.
- Se sube el **.docx**, no un link a Google Docs como se dijo en la clase 1.
- La exposición es en la última clase (08/12).

## Mi propuesta

**Desparasitación selectiva de ovejas y cabras con visión por computadora:** adaptar y validar en Argentina las herramientas que ya estiman el grado FAMACHA© con fotos de celular (StopVerme, SheepEye) y completarlas donde no alcanzan.

| Versión | Fecha | Archivo |
|---|---|---|
| 1 | 24/11 | [TF-HERNANDEZ-1.docx](TF-HERNANDEZ-1.docx) |
| 2 | 27/11, no se subió (la reemplaza la 3) | [TF-HERNANDEZ-2.docx](TF-HERNANDEZ-2.docx) ([PDF](TF-HERNANDEZ-2.pdf)) |
| 3 | 01/12, falta subirla (plazo 01/12) | [TF-HERNANDEZ-3.docx](TF-HERNANDEZ-3.docx) ([PDF](TF-HERNANDEZ-3.pdf)) |
| Presentación 1 | 01/12, falta subirla (plazo 04/12, después de que aprueben la propuesta; se expone el 08/12) | [PRESENTACIÓN-HERNANDEZ-1.pdf](PRESENTACIÓN-HERNANDEZ-1.pdf): 16 slides, armadas con [presentacion/presentacion.html](presentacion/presentacion.html); [guion con tiempos](presentacion/guion.md) |

- **Caso piloto:** Granja Don Mario (Ministro Rivadavia, Almirante Brown), granja educativa con ovejas, cabras y otras especies. Se habló con uno de los dueños, pero no hay confirmación formal y la entrevista no se hizo. Desde la versión 3, formalizar el acuerdo es el primer objetivo específico y el primer paso del relevamiento. La granja tiene que cumplir tres requisitos: *Haemonchus* confirmado como parásito principal, revisiones quincenales con extracciones de sangre y consentimiento por escrito. Si no se confirma, el piloto pasa a otra granja (una escuela agraria con majada o un productor de la zona); si la majada es chica, se suma una segunda.
- **Versión 3, otros cambios:** el comité de ética para el uso de animales en la prueba en la granja, y el 82 % que le atribuye a StopVerme una nota de prensa de septiembre de 2026, sin aclarar la métrica ni la referencia, junto al 72 % de sensibilidad en campo.
- **Antecedentes clave:** StopVerme (Embrapa y UFC: se usa en Brasil, pero no está en Google Play de Argentina), Siddique et al. 2025 (cabras, 97,8 % con fotos separadas al azar) y Freitas et al. 2023–2025 (ovejas, generaliza mal a granjas nuevas). No se encontró nada validado en Argentina. Hay datasets públicos de fotos, pero sin hematocrito ni origen declarado.
- **Devolución de Martín a la versión 1** y cómo la toma la versión 2:
  - *Estado del arte:* StopVerme y SheepEye ya existen, y que no estén en Argentina no justifica empezar de cero. → El objetivo pasa a ser adaptarlas y validarlas acá: fila "Esta propuesta" en la Tabla 2 con lo que resuelve, y sección 3.2 con qué se reutiliza de cada desarrollo y un plan alternativo si los autores no comparten modelos ni datos.
  - *Protocolo de captura:* colores de la tarjeta que no dependan de la impresora, el material ni el desgaste, y descarte automático de fotos borrosas, sobreexpuestas o sin la conjuntiva. → Tarjetas impresas por lotes, medidas con espectrofotómetro y con los valores y un número de serie en un QR. Como no se puede asumir que la cuiden, la app verifica la tarjeta en cada foto (antigüedad, testigo de luz que se decolora con el sol, coherencia entre parches y daños visibles) y pide cambiarla; los umbrales salen de una prueba de envejecimiento. Además, control de calidad de cada foto (foco, exposición, reflejos, tarjeta y conjuntiva visibles).
  - *Viabilidad:* estimar el ahorro de antiparasitarios, los costos y el tiempo de trabajo. → Sección 4: conviene cuando el precio de 1,6 a 2,3 dosis por animal y temporada supera el costo de unos 13 minutos de revisión.
- **También se sumó** lo pendiente de la revisión: grado 3 según la categoría y la condición corporal, HPG, coprocultivo y test de reducción del conteo de huevos, temporada de riesgo (noviembre a abril, según el INTA), bienestar animal, cronograma de 12 meses y meta de sensibilidad ≥ 90 % contra hematocrito ≤ 19 %, con intervalos de confianza.
- **Supuestos a confirmar:** 4 desparasitaciones por temporada (en la entrevista) y 1 minuto por animal y revisión (en la prueba piloto).
- **Alternativas evaluadas:** guardia nocturna contra perros y zorros (la siguiente si la granja tuvo ataques) y vigilancia de gripe aviar en la laguna. Descartadas: cámara de tiempo al sol (los animales buscan la sombra solos y el pronóstico de ITH ya es gratis) y conteo por cámara (en una granja chica alcanza un registro; desde 2026 bovinos y ciervos llevan caravana electrónica).

## Ejemplos de trabajos finales (edición 2024)

Los pasó la cátedra (el formulario también los enlaza). Están en `tp-final/ejemplos/`, solo en local: son trabajos de exalumnos y el repo es público.

| Carpeta | Trabajo | Propuesta | Presentación | Qué tiene |
|---|---|---|---|---|
| `malezas-deep-learning` | Control de malezas con IA | 3 págs | 9 slides | Lo mínimo: introducción, objetivo general, objetivos específicos y conclusión. |
| `pso-distribucion-cultivos` | Distribución de cultivos con *particle swarm optimization* | 4 págs | 10 slides | Suma metodología y resultados esperados. De a dos. |
| `iot-resina` | Sistema IoT para extraer resina | 4 págs | 16 slides | Suma requerimientos y especificaciones técnicas. |
| `tomate-vision` | Enfermedades en hojas de tomate con una CNN | 5 págs | 16 slides | Dataset de Kaggle (3.500 imágenes), meta de precisión (> 98 %) y referencias. De a dos. |
| `vacas-calidad-leche` | Comportamiento de las vacas para predecir la calidad de la leche | 5 págs | 13 págs (PDF) | Objetivos por etapa: cliente, entorno, diseño, validación y documentación. |
| `laboratorios-rurales-inteligentes` | Laboratorios rurales inteligentes | 13 págs | 12 págs (PDF) | En LaTeX, con índice, citas y metodologías detalladas. |
| `suelo-drones-hiperespectrales` | Estado del suelo con drones hiperespectrales | 14 págs (informe) | 14 slides | Más ensayo que propuesta: problemas del suelo por sistema y tipos de datos (sensores, satélites, drones). |

✎ **Esqueleto común:** título e integrantes → introducción (el problema y su contexto) → objetivo general → objetivos específicos → metodología (pasos) → resultados esperados → conclusión → referencias (opcional). La mayoría ocupa de 3 a 5 páginas y plantea la solución, sin resolverla.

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

## Proceso y consejos (clase 7)

- Estado de los TP: Gabriel mandó la versión 2 ("supongo que la final, por la fecha") y estaba terminando la presentación. Martín le hizo cuatro correcciones puntuales y se notó que investigó por fuera del informe: le nombró cosas que Gabriel había leído y no había puesto. Lucas tuvo la devolución el mismo día que entregó y, después de esta clase, mandaba el informe y la presentación; Tomás, igual.
- Lola: Martín es "reserio" y lo que no sabe lo investiga para dar una devolución completa. Ariel lo eligió porque se parece a él.
- No hubo novedades de formato ni de plazos. Cierre de Lola: "nos vemos el martes que viene para cerrar con la presentación de ustedes" (08/12).
- Fiorella y Martín Palacios dejaron su mail en las presentaciones, que Lola va a mandar. Docentes y expositores siguen disponibles después de la materia.
- Fiorella: "lo bueno, si simple, dos veces bueno": las tecnologías de proceso, baratas y fáciles de explicar, son las que se adoptan. Y el 40 % de los parajes rurales no tiene internet: lo que se proponga va a servir en algunos lugares y en otros no.
- Martín Palacios (Baqueano): en la manga las manos están ocupadas, así que el registro tiene que ser de un botón o por voz. El mayor beneficio no es la velocidad, sino no pasar en limpio y tener el dato a mano para decidir.
- ✎ Para la propuesta de FAMACHA:
  - los antiparasitarios también tienen tiempo de espera: la app puede registrar cada desparasitación y avisar si el animal todavía no puede ir a faena o si no se puede usar su leche, como el control de garrapaticidas que lanza Baqueano;
  - que funcione sin conexión, con una base local que se sincronice después, como la de Baqueano;
  - FAMACHA es una tecnología de proceso, como el destete temporario: barata, fácil de explicar y con un resultado seguro;
  - la revisión se hace con el animal sujeto y las manos ocupadas: pocos toques, y la voz para registrar el grado.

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
- (Clase 7, casos de la clase) Un alambrado virtual más barato, "que todo el mundo lo use" (el pedido de Fiorella a la edición anterior; hoy hay collares en prueba en INIA La Estanzuela); registros por audio de WhatsApp con IA para productores chicos (FieldData); trazabilidad hasta la góndola con los indicadores ambientales del campo; seguimiento forrajero satelital (NDVI → tasa de crecimiento) para ajustar la carga; asistente en la manga con alertas por criterio, resúmenes por toro y registro por voz (Baqueano); control de los tiempos de espera de los garrapaticidas; bienestar de cerdos por reconocimiento facial (la app inglesa que recordó Lola).
- (Clase 7, propias) Pronosticar el balance forrajero por categoría para decidir cuánto vender en otoño o cuánto suplementar; predecir qué vacas van a fallar en el entore o responden mejor al destete temporario; visión en el tubo (condición corporal, bicheras, peso estimado, lectura de la caravana visual) mientras el bastón identifica al animal; detectar machucamientos en la canal y rastrear el embarque con la caravana; anomalías en la ganancia diaria entre pesadas; pasar audios a registros estructurados con un LLM; bioacústica de aves como indicador de biodiversidad; intensidad de metano por kilo de carne de cada establecimiento.
