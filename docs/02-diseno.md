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

> **Guía.** Todo lo que necesitas: personas, equipos, programas y servicios. Con cantidades.

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| [RELLENAR] | | | |

## 6. Presupuesto (CE 2f)

> **Guía.** Una fila por cada recurso del apartado 5, aunque cueste 0 €.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |
| **Total** | | | **[RELLENAR] €** | |

## 7. Financiación (CE 2g)

> **Guía.** Cuánto dinero hace falta para ponerlo en marcha y de dónde sale.

**Dinero necesario para empezar:** [RELLENAR] €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| [RELLENAR] | | |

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
    U["[Persona que lo usa]"] --> W["[Parte web: tecnología]"]
    W --> S["[Servidor: tecnología]"]
    S --> B[("[Base de datos]")]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

#### 8.2.2 Datos

```mermaid
erDiagram
    ENTIDAD_A ||--o{ ENTIDAD_B : "tiene"
    ENTIDAD_A {
        int id
        string nombre
    }
    ENTIDAD_B {
        int id
        date fecha
    }
```

**Cómo leerlo:** [RELLENAR]

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| [RELLENAR] | | | |

```mermaid
flowchart LR
    P1["[Pantalla 1]"] -->|"[botón o acción]"| P2["[Pantalla 2]"]
```

**Cómo leerlo:** [RELLENAR]

## 9. Calidad a controlar (CE 2i)

> **Guía.** Tres aspectos o más. El umbral es el mínimo que aceptas.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | [RELLENAR] | |
| Rendimiento | [RELLENAR] | |
| Seguridad | [RELLENAR] | |
