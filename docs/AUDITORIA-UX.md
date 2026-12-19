# Auditoría y Rediseño UX/UI - App Notas

## 1. Tabla de Auditoría (5 Heurísticas de Nielsen)

| Heurística | Problema en la pantalla original | Solución aplicada en el rediseño |
| :--- | :--- | :--- |
| **Visibilidad del estado** | Al pulsar «Agregar» o eliminar una nota no aparecía ningún mensaje confirmando si la acción se realizó. | Se incorporó un contenedor `<p role="status">` con mensajes claros («Nota agregada con éxito», «Nota eliminada»). |
| **Coincidencia con el mundo real** | La interfaz carece de contexto, instrucciones y botones claros para gestionar las notas guardadas. | Se añadieron instrucciones claras, categorías familiares y botones descriptivos («Guardar nota», «Eliminar»). |
| **Control y libertad** | No permite eliminar notas de forma segura ni limpia el campo de texto automáticamente tras agregar una nota. | Se agregó un botón «Eliminar» con confirmación (`confirm()`) y limpieza automática del campo tras guardar. |
| **Prevención de errores** | Al pulsar «Agregar» con el campo vacío o solo con espacios, inserta elementos `<li>` en blanco en la lista. | Se validó el campo con `.trim()` para bloquear notas vacías y alertar con un mensaje de error en rojo. |
| **Reconocer, no recordar** | El `<input>` depende únicamente de un `placeholder` («Escribe una nota») que desaparece al escribir y no tiene `<label>`. | Se añadieron etiquetas `<label>` fijas vinculadas mediante `for` e `id` a cada control del formulario. |

## 2. Leyes de Usabilidad Aplicadas

* **Ley de Fitts:** El botón principal «Guardar nota» ocupa todo el ancho del formulario con una altura mínima de `44px`, y los botones «Eliminar» tienen `44px` de alto con separación suficiente para evitar clics accidentales.
* **Ley de Hick:** Se agruparon las categorías de las notas dentro de un `<select>` con `<optgroup>` (*Académico* y *Personal*) para agilizar la elección.
* **Ley de Miller:** Se dividió la interfaz en dos bloques numerados (`1. Nueva nota` y `2. Notas guardadas`) para facilitar la lectura sin saturar la memoria a corto plazo.

## 3. Evidencia de Accesibilidad (Lighthouse)
* **Puntaje antes del rediseño:** 96 / 100 (Lighthouse advierte que el documento no tiene un punto de referencia principal `<main>` y el campo carece de etiqueta `<label>`).
* **Puntaje después del rediseño:** 100 / 100 (cumple contraste AA, estructura con `<main>`, `<label>`, navegación con `:focus-visible` y botones de `44px`).
