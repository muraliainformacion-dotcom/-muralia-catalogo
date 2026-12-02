# MURALIA · Galería de referencias

Galería web estática de MURALIA.es, publicada desde la rama `main` y la raíz del repositorio.

## Funcionamiento
- Los visitantes acceden mediante el enlace directo.
- La página incluye instrucciones `noindex` y `robots.txt` para pedir a los buscadores que no la indexen. El enlace sigue siendo público para cualquiera que lo tenga.
- Cada imagen debe tener una referencia única e irrepetible (REF-001, REF-002…).
- El visitante puede filtrar, buscar, ampliar y seleccionar varias referencias.
- El botón de envío prepara un mensaje con la selección para WhatsApp de MURALIA.

## Añadir imágenes
1. Guarda cada imagen optimizada en la carpeta `imagenes/`.
2. Usa el código de referencia como nombre de archivo, por ejemplo `REF-001.jpg`.
3. Abre `index.html` y añade una entrada al array `IMAGES` con referencia, título, categoría, ruta y etiquetas.
4. Publica el cambio en `main`.

Ejemplo:
```js
const IMAGES = [
  {
    ref: "REF-001",
    title: "Mural geométrico juvenil",
    category: "Institutos y espacios juveniles",
    src: "./imagenes/REF-001.jpg",
    tags: "geometría, turquesa, juvenil"
  }
];
```

Categorías admitidas:
- Colegios y escuelas
- Institutos y espacios juveniles
- Instalaciones deportivas
- Fachadas y exteriores
- Decoración de interiores
- Espacios públicos y urbanos
- Murales artísticos
- Diseños abstractos y geométricos

## Alcance de esta primera versión
Esta es una web estática: las imágenes se incorporan al repositorio y las selecciones se envían por WhatsApp. No incluye todavía un panel de administración seguro ni una base de datos de solicitudes. Para esas funciones hará falta conectar un backend con autenticación y almacenamiento.
