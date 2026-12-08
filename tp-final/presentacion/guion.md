# Guion de la presentación final

Exposición del 08/12, con la cámara prendida: de 10 a 15 minutos. Slides: [PRESENTACIÓN-HERNANDEZ-1.pdf](../PRESENTACIÓN-HERNANDEZ-1.pdf). Las indicaciones entre corchetes son para quien expone; el resto se dice con palabras propias, no hace falta leerlo.

| Slide | Tema | Tiempo | Acumulado |
|---|---|---|---|
| 1 | Portada | 0:25 | 0:25 |
| 2 | El problema | 1:10 | 1:35 |
| 3 | FAMACHA© | 1:00 | 2:35 |
| 4 | Límites de la lectura a ojo | 0:45 | 3:20 |
| 5 | Lo que ya existe | 1:10 | 4:30 |
| 6 | Objetivo: no empezar de cero | 1:05 | 5:35 |
| 7 | Tarjeta de color | 1:00 | 6:35 |
| 8 | Verificación de la tarjeta y de la foto | 0:45 | 7:20 |
| 9 | Modelo | 1:00 | 8:20 |
| 10 | Decisión | 1:05 | 9:25 |
| 11 | Evaluación y meta | 1:10 | 10:35 |
| 12 | Viabilidad | 0:50 | 11:25 |
| 13 | Cronograma | 0:35 | 12:00 |
| 14 | Granja piloto | 0:45 | 12:45 |
| 15 | Conclusión | 0:35 | 13:20 |
| 16 | Referencias | — | solo si las piden |

El guion tiene unas 1.750 palabras: a un ritmo tranquilo (130 por minuto) dura 13:20 y deja más de un minuto y medio de margen. **Si hay que bajar a unos 11 minutos:** en las slides 4 y 8, decir solo la idea central (20 segundos cada una); en la 5, comentar solo Siddique y StopVerme; en la 12, solo la regla y la tabla, y en la 13, solo el punto crítico de noviembre.

## 1 · Portada (0:25)

- Buenas noches. Soy Rodrigo Hernández y les voy a presentar mi trabajo final: desparasitación selectiva de ovejas y cabras con visión por computadora.
- La idea, en una frase: que una foto del ojo tomada con el celular termine en una decisión concreta, desparasitar o no a ese animal.

## 2 · El problema (1:10)

**Idea:** *Haemonchus* causa anemia, y las drogas que lo controlan pierden eficacia.

- Los nematodes gastrointestinales son el principal problema sanitario de ovejas y cabras. En el centro y el norte del país predomina *Haemonchus contortus*, un gusano que se alimenta de sangre en el abomaso: causa anemia, pérdida de peso y, en los casos graves, la muerte.
- Durante décadas se desparasitó a toda la majada por calendario, y eso seleccionó parásitos resistentes. *[Señalar los números.]* Un ejemplo argentino: derquantel con abamectina supera el 99 % de eficacia en adultos, pero en corderos de una majada resistente queda entre 79 y 86 %, y en esa majada la moxidectina no llega al 30 %.
- *[Señalar el panel de la derecha.]* La alternativa es el tratamiento selectivo: tratar solo a los que lo necesitan. Los parásitos de los animales sin tratar forman un refugio de parásitos sensibles que diluye la resistencia, así que se usan menos drogas y siguen sirviendo por más tiempo.
- Para pasar: el problema, entonces, es decidir a quién tratar. Para eso existe FAMACHA©.

## 3 · FAMACHA© (1:00)

**Idea:** el color de la conjuntiva estima la anemia de cada animal.

- *[Señalar las fotos.]* Se baja el párpado inferior y se compara el color de la conjuntiva con una tarjeta de cinco colores: del rojo, grado 1, sin anemia, al blanco, grado 5, anemia grave. Cada grado corresponde a un rango de hematocrito, que es la medida objetiva de la anemia.
- En los extremos la decisión es simple: el 1 y el 2 no se tratan, el 4 y el 5 sí. El 3 depende del animal: se trata si es una cría, una hembra preñada o en lactancia, o si tiene mala condición corporal.
- Está validado en ovejas y cabras de Estados Unidos y, en la Argentina, en 575 cabras lecheras del noroeste.
- Un límite importante: mide anemia, así que solo sirve donde *Haemonchus* es el parásito principal.

