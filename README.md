# Área de Rendimiento y Salud — Racing Club Ferrol

Dashboard de control de carga y diseño de tareas para el cuerpo técnico y los
preparadores físicos de la cantera del Racing Club Ferrol: calculadora de
densidad de tarea (m²/jugador), biblioteca de tareas guardadas, guías de
referencia científica, y esquema del campo (genérico o sobre el plano real de
los campos del club).

Es una aplicación **estática de un único archivo** (`index.html`, HTML + CSS +
JS embebidos, sin frameworks ni build). No necesita servidor, ni Node, ni
`npm install`: se abre directamente en el navegador.

## Estructura del repositorio

```
.
├── index.html       # aplicación completa (logo del club ya incrustado dentro)
├── assets/
│   └── logo.png      # escudo del club en PNG, por si lo necesitas suelto (favicon, otros usos)
└── README.md
```

`index.html` es **autocontenido**: no depende de `assets/logo.png` para
mostrarse correctamente (el escudo va incrustado dentro del propio HTML), así
que puedes moverlo, compartirlo o abrirlo suelto sin que se rompa nada. La
carpeta `assets/` se incluye solo como copia de origen del escudo, por si la
necesitas para otra cosa (favicon, redes, etc.).

## Cómo verlo

### Opción A — abrir el archivo directamente
Haz doble clic en `index.html` (o ábrelo con "Abrir con → navegador"). Funciona
sin conexión y sin instalar nada.

### Opción B — GitHub Pages (recomendado para compartir con el equipo)
1. Sube este contenido a un repositorio de GitHub (ver más abajo).
2. En el repositorio: **Settings → Pages → Source**, elige la rama principal
   (`main`) y la carpeta raíz (`/`).
3. GitHub publicará el sitio en `https://<tu-usuario>.github.io/<repo>/`
   (tarda uno o dos minutos la primera vez).

### Subir el proyecto por primera vez
```bash
cd nombre-carpeta-descomprimida
git init
git add .
git commit -m "Área de Rendimiento y Salud — versión inicial"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<tu-repo>.git
git push -u origin main
```

## Guardado de datos (importante)

La biblioteca de tareas se guarda con la API `window.storage` cuando la
aplicación corre dentro de Claude.ai. Fuera de ese entorno (GitHub Pages,
archivo local, cualquier otro hosting), la aplicación **detecta
automáticamente que `window.storage` no existe y usa `localStorage` del
navegador** en su lugar — no hace falta configurar nada.

Ten en cuenta las limitaciones de `localStorage`:

- Los datos quedan guardados **solo en ese navegador y ese dispositivo**. No
  se sincronizan entre compañeros ni entre el móvil y el ordenador de cada
  uno.
- Si el usuario borra los datos de navegación/caché del sitio, se pierde la
  biblioteca guardada.
- No hay copia de seguridad automática en la nube.

Si en algún momento el equipo necesita una biblioteca de tareas **compartida**
entre varios preparadores/dispositivos, hay que sustituir `localStorage` por
un backend real (una hoja de Google Sheets vía API, Firebase, Supabase, un
pequeño servidor propio, etc.) — avisadme si llegáis a ese punto y os ayudo a
plantearlo.

## Campos del club

El selector "Campo real" de la calculadora incluye dos campos con sus
dimensiones reales (A Gándara y Aneiros/Serantes), editables desde la propia
calculadora. Para añadir un campo nuevo, busca la constante
`CAMPO_TEMPLATES` dentro de `index.html` y añade una entrada siguiendo el
mismo formato:

```js
mi_campo_nuevo: {
  nombre: "Nombre del campo",
  largo: 100, ancho: 64,     // metros
  boxW: 40.32, boxD: 16.5,   // ancho y fondo del área grande
  nota: "Texto de referencia sobre el origen de estas medidas.",
},
```

## Contenido científico

Las tablas y umbrales de la pestaña "Campos y referencia" están basados en
literatura de juegos reducidos (small-sided games) en fútbol formativo y
profesional — las fuentes con enlace están listadas al final de esa pestaña
dentro de la propia aplicación. Son guías orientativas: deben contrastarse con
el criterio del cuerpo técnico y, cuando existan, con los datos propios del
club.
