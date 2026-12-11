# Keeper · Bloc de notas con React

Aplicación web para crear, editar y eliminar notas rápidas, construida con React. Cada nota muestra su fecha, hora y número de caracteres.

**[Ver demo en vivo](https://p979n6.csb.app/)**

<img width="1366" height="768" alt="Captura de la aplicación de notas" src="https://github.com/user-attachments/assets/e3beefc6-ad18-47a0-a7ce-bb8a94472770" />

> [!IMPORTANT]
> Las notas se guardan solo en memoria: **se pierden al recargar o cerrar la página**.

## Contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Instalación](#instalación)
- [Cómo usarlo](#cómo-usarlo)
- [Scripts disponibles](#scripts-disponibles)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Contribuir](#contribuir)
- [Autor](#autor)

## Características

- Creación de notas con título y contenido.
- Edición y eliminación de cada nota.
- Fecha y hora en español de creación o última modificación.
- Contador de caracteres del contenido.

## Tecnologías

| Tecnología | Uso |
|---|---|
| React 18 | Componentes y manejo de estado |
| Create React App (`react-scripts` 5) | Servidor de desarrollo y compilación |
| CSS3 | Estilos |

## Instalación

### Requisitos

- [Node.js](https://nodejs.org/) con npm (instalación y compilación probadas con Node 22 y npm 10).
- [Git](https://git-scm.com/).

### Pasos

```bash
git clone https://github.com/Aldair-Desarrollador-de-Software/Block-Notas.git
cd Block-Notas
npm install
npm start
```

La aplicación estará disponible en <http://localhost:3000>.

> [!NOTE]
> Usa `npm install` y no `npm ci`: el archivo `package-lock.json` no está sincronizado con `package.json`.

## Cómo usarlo

| Acción | Pasos |
|---|---|
| Crear una nota | Escribe el título, el contenido o ambos y pulsa **+** |
| Editar una nota | Pulsa ✏️, modifica el texto y confirma con ✔ |
| Eliminar una nota | Pulsa 🗑️. Se borra de inmediato, sin confirmación |

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm start` | Inicia el servidor de desarrollo |
| `npm run build` | Genera la versión de producción en `build/` |
| `npm test` | Ejecuta el entorno de pruebas (aún no hay pruebas escritas) |

## Estructura del proyecto

```text
Block-Notas/
├── public/
│   ├── index.html        # Plantilla HTML
│   └── styles.css        # Estilos
├── src/
│   ├── components/
│   │   ├── App.jsx       # Estado y operaciones sobre las notas
│   │   ├── CreateArea.jsx # Formulario de nueva nota
│   │   ├── Note.jsx      # Visualización y edición de una nota
│   │   ├── Header.jsx    # Encabezado
│   │   └── Footer.jsx    # Pie de página
│   └── index.js          # Punto de entrada
├── package.json
├── tsconfig.json
└── README.md
```

## Limitaciones conocidas

- Las notas no persisten al recargar la página.
- Después de eliminar una nota, al editar una de las siguientes puede aparecer el texto de otra. Si se confirma, la nota se sobrescribe.
- Falta la etiqueta `viewport`, por lo que los estilos para móviles no se aplican correctamente.

## Contribuir

1. Haz un *fork* del proyecto.
2. Crea una rama: `git checkout -b mejora/nombre-de-la-mejora`
3. Guarda tus cambios: `git commit -m "Describe la mejora"`
4. Sube la rama: `git push origin mejora/nombre-de-la-mejora`
5. Abre un *Pull Request*.

## Autor

Desarrollado por [Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software).
