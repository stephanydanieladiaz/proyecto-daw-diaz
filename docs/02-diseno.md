# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. Apartados **1 a 4** y el **contexto** del 8: semana del 26-nov al 3-dic. El resto (5 a 9): semana del 3 al 10-dic.
> Cómo se hace: guía **H2-A** y **H2-B** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Buscar por color | ΔE (deltaE2000) mide la diferencia percibida entre dos colores y sirve para elegir el más cercano dentro de la gama | https://www.w3.org/TR/css-color-4/#gamut-mapping | 2026-12-03 | `leído` |
| Buscar por color | Un color CSS se escribe en espacios distintos (sRGB, CIELAB, Oklab); para comparar hay que usar el mismo espacio | https://developer.mozilla.org/en-US/docs/Web/CSS/color_value | 2026-12-03 | `leído` |
| Guardar datos en el navegador | localStorage guarda claves y valores como texto UTF-16, ligado al origen y al protocolo | https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage | 2026-12-03 | `leído` |
| Guardar datos en el navegador | IndexedDB es asíncrona, guarda datos estructurados con índices y transacciones, y sirve para volúmenes grandes | https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API | 2026-12-03 | `leído` |

## 2. Viabilidad técnica (CE 2b)

| Criterio | A: HTML5 + Tailwind CSS + JavaScript | B: React con Vite |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Sí: HTML, CSS y JavaScript son contenido del ciclo | No la he usado nunca; habría que aprender React y JSX |
| Coste | 0 € (alojamiento estático gratis en Vercel/Netlify) | 0 € (igual) |
| ¿Cubre mis requisitos? | Sí: feed, filtros por etiqueta y color, colecciones y perfil con JSON | Sí, y con el código más ordenado en componentes |
| Principal riesgo | Que el código se desordene al crecer | No llegar al 7-may por el tiempo de aprendizaje |

**Decisión y motivo:** elijo la **A**. Es lo que sé hacer y el alcance es pequeño. Pierdo la estructura en componentes y tendré que escribir a mano el pintado de las tarjetas del feed.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Feed | Retícula *masonry* con las tarjetas de los proyectos | RF-01 |
| Búsqueda y filtros | Etiquetas temáticas y paleta de color, con los resultados al momento | RF-02 |
| Publicación | Formulario con imagen, título, etiquetas y paleta del proyecto | RF-04 |
| Perfil y autoría | Ficha del creador con la insignia de «Autor verificado» | RF-03 |
| Datos | Proyectos y perfiles guardados en JSON y `localStorage` | RF-01, RF-02, RF-03 y RF-04 (los guarda todos) |
| Interfaz y rendimiento | Diseño adaptable a móvil, tableta y escritorio, y carga rápida | RNF-01, RNF-02 |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 Facilitar la búsqueda visual de proyectos | El feed se actualiza en menos de 1 s al aplicar un filtro, medido con las DevTools (RF-02) |
| OBJ-02 Garantizar la autoría del contenido | La insignia de «Autor verificado» aparece en el 100 % de las obras de prueba (RF-03) |
| OBJ-03 Permitir la publicación de obras | Se publican 3 proyectos de prueba con imagen, título, etiquetas y paleta, y los 3 aparecen en el feed (RF-04) |
| OBJ-04 Garantizar calidad y rendimiento web | Lighthouse por debajo de 3 s de carga y la vista correcta en 3 anchos de pantalla (RNF-01, RNF-02) |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Feed, filtros, publicación, perfil e insignia de autor | Registro con contraseña y cuentas reales: no hay servidor y no llego al 7-may |
| Datos en JSON y `localStorage` | Subida de imágenes a un servidor: no hay alojamiento propio |
| Diseño adaptable y despliegue estático en Vercel o Netlify | Pagos y suscripciones: es un proyecto académico y no se comercializa |
| Búsqueda por etiqueta y por color | Chat de la comunidad y moderación automática: se van por tiempo |

## 5. Recursos (CE 2e)

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| Stephany Díaz (desarrollo y documentación) | personal | 1 | Todas |
| Profesor (revisión del diseño y del plan) | personal | 1 | Revisión |
| Portátil HP 15-fd0xxx (i7-1355U, 16 GB de RAM, 477 GB de disco) | material | 1 | Todas |
| Conexión a internet | material | 1 | Datos, publicación y despliegue |
| VS Code | material | 1 (gratuita) | Código |
| Navegador con DevTools | material | 1 (gratuita) | Pruebas, filtros y Lighthouse |
| Cuenta de GitHub | material | 1 (gratuita) | Control de versiones y *Pull Requests* |
| Cuenta en Vercel o Netlify (por crear) | material | 1 (gratuita) | Despliegue |