## 4 · Límites de la lectura a ojo (0:45)

**Idea:** a ojo es subjetivo y obliga a elegir entre tratar de más o dejar anémicos sin tratar.

- Primero, es subjetivo: depende de quién mira.
- Segundo, el resultado depende del grado a partir del cual se trata. *[Señalar las barras.]* En cabras del noroeste, tratar desde el grado 3 detectó a todos los anémicos, pero con una especificidad del 13 %: se trató a casi todos los sanos. Tratar solo el 4 y el 5 cuidó a los sanos, pero dejó sin tratar a casi uno de cada cuatro anémicos.
- Una medición objetiva del color podría mejorar ese equilibrio, y eso es lo que intentan las apps que ya existen.

## 5 · Lo que ya existe (1:10)

**Idea:** ya hay apps que estiman FAMACHA© con el celular, pero ninguna está validada en la Argentina.

- No voy a leer la tabla; quiero marcar el límite de cada trabajo. *[Señalar la columna "Límite".]*
- Freitas, en Brasil: probado en una granja que el modelo no había visto, detectó como mucho el 44 % de los grados 4 y ningún grado 5. Generaliza mal.
- SheepEye, del mismo grupo: recorta la conjuntiva y clasifica, pero solo dice anémica o no, y necesita internet.
- Siddique, en Estados Unidos y con cabras: 97,8 % de exactitud, pero con una sola granja, un solo celular y las fotos separadas al azar, así que el resultado es optimista.
- StopVerme, de Embrapa, es la que más avanzó y ya se usa en Brasil. En campo detectó el 72 % de las ovejas anémicas, falla sobre todo en los grados graves y no está disponible en la Argentina.
- *[Señalar la última fila.]* Esta propuesta busca el grado de 1 a 5 y la decisión, validados contra el hematocrito, por granja y por celular, en ovejas y cabras, y sin internet.

## 6 · Objetivo: no empezar de cero (1:05)

**Idea:** adaptar y validar lo que ya existe, y completarlo donde no alcanza.

- Fue una de las devoluciones de Martín a la primera versión: que StopVerme y SheepEye no estén en la Argentina no justifica empezar de cero.
- Entonces, el objetivo es adaptar y validar acá las herramientas que ya existen, y completarlas donde no alcanzan, para recomendar a qué ovejas y cabras desparasitar.
- *[Señalar la izquierda.]* Se reutiliza: de StopVerme, el protocolo y, si Embrapa acepta, la app, para validarla sin cambios; de SheepEye, la arquitectura y los pesos; de Siddique, 4.700 fotos de cabras con el grado corregido por hematocrito, y de Freitas, la evaluación que deja una granja afuera.
- *[Señalar la derecha.]* Se agrega lo que ninguna cubre: validación con hematocrito en la Argentina, cabras, los cinco grados, una tarjeta de color que la app verifica y control de calidad de cada foto.
- Y si los autores no comparten nada, el plan alternativo es entrenar con datos públicos y fotos locales, con las mismas arquitecturas.

## 7 · Tarjeta de color (1:00)

**Idea:** una tarjeta calibrada junto al ojo corrige las diferencias de luz y de celular.

- El color de una foto cambia con el sol, las nubes y el celular. Por eso, en cada foto va esta tarjeta al lado del ojo. *[Señalar la figura.]* Tiene grises para el balance de blancos, rojos y rosados que cubren el rango de la conjuntiva, una regla para la distancia y un QR.
- Martín también pidió que los colores no dependan de la impresora. Por eso se imprimen por lotes en plástico mate, cada lote se mide con un espectrofotómetro y esos valores medidos van en el QR: la app los lee en cada foto.
- La foto la toman tres personas, o dos con un soporte, con luz natural y sin flash: los dos ojos, de tres a cinco fotos por ojo, con la caravana del animal.
- No reemplaza a la tarjeta FAMACHA©: solo calibra el color.

## 8 · Verificación de la tarjeta y de la foto (0:45)

**Idea:** nada asegura que la tarjeta se cuide en el campo, así que la app la verifica en cada foto.

