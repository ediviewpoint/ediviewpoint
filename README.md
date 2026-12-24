<a href="https://ediviewpoint.github.io"><img src="assets/portada.webp" alt="ediviewpoint, sistemas web para negocios de Bolivia" width="100%"></a>

<br>

Estudio **Ingeniería de Sistemas en la UDABOL**, en Santa Cruz de la Sierra, y desarrollo sistemas web completos: la pantalla, el servidor y la base de datos. **Busco una pasantía o mi primer trabajo en desarrollo de software**, en Santa Cruz o a distancia.

<a href="https://ediviewpoint.github.io"><img src="assets/boton-portafolio.webp" alt="Ver mi portafolio" height="46"></a> <a href="mailto:ediluismerlosgutierrez@gmail.com"><img src="assets/boton-correo.webp" alt="Escríbeme un correo" height="46"></a>

## Pruébalos ahora

Toca una tarjeta y se abre el sistema completo en tu navegador, sin registro ni instalación. Puedes cobrar, cerrar la caja o entrar con otro perfil.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/lexbolivia/dashboard"><img src="assets/sistemas/lexbolivia.webp" alt="LexBolivia, abrir el sistema" width="100%"></a>
<p>Calcula plazos con los feriados de Bolivia, ordena los expedientes y muestra las horas trabajadas que nadie cobró.</p>
<p><a href="https://ediviewpoint.github.io/lexbolivia/dashboard"><b>Abrir LexBolivia</b></a> · <a href="https://github.com/ediviewpoint/erp-abogados-bolivia">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/andefit/dashboard"><img src="assets/sistemas/andefit.webp" alt="AndeFit, abrir el sistema" width="100%"></a>
<p>Ingreso con carnet QR, clases con lista de espera, renovaciones y las horas en que el gimnasio se llena.</p>
<p><a href="https://ediviewpoint.github.io/andefit/dashboard"><b>Abrir AndeFit</b></a> · <a href="https://github.com/ediviewpoint/erp-gimnasio-bolivia">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/sabor360/dashboard"><img src="assets/sistemas/sabor360.webp" alt="Sabor360, abrir el sistema" width="100%"></a>
<p>Pedidos por mesa, pantalla de cocina, inventario que se descuenta por receta y ganancia de cada plato.</p>
<p><a href="https://ediviewpoint.github.io/sabor360/dashboard"><b>Abrir Sabor360</b></a> · <a href="https://github.com/ediviewpoint/erp-restaurante-bolivia">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/urbancore/dashboard"><img src="assets/sistemas/urbancore.webp" alt="UrbanCore, abrir el sistema" width="100%"></a>
<p>Venta, alquiler y anticrético, visitas, ofertas en un tablero y cuánto se pagaría al mes por un crédito.</p>
<p><a href="https://ediviewpoint.github.io/urbancore/dashboard"><b>Abrir UrbanCore</b></a> · <a href="https://github.com/ediviewpoint/crm-inmobiliaria-bolivia">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/auramed/dashboard"><img src="assets/sistemas/auramed.webp" alt="AuraMed, abrir el sistema" width="100%"></a>
<p>Agenda por especialista, cabina y equipo, historia clínica con mapa del rostro y paquetes de sesiones.</p>
<p><a href="https://ediviewpoint.github.io/auramed/dashboard"><b>Abrir AuraMed</b></a> · <a href="https://github.com/ediviewpoint/erp-clinica-estetica-bolivia">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/dentabol/dashboard"><img src="assets/sistemas/dentabol.webp" alt="DentaBol, abrir el sistema" width="100%"></a>
<p>Odontograma de 32 piezas, agenda por sillón, planes en cuotas y trabajos de laboratorio.</p>
<p><a href="https://ediviewpoint.github.io/dentabol/dashboard"><b>Abrir DentaBol</b></a> · <a href="https://github.com/ediviewpoint/erp-clinica-dental-bolivia">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ediviewpoint.github.io/torquebol/dashboard"><img src="assets/sistemas/torquebol.webp" alt="TorqueBol, abrir el sistema" width="100%"></a>
<p>Recepción con fotos, presupuestos en Bs y dólares que se aprueban por partes y órdenes en un tablero.</p>
<p><a href="https://ediviewpoint.github.io/torquebol/dashboard"><b>Abrir TorqueBol</b></a> · <a href="https://github.com/ediviewpoint/erp-taller-mecanico-bolivia">Código</a></p>
</td>
<td width="50%" valign="top">
<h3>Los siete incluyen</h3>
<ul>
<li>Caja diaria que se cierra contando billetes y monedas</li>
<li>Ventas, recibos, cobros pendientes y anulaciones</li>
<li>Gastos y ganancia de cada mes</li>
<li>Precios en bolivianos y dólares</li>
<li>Registros que se crean, editan, buscan y descargan en Excel</li>
<li>Un perfil para cada puesto, con sus propios permisos</li>
<li>Varias sedes, modo oscuro y versión para celular</li>
</ul>
<p><b>7</b> sistemas, <b>106</b> pantallas y <b>472</b> pruebas automáticas.</p>
</td>
</tr>
</table>