## 6. Presupuesto (CE 2f)

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Portátil HP 15-fd0xxx | 1 | 0 € | 0 € | Equipo propio ya comprado: no se suma |
| Conexión a internet | 1 | 0 € | 0 € | Contrato de casa ya existente: no se suma |
| VS Code | 1 | 0 € | 0 € | https://code.visualstudio.com/ (acceso 2026-12-06) `leído` |
| Navegador con DevTools | 1 | 0 € | 0 € | Ya instalado en el portátil |
| Cuenta de GitHub, plan gratuito | 1 | 0 € | 0 € | https://github.com/pricing (acceso 2026-12-06) `leído` |
| Vercel (plan Hobby) o Netlify (plan gratuito) | 1 | 0 € | 0 € | https://vercel.com/pricing y https://www.netlify.com/pricing/ (acceso 2026-12-06) `leído` |
| **Total** | 8 recursos | — | **0 €** | — |

El proyecto no tiene gasto: todo el software es gratuito y el equipo ya es mío.

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** 0 €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| No hace falta financiación | 0 € | Todo el software es gratuito y el equipo ya es mío. Si en el futuro se usara un dominio propio, sería el único gasto. |

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    V["Visitante"] -->|"explora, filtra y guarda colecciones"| K["Kreato (web estática)"]
    C["Creador"] -->|"publica obras con su paleta"| K
    K -->|"guarda proyectos y perfiles"| D[("localStorage del navegador")]
```

**Cómo leerlo:** el visitante explora y filtra; el creador publica sus obras. La aplicación guarda los proyectos y los perfiles en el `localStorage` del navegador y no usa ningún servicio externo.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["Visitante o creador"] -->|"usa el navegador"| W["Interfaz web: HTML5 + Tailwind CSS + JavaScript"]
    W -->|"lee y guarda"| L[("Datos: JSON + localStorage")]
    W -->|"se publica en"| H["Alojamiento estático: Vercel o Netlify"]
```

**Cómo leerlo:** todo ocurre en el navegador. No hay servidor: los datos viven en el `localStorage` y el sitio se sirve desde un alojamiento estático.

#### 8.2.2 Datos

```mermaid
erDiagram
    USUARIO ||--o{ OBRA : "publica"
    USUARIO ||--o{ COLECCION : "crea"
    OBRA }o--o{ ETIQUETA : "lleva"
    OBRA ||--o{ COLOR : "usa"
    COLECCION }o--o{ OBRA : "guarda"
    USUARIO {
        string id
        string nombre
        boolean verificado
    }
    OBRA {
        string id
        string titulo
        string imagen
        date fecha
        string usuarioId
    }
    ETIQUETA {
        string id
        string nombre
    }
    COLOR {
        string id
        string hex
        string obraId
    }
    COLECCION {
        string id
        string nombre
    }
```

**Cómo leerlo:** un usuario publica obras y crea colecciones. Cada obra lleva etiquetas, tiene una paleta de colores y puede guardarse en varias colecciones.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Inicio (feed) | Visitante y creador | Retícula de obras; al pulsar una tarjeta se abre su detalle | RF-01 |
| Búsqueda y filtros | Visitante y creador | Elegir una etiqueta o un color y ver el feed actualizado | RF-02 |
| Detalle de obra | Visitante | Imagen, título, etiquetas, paleta e insignia del autor | RF-03 |
| Perfil del creador | Visitante | Obras del creador y su insignia de autor verificado | RF-03 |
| Publicar obra | Creador | Formulario con imagen, título, etiquetas y paleta | RF-04 |

```mermaid
flowchart LR
    I["Inicio (feed)"] -->|"aplicar filtro"| B["Búsqueda y filtros"]
    I -->|"abrir tarjeta"| D["Detalle de obra"]
    D -->|"ver autor"| P["Perfil del creador"]
    I -->|"botón publicar"| F["Publicar obra"]
    B -->|"abrir tarjeta"| D
    F -->|"guardar"| I
```

**Cómo leerlo:** desde el feed se filtra, se abre el detalle de una obra o se va al perfil de su autor. El botón de publicar lleva al formulario y, al guardar, vuelve al feed.

## 9. Calidad a controlar (CE 2i)

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | Contraste mínimo 4,5:1 y todo manejable con teclado | Lighthouse (accesibilidad ≥ 90) y recorrido con la tecla Tab |
| Rendimiento | Página por debajo de 3 s y filtros por debajo de 1 s | Lighthouse y el panel Network de las DevTools |
| Seguridad | Ninguna clave ni dato personal en el repositorio | Revisión en cada *Pull Request* y búsqueda en el historial |
| Adaptabilidad | Correcto en 360, 768 y 1280 px de ancho | Modo responsive de las DevTools |
