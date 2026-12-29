# MISC2-EL

Metodología para la implantación de servicios compartidos de ciberseguridad en entidades locales, basada en modelos de madurez y gobernanza.

Este repositorio acompaña al Trabajo Fin de Máster *«Estrategia para la implantación de servicios compartidos de ciberseguridad para entidades locales basada en modelos de madurez y gobernanza»* (Máster Universitario en Ciberseguridad, UNIR), de Òscar Barrufet Gallart.

## Contenido

| Carpeta | Qué contiene | Fase | En el TFM |
|---|---|---|---|
| [`cuestionario/`](cuestionario/) | Aplicación web del cuestionario de diagnóstico de madurez | Fase 1 (Diagnóstico) | Anexo A |
| [`matriz/`](matriz/) | Aplicación web de la matriz de complementariedad | Fase 2 (Asignación) | Apartado 5.4 y Anexo D |
| [`videos/`](videos/) | Vídeo de resumen de la metodología, en castellano y en catalán | — | Anexo G |

Las dos aplicaciones se usan una detrás de otra: la entidad local responde el cuestionario, la entidad supramunicipal valida las respuestas y descarga el diagnóstico, y con ese fichero la aplicación de la matriz calcula qué servicios necesita la entidad, quién los presta y quién los opera.

## Cuestionario de diagnóstico (fase 1)

**Abrir la aplicación:** https://barrutrade.github.io/misc2-el/cuestionario/

Es una página HTML autocontenida: no necesita servidor, instalación ni conexión externa, y también funciona descargando `cuestionario/index.html` y abriéndolo en el navegador.

- 35 preguntas de madurez, agrupadas por las seis funciones de NIST CSF 2.0, y 6 preguntas de capacidad.
- Cada pregunta indica su subcategoría CSF, su salvaguarda de los CIS Controls (marca IG1), la medida del ENS a título informativo y el servicio del catálogo que la mejora.
- El resultado se calcula con las reglas D1 a D4 del TFM (apartado 5.3 y Anexo D). Las reglas están agrupadas y comentadas en el código, en el bloque «Reglas del diagnóstico».
- El resultado muestra también el índice de avance hacia el objetivo, de 0 a 10: 10 × (preguntas en el nivel objetivo ÷ 35) (apartado 5.7). Es el punto de partida del seguimiento anual; no sustituye el nivel de cada función.
- El nivel objetivo es, por defecto, el mínimo que fija la categoría ENS (regla D2). En la reevaluación anual, la entidad carga el fichero del año anterior y, si ya ha alcanzado su objetivo, puede fijar uno superior (regla C1); el selector nunca permite uno inferior.
- Viene precargada con el municipio tipo (la EL-03 del escenario del capítulo 6); sus resultados coinciden con los publicados en el TFM.
- Una vez validadas las respuestas, el botón «Descargar respuestas» genera el fichero JSON que usa la aplicación de la matriz.

## Matriz de complementariedad (fase 2)

**Abrir la aplicación:** https://barrutrade.github.io/misc2-el/matriz/

También es una página HTML autocontenida, que funciona descargando `matriz/index.html` y abriéndolo en el navegador. La usa la entidad supramunicipal.

1. **Oferta de servicios en el territorio.** Se indica una sola vez qué servicios del catálogo presta ya la entidad supramunicipal, cuáles ofrece el COCS-EELL y cuáles ofrece la agencia o CERT autonómico. La oferta se puede descargar y volver a cargar.
2. **Diagnóstico validado.** Se carga el fichero descargado del cuestionario. Si no está completamente validado, la aplicación avisa de que la matriz es provisional.
3. **Matriz.** Muestra la matriz de complementariedad como en las Figuras 9 y 14 del TFM: una fila por servicio y una columna por actor (entidad supramunicipal, COCS-EELL, agencia autonómica o CCN-CERT y entidad local), con el papel de cada uno (presta u opera, dirige, colabora o apoya, alternativa). Bajo cada servicio indica las brechas que cubre, su prioridad y su lugar en el despliegue. Aparte muestra la base común que reciben todas las entidades y, debajo, el detalle de la asignación. Se puede descargar en CSV (Excel) o imprimir en PDF.

- El cálculo aplica las reglas A1 a A5 del TFM (apartado 5.4 y Anexo D) y el lugar de cada servicio en el despliegue: etapas y campañas de la lista común (reglas P1 a P3). Las reglas están agrupadas y comentadas en el código, en el bloque `core`, separado de la interfaz.
- El prestador se decide con la oferta vigente en el territorio, no con los prestadores posibles del catálogo. En los servicios exclusivos hay un solo prestador (por orden: entidad supramunicipal, COCS-EELL, agencia); los acumulables (concienciación, avisos, gestión de incidentes y análisis de vulnerabilidades) los prestan todos los que los ofrecen.
- La organización territorial de cada servicio (regla P5) no se calcula aquí: depende del territorio y de la capacidad de cada prestador, y forma parte del calendario.
- Viene precargada con el municipio tipo y con la oferta de la Diputación Tipo del capítulo 6. Aplicada a las ocho entidades del escenario, produce las mismas 84 asignaciones que el cálculo publicado en el TFM.

## Privacidad