- Hace cuatro comprobaciones: la antigüedad, porque el QR identifica cada tarjeta y a los 12 meses pide cambiarla; un testigo de luz que se decolora con el sol antes que el resto; la coherencia entre parches, y los daños visibles.
- La foto también pasa un control de calidad: nítida, bien expuesta, sin reflejos y con la tarjeta y la conjuntiva a la vista.
- Si algo falla, la app rechaza la foto y dice qué hacer: repetirla, limpiar la tarjeta o cambiarla. Los umbrales salen de dejar tarjetas al sol durante la temporada y medirlas cada semana.

## 9 · Modelo (1:00)

**Idea:** de la foto al grado, partiendo de modelos que ya existen.

- *[Recorrer el flujo de izquierda a derecha.]* La foto pasa el control de calidad, una U-Net, la de SheepEye, recorta la conjuntiva, se corrige el color con los valores de la tarjeta y un clasificador estima el grado.
- Para el grado, primero pruebo los modelos existentes sin tocarlos: es la validación externa, cuánto rinden con fotos argentinas. Después vienen la transferencia de aprendizaje con fotos locales o, si no consigo ningún modelo, redes livianas como MobileNet.
- Los grados se tratan como ordenados: confundir un 4 con un 5 es menos grave que confundirlo con un 1. Y hay una línea de base con rasgos de color simples, para medir cuánto aporta la red.
- Todo corre en el celular con TensorFlow Lite, para que funcione aunque no haya señal en el corral.

## 10 · Decisión (1:05)

**Idea:** la foto termina en una decisión: desparasitar o no a ese animal.

- Es el punto que más me importa. Alejandro Palladino lo dijo en la clase de lechería: el valor está en medir, decidir y actuar; medir para contar lo que pasó no sirve. Por eso la app no devuelve solo un grado.
- Medir: fotos de los dos ojos; cada ojo se resume con la mediana de sus fotos y decide el peor.
- *[Señalar la columna del medio.]* Decidir: con grado 4 o 5, tratar. Con 3, depende, y la app pregunta la categoría y la condición corporal. Con 1 o 2, no tratar, salvo diarrea o mala condición. Y si más del 10 % de la majada está en 4 y 5, se trata a todos los de grado 3.
- Actuar: queda registrado por animal y la app avisa cuándo volver a revisar, cada dos semanas en la temporada de riesgo, de noviembre a abril.
- La droga y la dosis las sigue decidiendo el veterinario.

## 11 · Evaluación y meta (1:10)

**Idea:** la meta es detectar al menos el 90 % de los animales anémicos.

- La referencia es el hematocrito: en algunas sesiones el veterinario extrae sangre y además registra su grado FAMACHA© a ojo, para comparar.
- La evaluación separa por animal, por granja y por celular, porque un modelo que solo anda en la granja y el celular con que se entrenó no sirve.
- La meta es una sensibilidad de al menos el 90 %, sin perder especificidad frente a tratar el 4 y el 5 a ojo. Como referencia, StopVerme logró en campo un 72 %.
- *[Señalar el gráfico.]* ¿Cuántos anémicos hacen falta? Con 10, detectar 9 da un intervalo de confianza de 55 a casi 100 %: dice muy poco. Con 30, detectar 27 lo achica a 73,5–97,9 %. Por eso busco al menos 30 anémicos en la temporada.
- En la granja, la app funciona en modo sombra: decide el veterinario y la app solo registra lo que habría recomendado, así ningún animal queda sin tratar por un error de la app.

## 12 · Viabilidad (0:50)

**Idea:** conviene cuando 1,6 a 2,3 dosis por animal valen más que 13 minutos de revisión.

- Con FAMACHA© a ojo, en Sudáfrica y en San Luis se redujeron los tratamientos entre un 41 y un 58 %. Si una granja desparasita 4 veces por temporada, eso es ahorrar entre 1,6 y 2,3 dosis por animal.
- Del otro lado está el trabajo: 13 revisiones en la temporada, a un minuto por animal, son 13 minutos.
- *[Señalar la tabla.]* La relación no depende del tamaño de la majada: con 100 animales son de 164 a 232 dosis contra unas 22 horas de revisión.
- Los supuestos se confirman en la entrevista y en la prueba piloto. Y quedan afuera dos beneficios difíciles de valorar: los animales que no se pierden por anemia y las drogas que siguen funcionando.

