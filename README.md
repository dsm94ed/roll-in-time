Cotizador Roll-In-Time

Mini aplicación web de una sola página diseñada para dispositivos móviles, pensada para que el equipo de Roll-In-Time calcule al instante el total de horas, verifique disponibilidad básica de fechas y genere cotizaciones listas para copiar y enviar por WhatsApp durante conversaciones con clientes en Lima.

Funcionalidades principales

Selección de modalidad de partida (precios fijos por hora):

Sesión de Entrenamiento: S/ 25 por hora

One-Shot: S/ 40 por hora

Campaña D&D: S/ 100 por hora

Control de horas y disponibilidad: Campo numérico con mínimo de 1 hora y selector de fecha con verificación rápida de disponibilidad en agenda.

Modalidad de espacio:

Sesión virtual: sin costo adicional (+ S/ 0)

Separa tu mesa: cargo fijo adicional (+ S/ 10)

Cálculo instantáneo y resumen para WhatsApp: Botón Calcular con desglose en soles (S/) y botón Copiar resumen que copia el texto formateado al portapapeles para pegarlo directo en el chat.

Diseño móvil de temática medieval suave: Estética limpia en tonos crema y humo (#F5F2EB, #FCFBF7), acentos en rojo tenue (#8E3B3B) y tipografía serif clásica, optimizada para pantallas de celular sin scroll excesivo.

Estructura del proyecto

cotizador-roll-in-time/
├── index.html    # Aplicación completa (HTML, CSS y JavaScript autocontenidos)
└── README.md     # Documentación del proyecto


Nota para despliegue (Vercel / GitHub Pages): Si vas a publicar la web en línea, asegúrate de renombrar cotizador-roll-in-time.html a index.html en la raíz del repositorio.

Cómo usarlo

En local (sin servidor): Descarga o clona el repositorio y abre el archivo HTML directamente en el navegador de tu celular o computadora.

En línea: Sube ambos archivos a un repositorio de GitHub e impórtalo en Vercel o GitHub Pages para obtener un enlace accesible desde cualquier teléfono.

Personalización rápida: Para actualizar fechas ocupadas o tarifas sin usar base de datos, edita el arreglo FECHAS_RESERVADAS o los atributos data-precio y data-extra directamente dentro del archivo HTML.