Las dos aplicaciones funcionan solo en el navegador de quien las usa: las respuestas, el diagnóstico y la oferta no se envían a ningún sitio. El cuestionario guarda las respuestas en el propio navegador (`localStorage`), y la matriz solo guarda la oferta. Para pasar datos a otro equipo se usan los ficheros JSON de descarga y carga.

## Versiones

| Aplicación | Versión | Fecha | Cambios |
|---|---|---|---|
| Cuestionario | 0.5 | 16/12/2026 | Las preguntas de madurez sin responder cuentan como 0 (guía del Anexo B); la importación comprueba el rango de cada respuesta; remisiones actualizadas a la numeración del TFM. |
| Cuestionario | 0.6 | 24/12/2026 | Texto de presentación: el ejemplo precargado es «un municipio tipo de 1.200 habitantes». |
| Cuestionario | 0.7 | 27/12/2026 | El resultado muestra el índice de avance hacia el objetivo (de 0 a 10, apartado 5.7) bajo el número de brechas; el perfil A dice que opera el prestador. |
| Cuestionario | 0.8 | 27/12/2026 | Selector «Nivel objetivo»: por defecto, el mínimo de la categoría ENS; la entidad puede fijar uno superior en la reevaluación (regla C1), nunca inferior. Ayuda de la pregunta C6: con sistemas de categorías distintas, la más alta. |
| Cuestionario | 0.9 | 28/12/2026 | Tramos de población alineados con la Ley 7/1985 (menos de 20.000 habitantes; de 20.000 a 50.000). |
| Cuestionario | 0.10 | 28/12/2026 | Salvaguardas CIS revisadas: GV5 → 15.4, ID4 → 7.6 y RS1 → 17.4 (fuera de IG1); desempate final de D3 por el orden de las preguntas; nivel 1 de RC2 precisado. |
| Matriz | 0.1 | 20/12/2026 | Primera versión: oferta del territorio, carga del diagnóstico validado, matriz con las reglas A1 a A5 y exportación en CSV. |
| Matriz | 0.2 | 21/12/2026 | Matriz en cuadrícula por actor, como la Figura 8 del TFM, con el detalle de la asignación debajo; impresión en A4 apaisado; el CSV incluye el papel de cada actor. |
| Matriz | 0.3 | 22/12/2026 | La agencia o CERT autonómico entra en la oferta del territorio como tercer prestador; servicios exclusivos y acumulables; la certificación del ENS (categoría media o alta) la hace la agencia. |
| Matriz | 0.4 | 23/12/2026 | El momento de despliegue de cada servicio pasa de paquetes a una lista común por criticidad: cada servicio es una campaña que llega por lotes a las entidades que tienen la brecha. |
| Matriz | 0.5 | 26/12/2026 | Sin lotes: cada servicio llega a las entidades que tienen la brecha, organizado por agrupaciones territoriales (regla P5); la regla A1 ya no habla de orden; la columna «Cuándo» pasa a «Despliegue». |
| Matriz | 0.6 | 27/12/2026 | La regla A4 explica quién opera: el prestador, salvo que la entidad tenga personal TIC propio. |
| Matriz | 0.7 | 28/12/2026 | Aviso de continuidad: menos de 20.000 habitantes / 20.000 o más. |
| Matriz | 0.8 | 28/12/2026 | Lista común (P3) reordenada con las salvaguardas CIS revisadas; las pruebas de seguridad (S-ID-03) aparecen en todas las entidades como campaña anual. |
| Cuestionario | 0.11 | 28/12/2026 | Una respuesta modificada pierde su validación y debe volver a validarse. |
| Matriz | 0.9 | 28/12/2026 | Aplica el objetivo superior fijado por la entidad (C1); el perímetro sin red provincial se asigna entre quienes lo ofrecen en la entidad (A5 antes que A2); los servicios sin oferta se marcan «Lo cubre o lo planifica»; una respuesta vacía no cuenta como validada. |
| Matriz | 0.10 | 28/12/2026 | Al importar otra entidad, el nombre se actualiza si lo había puesto la aplicación (no si lo escribió el usuario), y el CSV sale con el nombre correcto. |
| Matriz | 0.11 | 29/12/2026 | El bastionado (S-PR-01) y la gestión de parches (S-PR-02) salen de la oferta del COCS-EELL, que no los presta: la entidad supramunicipal los cubre o los planifica y el COCS-EELL aparece como apoyo a la remediación (PRE.8), como en el Anexo C del TFM. |
| Matriz | 0.12 | 29/12/2026 | Las casillas del COCS-EELL en el bastionado y la gestión de parches quedan desactivadas («Solo apoyo (PRE.8)»), y una oferta guardada o importada de versiones anteriores se corrige al cargarla, sin tocar el resto. |

## Licencia

MIT. Puede reutilizarse y adaptarse citando la fuente.

## Vídeo de resumen

Resume la metodología en unos cuatro minutos. Se envió al panel de expertos junto con el resumen escrito (Anexo G del TFM).

- Castellano: https://barrutrade.github.io/misc2-el/videos/MISC2-EL_video_resumen_ES_12.mp4
- Catalán: https://barrutrade.github.io/misc2-el/videos/MISC2-EL_video_resum_CA_12.mp4
