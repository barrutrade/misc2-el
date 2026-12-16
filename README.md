# MISC2-EL

Metodología para la implantación de servicios compartidos de ciberseguridad en entidades locales, basada en modelos de madurez y gobernanza.

Este repositorio acompaña al Trabajo Fin de Máster *«Estrategia para la implantación de servicios compartidos de ciberseguridad para entidades locales basada en modelos de madurez y gobernanza»* (Máster Universitario en Ciberseguridad, UNIR), de Òscar Barrufet Gallart.

## Contenido

| Carpeta | Qué contiene | Anexo del TFM |
|---|---|---|
| [`cuestionario/`](cuestionario/) | Aplicación web del cuestionario de diagnóstico de madurez (fase 1) | Anexo A |

## Cuestionario de diagnóstico (Anexo A)

**Abrir la aplicación:** https://barrutrade.github.io/misc2-el/cuestionario/

Es una página HTML autocontenida: no necesita servidor, instalación ni conexión externa, y también funciona descargando `cuestionario/index.html` y abriéndolo en el navegador.

- 35 preguntas de madurez, agrupadas por las seis funciones de NIST CSF 2.0, y 6 preguntas de capacidad.
- Cada pregunta indica su subcategoría CSF, su salvaguarda de los CIS Controls (marca IG1), la medida del ENS a título informativo y el servicio del catálogo que la mejora.
- El resultado se calcula con las reglas D1 a D4 del TFM (apartado 5.3 y Anexo D). Las reglas están agrupadas y comentadas en el código, en el bloque «Reglas del diagnóstico».
- Viene precargada con una entidad ficticia (la EL-03 del escenario del capítulo 6); sus resultados coinciden con los publicados en el TFM.

**Privacidad.** Las respuestas solo se guardan en el navegador de quien usa la aplicación (`localStorage`); no se envían a ningún sitio. Para pasarlas a otro equipo se usan los botones «Descargar respuestas» y «Cargar respuestas» (fichero JSON).

## Versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.5 | 16/12/2026 | Las preguntas de madurez sin responder cuentan como 0 (guía del Anexo B); la importación comprueba el rango de cada respuesta; remisiones actualizadas a la numeración del TFM. |

## Licencia

MIT. Puede reutilizarse y adaptarse citando la fuente.
