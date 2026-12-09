![Joaquín Rivera · Desarrollo full stack · Fundador de Reviseo](assets/joaquin-rivera.webp)

Desarrollo webs, tiendas online y herramientas internas. En [Reviseo](https://reviseo.es) trabajo con **Astro y TypeScript** en la interfaz y con **Python, FastAPI y PostgreSQL** en backend y automatización.

Actualmente trabajo como **desarrollador de RPA e IA en Gesico Outsourcing Integral**. También soy fundador de Reviseo.

[Reviseo](https://reviseo.es) · [LinkedIn](https://www.linkedin.com/in/joaqu%C3%ADnriveratirado/)

## Proyectos destacados

### SLC CUTS · Tienda online para una barbería

[![Portada de SLC CUTS, con acceso a la reserva de cita y a la tienda](assets/slc-cuts.webp)](https://slccuts.es)

En Reviseo construimos el catálogo, el carrito y el pago con Stripe. Me encargué de mejoras en la galería y de migrar las imágenes a Cloudinary para reducir el peso de la web.

**Cómo resolvimos el stock.** Las unidades reservadas en un carrito se descuentan temporalmente del stock disponible. Si hay cinco unidades y alguien reserva dos, quedan tres disponibles para los demás clientes hasta que se completa la compra o vence la reserva.

[Ver SLC CUTS en directo →](https://slccuts.es)

### Morpheus · Directorio interno de empresas

![Flujo de Morpheus con un ejemplo ficticio. Una búsqueda de barberías en Villa Ejemplo pasa por la cola y guarda una ficha única en el directorio.](assets/morpheus-flujo.webp)

Definí el flujo de trabajo de Morpheus: cargar búsquedas por actividad y municipio desde Excel, seguir el progreso y filtrar los resultados en el directorio. El panel usa Astro y TypeScript. FastAPI y PostgreSQL gestionan la cola y las fichas, y n8n se encarga de programar las ejecuciones.

**Cómo evitamos duplicados.** La cola guarda el progreso de cada búsqueda por separado. Cuando dos búsquedas encuentran el mismo negocio, el directorio conserva una sola ficha.

## Más proyectos de Reviseo

- [Reviseo](https://reviseo.es) · Portfolio, reserva de citas y panel interno de planificación.
- [LAESEPROD](https://laeseprod.com) · Web corporativa para una productora audiovisual.
- [Video Marketing Sevilla](https://videomarketingsevilla.com) · Portfolio audiovisual.
- [Uvegas](https://uvegas.es) · Web corporativa.
- **Chamai** · Web para una cervecería.