## 13 · Cronograma (0:35)

**Idea:** doce meses, con la captura de fotos en la temporada de riesgo.

- Agosto y septiembre: confirmar la granja, el diagnóstico y los acuerdos con los autores. Septiembre y octubre: probar los modelos existentes, las tarjetas y la app de captura.
- De noviembre a abril, en la temporada de riesgo, las fotos con hematocrito y la prueba en modo sombra. Desde febrero, el ajuste del modelo, y al final, el análisis económico con datos reales y la documentación.
- El punto crítico: si la granja no se confirma, hay que conseguir otra antes de noviembre.

## 14 · Granja piloto (0:45)

**Idea:** se propone la Granja Don Mario, todavía sin confirmación formal.

- Es una granja educativa en Ministro Rivadavia, Almirante Brown, que conozco desde chico. Tiene ovejas y cabras, además de vacas, cerdos, aves y ciervos.
- Hablé con uno de los dueños, pero falta el acuerdo por escrito: es el primer paso.
- *[Señalar los requisitos.]* Tiene que cumplir tres requisitos: que el diagnóstico confirme a *Haemonchus* como parásito principal, que acepte revisiones cada dos semanas con extracciones de sangre y que los dueños den su consentimiento por escrito.
- Si no se da, el piloto pasa a una escuela agraria o a un productor de la zona. Y como es una granja educativa, probablemente con pocos animales, sirve sobre todo para validar.

## 15 · Conclusión (0:35)

- Para cerrar: el tratamiento selectivo frena la resistencia y FAMACHA© es la forma más práctica de aplicarlo. Ya hay apps que lo automatizan, pero no están validadas acá.
- La propuesta no empieza de cero: las reutiliza, las valida con hematocrito y las completa con una tarjeta calibrada y control de calidad.
- Y el resultado no es un dato, sino una decisión por animal: desparasitarlo o no, y cuándo volver a revisarlo.
- Muchas gracias; quedo atento a sus preguntas.

## Preguntas probables

- **¿Por qué no desparasitar a todos, si la granja es chica?** La eficacia de las drogas cambia de un establecimiento a otro y conviene conservarla en cada uno; un animal susceptible puede empeorar rápido, por eso se revisa cada dos semanas; los animales en los grados 3 a 5 eliminan unas cinco veces más huevos, así que tratarlos a ellos limpia más el pasto, y se gasta menos en drogas.
- **¿Y si los autores no comparten sus modelos ni sus datos?** Plan alternativo: entrenar con los conjuntos públicos y las fotos locales, con las mismas arquitecturas publicadas. Los públicos sirven para el recorte, pero no tienen hematocrito, así que la evaluación es siempre contra el hematocrito local.
- **¿Cómo se juntan 30 anémicos en una granja chica?** Sumando las sesiones de toda la temporada y, si hace falta, una segunda granja o datos externos con hematocrito.
- **¿Qué pasa si toda la tarjeta se pone amarilla?** Ninguna comprobación sola lo detecta, porque la corrección lo confundiría con una luz más cálida. Lo cubren el testigo de luz, la antigüedad y el veterinario, que fotografía la tarjeta junto a una del mismo lote guardada a oscuras.
- **¿Sirve para vacas?** No: FAMACHA© está validado en ovinos, caprinos y camélidos sudamericanos, no en bovinos, ciervos ni cerdos, y solo donde *Haemonchus* es el parásito principal. En la Patagonia, por ejemplo, aporta poco.
- **¿Cuánto le cuesta al productor?** El celular, que suele tener; la tarjeta, cada 12 meses, y la capacitación en FAMACHA©. La app es gratuita, y el hematocrito y los análisis los paga el proyecto, solo durante la validación. El costo principal es el tiempo: unos 13 minutos por animal y temporada.
- **¿Reemplaza al veterinario?** No. La droga y la dosis siguen siendo decisiones profesionales, y en la prueba la app trabaja en modo sombra.
