# Mi Recetario

## Descripción

Aplicación web desarrollada con Vue 3 y Tailwind CSS que permite consultar recetas de cocina, buscar por nombre o ingrediente, filtrar por categorías y dificultad, y guardar recetas favoritas.

## Tecnologías utilizadas

- Vue 3
- JavaScript
- Vite
- Tailwind CSS
- HTML
- CSS

## Funcionalidades

- Visualización de 12 recetas cargadas desde un archivo JSON.
- Buscador por nombre o ingrediente.
- Filtros por categoría y dificultad.
- Sistema de recetas favoritas.
- Guardado de favoritas mediante localStorage.
- Ventana modal con información detallada de cada receta.
- Cierre del modal mediante el botón X, clic fuera o tecla Escape.
- Ajuste del número de raciones y cálculo automático de ingredientes.
- Diseño adaptable a móviles, tablets y ordenadores.

## Componentes

- `App.vue`: componente principal, gestiona los filtros, las recetas y las favoritas.
- `RecetaCard.vue`: muestra cada receta en una tarjeta.
- `Modal.vue`: ventana reutilizable para mostrar los detalles de una receta.

## Estructura del proyecto

```text
recetario/
├── src/
│   ├── components/
│   │   ├── Modal.vue
│   │   └── RecetaCard.vue
│   ├── data/
│   │   └── recetas.json
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
└── vite.config.js
```

## Instalación y ejecución

Instalar las dependencias:

```bash
npm install
```

Iniciar el servidor de desarrollo:

```bash
npm run dev

```

## Clonar el repositorio

```bash
git clone https://github.com/Mar-0601/recetario.git
```

## Autor

Proyecto realizado como actividad práctica de Desarrollo Web.