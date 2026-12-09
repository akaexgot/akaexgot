# Joaquín Rivera

Soy desarrollador web y cofundador de [Reviseo](https://reviseo.es). Trabajo con Astro y TypeScript en la web, y con Python, FastAPI y PostgreSQL en herramientas internas y automatizaciones.

## Proyectos seleccionados

| Proyecto | Qué desarrollamos |
| --- | --- |
| [Reviseo](https://reviseo.es) | Portfolio del estudio, reserva de citas y panel interno de planificación. |
| [SLC CUTS](https://slccuts.es) | Web para una barbería con tienda online. |
| [LAESEPROD](https://laeseprod.com) | Web corporativa para una productora audiovisual. |
| [Video Marketing Sevilla](https://videomarketingsevilla.com) | Portfolio audiovisual para presentar servicios y proyectos. |
| [Uvegas](https://uvegas.es) | Web corporativa. |
| Morpheus | Herramienta interna para descubrir empresas, organizar sus fichas y gestionar búsquedas. |
| Chamai | Web para una cervecería. |

## Dos proyectos en detalle

### SLC CUTS · Tienda online

Una barbería de Chipiona necesitaba una web para enseñar sus servicios y vender productos. En Reviseo construimos el catálogo, el carrito y el pago con Stripe. Mi aportación incluyó mover las imágenes a Cloudinary y ajustar la carga de vídeos de la galería para reducir el consumo de datos.

**Decisión técnica.** El carrito descuenta temporalmente del stock disponible las unidades reservadas. En un ejemplo con cinco unidades y una reserva de dos, el catálogo ofrece tres hasta que se completa la compra o vence la reserva.

[Ver SLC CUTS en directo](https://slccuts.es)

### Morpheus · Directorio interno de empresas

En Reviseo queríamos reunir los resultados de búsquedas de negocios en un directorio con filtros. Definí el flujo de trabajo: cargar búsquedas por actividad y municipio desde Excel, seguir el estado de cada búsqueda y consultar los resultados en Empresas. El panel usa Astro y TypeScript. FastAPI y PostgreSQL gestionan la cola y el directorio, con n8n para la programación.

**Decisión técnica.** La cola guarda el progreso por separado de las fichas. Se puede volver a encontrar el mismo negocio desde otra búsqueda sin crear otra ficha.

| Paso | Ejemplo con datos ficticios |
| --- | --- |
| Entrada | `Barberías` · `Villa Ejemplo` |
| Seguimiento | En cola → En curso → Procesada |
| Directorio | Una ficha para «Barbería de Ejemplo», visible al filtrar por municipio y actividad. |