> Son proyectos de demostración con datos inventados. WhatsApp, los cobros QR y las facturas del SIAT están simulados.

## Cómo están hechos

- **Pantallas:** Next.js 15, React 19, TypeScript y Tailwind CSS.
- **Servidor:** Python con FastAPI y SQLAlchemy.
- **Datos:** PostgreSQL o SQLite, con migraciones de Alembic.
- **Seguridad:** contraseñas con Argon2id, verificación en dos pasos, datos sensibles cifrados con AES-256 y registro de cambios.
- **Calidad:** pruebas con Pytest y revisión automática en GitHub Actions.

**Las demos no usan servidor.** El mismo código de cada API corre dentro del navegador de quien la visita, con Python compilado a WebAssembly ([Pyodide](https://pyodide.org)) y una base de datos propia. Por eso cada persona prueba con sus propios datos y nadie ve los de otra.

## Otros proyectos

| Proyecto | Qué resuelve | Tecnologías | Enlace |
| :--- | :--- | :--- | :---: |
| [CREAR PC](https://github.com/ediviewpoint/CREAR-PC) | Arma una computadora con piezas compatibles entre sí y saca la proforma en bolivianos. | Next.js · TypeScript · PostgreSQL · Playwright | [Código](https://github.com/ediviewpoint/CREAR-PC) |
| [Inventario por Sucursales](https://github.com/ediviewpoint/inventario-sucursales) | Conteo de inventario por zonas que funciona sin internet, lee códigos y descarga en Excel. | JavaScript · PWA · IndexedDB · OCR | [Código](https://github.com/ediviewpoint/inventario-sucursales) |
| [Tienda de Impresoras](https://github.com/ediviewpoint/tienda-impresoras) | Tienda en línea con catálogo, carrito, pedidos, recibos y panel de administración. | Next.js · TypeScript · Prisma · PostgreSQL | [Ver demo](https://tienda-impresoras.vercel.app) |
| [DentalCare Pro](https://github.com/ediviewpoint/consultoriodental) | Agenda, pacientes, odontograma y cobros para un consultorio dental. | React · Vite · JavaScript · Supabase | [Ver demo](https://consultorio-dental-liart.vercel.app) |
| [Tipo de Cambio ElitePC](https://github.com/ediviewpoint/tipo-cambio-elitepc-) | Consulta el tipo de cambio del dólar de forma automática y lo guarda. | Next.js · Prisma · PostgreSQL · Vercel Cron | [Ver demo](https://tipo-cambio-elitepc.vercel.app) |

## Contacto

[ediluismerlosgutierrez@gmail.com](mailto:ediluismerlosgutierrez@gmail.com) · [ediviewpoint.github.io](https://ediviewpoint.github.io) · Santa Cruz de la Sierra, Bolivia
