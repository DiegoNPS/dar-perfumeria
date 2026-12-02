# DAR — Perfumería árabe

Propuesta de ecommerce para una perfumería chilena, creada como versión preliminar para presentación y portafolio. DAR es una marca provisional.

![Vista de escritorio de DAR](docs/preview.jpg)

[Proyecto en Vercel](https://dar-perfumeria.vercel.app) · Las vistas protegidas necesitan un enlace temporal de revisión del propietario.

## Experiencia

- Diseño adaptable a escritorio y móvil, en español y pesos chilenos.
- Ocho productos de muestra de Lattafa.
- Búsqueda por nombre o notas, categorías, filtro de familia y precio, y ordenamiento.
- Detalles de producto, favoritos y bolsa persistentes en el navegador.
- Vista demostrativa de checkout, sin cobros ni pedidos reales.
- Preguntas frecuentes e información de la propuesta.

## Revisión de diseño

Se consultaron [Taste Skill](https://github.com/Leonxlnx/taste-skill) y [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) para el refinamiento: tipografía legible, composición editorial, fotografía protagonista, controles táctiles de 44 px, foco visible y movimiento reducido. La dirección burdeos/marfil se conserva como decisión del proyecto; las sugerencias de glassmorphism se descartaron por no encajar con la tienda.

La revisión manual en navegador verificó búsqueda, categorías, resultados vacíos, orden, favoritos, ficha, bolsa, cantidades, subtotal y checkout ilustrativo. Las ocho fotografías cargaron en la publicación de Vercel. La herramienta de viewport no aplicó el tamaño móvil solicitado, por lo que la validación visual a 390 px sigue pendiente. No se afirma haber pasado los validadores automatizados completos de las skills.

Más capturas: [catálogo](docs/catalogo.jpg) y [producto](docs/producto.jpg).

## Ejecutar localmente

Requiere Node.js 22 o posterior. No necesita instalar dependencias.

```sh
npm run dev
```

Abre http://127.0.0.1:4173. Para comprobar la sintaxis:

```sh
npm run check
```

## Publicar en Vercel

Importa este repositorio y selecciona `perfume-store` como Root Directory si el repositorio contiene esa carpeta. Si estos archivos están en la raíz del repositorio, conserva la raíz predeterminada.

La configuración `vercel.json` utiliza `dist` como directorio de salida y comprueba el JavaScript antes de publicar. No se necesitan variables de entorno ni claves de pago.

## Alcance de la versión preliminar

Los precios, disponibilidad y parte de las descripciones son ilustrativos. No hay backend, autenticación, inventario, gestión de pedidos ni pasarela de pago. Los botones de cuenta, contacto y políticas explican qué falta configurar. Antes de activar ventas se deben conectar estos servicios, reemplazar el catálogo por el stock real y aprobar las políticas de la tienda.

El sitio solicita no indexación mientras siga siendo una propuesta.

## Imágenes y marcas

La fotografía editorial `campaign.png` fue generada con ImageGen para esta propuesta. No representa un producto comercial específico. El prompt está documentado en `asset-sources.md`.

Las fotografías de producto se obtuvieron de las páginas públicas de Lattafa India y se usan como referencia en esta maqueta. Lattafa y los nombres de sus perfumes pertenecen a sus respectivos titulares. Este proyecto no declara afiliación ni distribuye una licencia sobre esas fotografías; para el lanzamiento comercial deben usarse imágenes propias o autorizadas.

## Estructura

```text
dist/            Sitio estático y recursos públicos
server.mjs       Servidor de desarrollo local
vercel.json      Configuración del despliegue
asset-sources.md Procedencia de imágenes y contenido
```
