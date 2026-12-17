# El Sazón Casero — Digitalización de Datos (OCR / Python) y Analítica de Ventas

Dashboard interactivo bilingüe (**ES / EN**) que transforma **314 días de pedidos escritos a mano** en una base de datos estructurada y visualizaciones ejecutivas de ventas, frecuencia de clientes (anonimizados) y medios de pago.

🔗 **[Ver Dashboard en Vivo](https://iijuanmakiaii.github.io/sazon-casero-dashboard/)**

---

## Métricas Principales (`2025-09-29` → `2026-12-16`)

* **Ingresos por ventas registradas:** `$147,3M COP` *(calculados sobre el precio estándar de referencia de `$13.000 COP`)*
* **Días con datos:** `314`
* **Pedidos digitalizados (OCR):** `9.281`
* **Almuerzos servidos:** `11.331`
* **Ticket promedio:** `$16k COP`
* **Pagos digitales:** `84%` de los almuerzos pagados por medios digitales
* **Clientes recurrentes:** `343` *(identificados de forma anónima en el dataset)*

## Pipeline de Datos

1. **Captura:** Fotos del libro manuscrito diario de pedidos (`IMG`).
2. **Extracción OCR:** Lectura de texto con **Google Cloud Vision API**.
3. **Limpieza y estructuración:** Normalización de fechas, cantidades, menú y medios de pago con **Python (Pandas)**.
4. **Visualización:** Dashboard estático interactivo (`index.html`) con vistas por **Día / Mes / Año / Total**, selector **ES / EN** y pestañas de **Resumen, Clientes y Menú**.

## Notas de Privacidad y Metodología

* **Anonimización:** No se incluyen nombres, teléfonos, direcciones ni apartamentos. Los clientes frecuentes se muestran únicamente bajo identificadores anónimos (`Cliente #01`, `Cliente #02`, etc.).
* **Alcance financiero:** Este proyecto digitaliza y analiza **ingresos por ventas y medios de pago**; no incluye contabilidad completa de costos ni estimaciones de margen operativo.

---

**Autor:** Juan S. Otero C. · [Portafolio](https://iijuanmakiaii.github.io/portfolio/) · [GitHub](https://github.com/IIJuanMakiaII)
