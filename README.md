# UGB Plus — Landing + Panel Admin

![Versión](https://img.shields.io/badge/versión-0.9.1-c471ed)
![Estado](https://img.shields.io/badge/estado-entregado-0f7b53)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

Landing page de **UGB Plus · Formación Continua** (Universidad Gerardo Barrios), administrable desde un panel propio.

> **Estado:** el sistema está terminado y entregado a la unidad de Formación Continua. Falta
> publicarlo en internet con su dominio definitivo; el procedimiento está documentado. Las cifras
> de la portada las dio el cliente y son reales; los cursos que trae una base recién creada son de
> ejemplo y se reemplazan desde el panel.

## Documentación

| Documento | Para quién |
|---|---|
| [Manual técnico](docs/Manual-tecnico-UGB-Plus.docx) | Quien mantenga o amplíe el sistema: arquitectura, instalación, base de datos, seguridad y despliegue |
| [Manual de usuario](docs/Manual-de-usuario-UGB-Plus.pdf) | El personal de la unidad: cómo se usa cada sección del panel |
| [Guía de despliegue](docs/despliegue-vercel.md) | Publicar el sitio en Vercel con Turso |
| [Documentos de diseño](docs/diseno/) | Las decisiones técnicas de las últimas funciones, con sus alternativas |

## Índice
- [Tecnologías](#tecnologías)
- [Cómo correrlo](#cómo-correrlo)
- [Trabajo en equipo](#trabajo-en-equipo)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo funciona por dentro](#cómo-funciona-por-dentro)
- [Sistema de diseño](#sistema-de-diseño)
- [Accesibilidad](#accesibilidad)
- [Rutas](#rutas)
- [Hoja de ruta](#hoja-de-ruta)
- [Historial de versiones](#historial-de-versiones)

## Tecnologías

| Tecnología | Uso |
|---|---|
| **Next.js 16** | Framework principal (App Router + Turbopack) |
| **React 19** | Componentes de la interfaz y Server Actions |
| **TypeScript** | Código más seguro y mantenible |
| **Tailwind CSS 4** | Diseño responsive con tokens en CSS |
| **Motion for React** | Animaciones de componentes |
| **GSAP + ScrollTrigger** | Animaciones avanzadas y de scroll |
| **Lucide React** | Iconos (SVG, sin emojis) |
| **Lenis** | Scroll suave |
| **Zod** | Validación compartida entre formulario y servidor |
| **libSQL / Turso** | Base de datos. SQLite en un archivo en tu equipo; alojado en Turso en producción |
| **Vercel Blob** | Imágenes subidas desde el panel, solo en producción |
| **bcryptjs + jose** | Contraseñas cifradas y sesiones firmadas |

## Cómo correrlo

**Requisito: Node 22.5 o superior** (`node -v`). Si tienes una versión menor, descárgala de [nodejs.org](https://nodejs.org).

```bash
npm install
```
```bash
npm run dev
```

Luego abrir http://localhost:3000 (la landing) o http://localhost:3000/admin (el panel).

En producción la landing y el panel viven en dominios separados (`dominio.com` y
`admin.dominio.com`): ver [docs/despliegue-vercel.md](docs/despliegue-vercel.md).

> ⚠️ **Ejecuta `npm install` cada vez que bajes cambios** (`git pull`). Si alguien agregó una
> librería y tú no la instalas, verás un error del tipo *"Module not found: Can't resolve ..."*.

No hace falta crear la base de datos: se genera sola la primera vez que arranca el servidor, con
un usuario de prueba y contenido de ejemplo definidos en
[`seed.ts`](src/server/database/migrations/seed.ts). Tampoco hace falta el archivo `.env`: en
desarrollo las sesiones usan un secreto fijo de respaldo. En producción **sí** es obligatorio
definir `SESSION_SECRET`, o el servidor se niega a arrancar.

| Comando | Qué hace |
|---|---|
| `npm install` | Instala o actualiza las dependencias |
| `npm run dev` | Servidor de desarrollo con recarga automática |
| `npm run build` | Compila para producción |
| `npm start` | Sirve la versión compilada |
| `npm run lint` | Revisa el código con ESLint |
| `npm run typecheck` | Verifica los tipos de TypeScript |

## Trabajo en equipo

Varias personas tocan el proyecto a la vez, así que conviene seguir estas reglas:

1. **Antes de empezar**: `git pull` y después `npm install`.
2. **Avisa qué archivos vas a tocar.** Los choques feos no vienen de editar la misma línea, sino de
   que dos personas reescriban el mismo módulo por su cuenta.
3. **Antes de subir**, corre estos dos comandos. Si alguno falla, el proyecto no compila y a tus
   compañeros les va a aparecer la página congelada en la versión anterior:
   ```bash
   npm run typecheck
   ```
   ```bash
   npm run lint
   ```
4. **Después de resolver un conflicto**, vuelve a correrlos. Un merge puede dejar medio módulo con
   una versión y medio con otra, y eso compila mal aunque Git diga que todo está resuelto.

## Estructura del proyecto

```
ugb-plus/
├── public/
│   ├── images/
│   │   ├── branding/        ← Logos e imágenes para compartir subidas desde el panel
│   │   ├── courses/         ← Imágenes de cursos (subidas desde el admin)
│   │   ├── events/          ← Imágenes de eventos
│   │   └── news, announcements, placeholders/
│   └── icons/  y  fonts/
│
├── src/
│   ├── proxy.ts                   ← Protege /admin: sin sesión, redirige al login
│   │
│   ├── app/
│   │   ├── (public)/              ← Sitio público
│   │   │   ├── layout.tsx         ← Header + Footer + scroll suave
│   │   │   ├── page.tsx           ← Landing (todas las secciones)
│   │   │   ├── eventos/           ← Todos los eventos y su detalle
│   │   │   ├── cursos/            ← Detalle de cursos
│   │   │   ├── noticias/          ← Noticias y su detalle
│   │   │   ├── anuncios/          ← Avisos públicos
│   │   │   └── gracias/           ← Confirmación tras enviar el formulario
│   │   ├── admin/
│   │   │   ├── login/             ← Inicio de sesión
│   │   │   └── (panel)/           ← Panel, ya autenticado
│   │   │       ├── page.tsx       ← Resumen
│   │   │       ├── cursos/        ← Listado, nuevo, editar
│   │   │       ├── eventos/       ← Listado, nuevo, editar
│   │   │       ├── noticias/      ← Listado, nuevo, editar
│   │   │       ├── anuncios/      ← Listado, nuevo, editar
│   │   │       └── configuracion/ ← Contacto público
│   │   ├── api/leads/route.ts     ← Recibe las solicitudes de contacto
│   │   ├── layout.tsx             ← Fuente, metadatos y <html>
│   │   ├── not-found.tsx          ← Página 404
│   │   └── globals.css
│   │
│   ├── components/
│   │   ├── public/
│   │   │   ├── layout/            ← Header, Navbar, MobileMenu, Footer, Logo, AnnouncementBar, BackLink
│   │   │   ├── hero/              ← Hero, HeroFeaturedCourse
│   │   │   ├── courses/           ← CourseCard, CourseGrid, CourseFilters, CourseDetail
│   │   │   ├── events/            ← EventCarousel, EventSlide, EventsExplorer, EventListCard, EventStatus, RegisterLink
│   │   │   ├── news/              ← NewsCard (la comparten la portada y /noticias)
│   │   │   ├── contact/           ← ContactForm, SpecialistCard
│   │   │   ├── sections/          ← About, Stats, Services, Audience, Courses, Events, News, Contact (sobre Section)
│   │   │   └── motion/            ← SmoothScroll (Lenis + GSAP), Reveal
│   │   ├── admin/
│   │   │   ├── layout/            ← AdminShell, AdminSidebar, PageHeader
│   │   │   ├── auth/              ← LoginForm
│   │   │   ├── courses/           ← CourseForm, CourseTable, DeleteCourseButton
│   │   │   ├── events/            ← EventForm, EventTable, DeleteEventButton
│   │   │   ├── publications/      ← Formularios y listados de noticias y anuncios
│   │   │   ├── settings/          ← Contacto, portada, identidad y aviso destacado
│   │   │   ├── dashboard/         ← StatCard
│   │   │   └── ui/                ← ImageUpload, Switch, FlashMessage, ConfirmDeleteButton,
│   │   │                            SubmitButton, FormActions, FormError, ListItems
│   │   └── ui/                    ← Button, GlowButton, Input, PhoneInput, Textarea, Select, Combobox,
│   │                                Field, Badge, Modal
│   │
│   ├── server/                    ← Todo lo que solo corre en el servidor
│   │   ├── auth/                  ← session, session-token, dal, password
│   │   ├── database/
│   │   │   ├── connection.ts      ← Conexión SQLite
│   │   │   ├── transaction.ts     ← Envoltorio para transacciones
│   │   │   ├── migrations/        ← Migraciones + datos iniciales
│   │   │   └── repositories/      ← Consultas de cursos, eventos, noticias, avisos y usuarios
│   │   ├── actions/               ← Server Actions del admin (crear, editar, borrar)
│   │   ├── forms.ts               ← Utilidades comunes de las acciones (validar, responder errores)
│   │   └── storage/uploads.ts     ← Subida de imágenes
│   │
│   ├── schemas/                   ← Zod: auth, brand, course, event, landing, lead, publication,
│   │                                settings, user (+ shared: reglas comunes)
│   ├── types/                     ← course, event, form, lead, publication, user
│   ├── constants/                 ← site, routes, admin-nav, course-categories,
│   │                                services, audiences, stats, team, countries, country-phone
│   ├── hooks/                     ← useActiveSection, useScrollToSection, useEscapeKey, useIsClient,
│   │                                useSlugField
│   ├── lib/                       ← utils, dates, events, text, gsap, image-rules, phone,
│   │                                lead-email, lead-interest
│   └── styles/                    ← variables, animations, public
│
└── legacy/                        ← Proyecto anterior (Express + HTML/CSS/JS), solo referencia
```

## Cómo funciona por dentro

**El sitio público lee de la base de datos.** Los cursos, eventos, noticias, anuncios y datos de
contacto salen de lo que haya en el panel. El recorrido siempre es el mismo:

```
página  →  server/database/repositories/  →  SQLite
```

**El panel escribe con Server Actions.** Los formularios del admin no llaman a una API: envían sus
datos a una función del servidor en `server/actions/`, que valida con el esquema Zod correspondiente
y, si todo está bien, guarda y refresca las páginas afectadas.

**La sesión se revisa en dos sitios.** [`proxy.ts`](src/proxy.ts) mira la cookie y redirige al login
si no hay sesión; además, cada página y cada acción del panel llaman a `requireSession()`, que
comprueba contra la base de datos. La primera capa es rápida, la segunda es la que de verdad manda.

**Las imágenes las renombra el servidor.** Cuando subes una imagen desde el panel, se guarda en
`public/images/` con un nombre generado automáticamente: el nombre original podría traer caracteres
raros o rutas. Todo pasa por [`uploads.ts`](src/server/storage/uploads.ts), así que el día que el
proyecto se publique en un sitio sin disco permanente basta con reescribir ese único archivo.

## Sistema de diseño

Los tokens viven en [`src/styles/variables.css`](src/styles/variables.css) y Tailwind genera sus utilidades (`bg-ink`, `text-muted`, `shadow-hard`…).

| Token | Valor | Uso |
|---|---|---|
| `--color-cyan` / `--color-violet` / `--color-coral` | `#12c2e9` `#c471ed` `#f64f59` | Degradado de marca |
| `--color-ink` | `#000120` | Texto principal y fondos oscuros |
| `--color-paper` / `--color-surface` | `#f9f9f9` / `#ffffff` | Fondos |
| `--color-muted` | `#5b6070` | Texto secundario (6:1 de contraste) |
| `--color-violet-deep` | `#7c3daf` | Acento para textos y enlaces |

Dos utilidades propias: `bg-brand` (degradado de fondo) y `text-gradient` (degradado para títulos grandes, con una variante más oscura para que contraste sobre blanco).

## Accesibilidad

- Contraste verificado: todos los pares de color cumplen WCAG AA (4.5:1); el degradado de texto solo se usa en títulos grandes.
- Áreas táctiles de 44px o más en botones, enlaces y campos.
- Formulario con etiquetas visibles, errores junto al campo, `aria-invalid` y foco automático en el primer campo con problema.
- Modal con `role="dialog"`, cierre con Escape, foco atrapado dentro y devuelto al botón que lo abrió.
- Toda imagen subida desde el panel exige una descripción: la leen quienes usan lector de pantalla.
- Enlace "Saltar al contenido" y anillo de foco visible en toda la página.
- Respeta `prefers-reduced-motion`: desactiva el scroll suave y las animaciones.

## Rutas

### Públicas

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Landing |
| GET | `/eventos` | Todos los eventos, con pestañas Próximos / Pasados y filtro por tipo |
| GET | `/eventos/[slug]` | Detalle de un evento visible |
| GET | `/cursos/[slug]` | Detalle de un curso visible |
| GET | `/noticias` · `/noticias/[slug]` | Noticias publicadas y su detalle |
| GET | `/anuncios` | Avisos publicados |
| GET | `/gracias` | Confirmación tras enviar el formulario |
| POST | `/api/leads` | Recibe y valida una solicitud de contacto |

### Panel admin

Todas piden sesión iniciada, menos el login.

| Ruta | Descripción |
|---|---|
| `/admin/login` | Inicio de sesión |
| `/admin` | Resumen con las cifras del panel |
| `/admin/cursos` · `/nuevo` · `/[id]/editar` | Administrar cursos |
| `/admin/categorias` · `/nueva` · `/[id]/editar` | Crear y ordenar las categorías de los cursos |
| `/admin/eventos` · `/nuevo` · `/[id]/editar` | Administrar eventos |
| `/admin/noticias` · `/nuevo` · `/[id]/editar` | Administrar noticias |
| `/admin/anuncios` · `/nuevo` · `/[id]/editar` | Administrar avisos públicos |
| `/admin/configuracion` | Contacto, portada, identidad y aviso destacado (**solo rol admin**) |
| `/admin/usuarios` · `/nuevo` · `/[id]/editar` | Administrar usuarios (**solo rol admin**) |
| `/admin/solicitudes` | Bandeja de mensajes del formulario de contacto |

Los anuncios publicados pueden programarse con inicio y fin en horario de El Salvador. Solo los
anuncios activos aparecen en `/anuncios`. En la franja superior se muestra el elegido en
Configuración; si no está activo, aparece el activo más reciente. Configuración también permite
editar correo, WhatsApp, dirección, horario, mapa, redes sociales, textos, botones y cifras de la
portada, logo, descripción del sitio e imagen para compartir. Para emitir la imagen social como URL
absoluta hay que completar la URL pública del sitio. El sitio sigue marcado como no indexable
mientras está en pruebas.

### Roles

| Rol | Cursos, eventos, noticias y anuncios | Usuarios y configuración |
|---|---|---|
| **Administrador** | ✅ | ✅ |
| **Editor** | ✅ | ❌ no ve la sección |

A un editor se le oculta Usuarios del menú y, si escribe la dirección a mano, se le devuelve al
resumen. Hay tres candados pensados para que nadie se quede fuera del panel sin querer: no puedes
quitarte el rol de admin a ti mismo, no puedes desactivar ni eliminar tu propia cuenta, y siempre
tiene que quedar al menos un administrador activo.

Desactivar una cuenta la conserva pero le cierra el paso: no puede iniciar sesión y, si la tenía
abierta, se le cierra en la siguiente página que abra.

## Hoja de ruta

- [x] Landing en Next.js 16 con la arquitectura definida
- [x] Sistema de diseño en tokens + componentes de UI reutilizables
- [x] Animaciones con Motion, GSAP y scroll suave con Lenis
- [x] Formulario validado con Zod (cliente y servidor) + página de gracias
- [x] Base de datos, migraciones y repositorios (`src/server/database/`)
- [x] Panel admin: login, CRUD de cursos, eventos y banners (los banners se retiraron después)
- [x] La landing lee cursos y eventos desde la base de datos
- [x] Usuarios del panel, con roles y control de acceso por rol
- [x] Guardar las solicitudes de contacto en la base de datos y verlas en el panel
- [x] Tipos de eventos Cohortes y Empresas, además de Masterclass, Taller, Webinar y Conferencia
- [x] Panel de Noticias, Anuncios y Configuración de contacto, portada e identidad
- [x] Programación y selección del anuncio de la franja superior
- [x] Páginas de detalle: `/cursos/[slug]`, `/noticias/[slug]`, `/eventos/[slug]`
- [x] Categorías de cursos administrables desde el panel, sin tocar código
- [x] Sección de últimas noticias en la portada, con enlace al listado completo
- [ ] Limpiar la tabla `eventos`, que quedó sin uso tras unificar el módulo en la 0.7.0
- [ ] Cargar logo oficial y textos definitivos; completar URL pública y preparar sitemap/robots antes de publicar
- [x] Confirmar con el cliente las cifras de la landing

<details>
<summary><b>Troubleshooting</b></summary>

**Hice `git pull` pero los cambios no se ven en mi página**
Casi siempre es que el proyecto no compila: Next sigue sirviendo la última versión que le funcionó.
Corre `npm run typecheck` para ver el error de verdad. Pasa sobre todo después de un merge, cuando
media parte del código quedó con una versión y la otra media con otra.

**Module not found: Can't resolve 'bcryptjs' (o jose, zod...)**
Bajaste código nuevo pero no instalaste las dependencias. Ejecuta `npm install` y vuelve a arrancar.

**`npm install` falla con `gyp ERR!` o pide Visual Studio**
Ya no debería pasar: el proyecto usa el SQLite incluido en Node y no compila nada.
Si lo ves, tu `node_modules` es viejo. Borra esa carpeta, haz `git pull` y vuelve a instalar.

**Dice que falta Node 22.5 o aparece `Cannot find module node:sqlite`**
Tu versión de Node es muy antigua. Comprueba con `node -v` e instala Node 22 LTS o superior.

**Aparece "SQLite is an experimental feature"**  *(ya no debería salir)*
Es normal y no afecta nada: así marca Node su módulo de SQLite en la versión 22.

**`no such table: eventos` (o cursos)**
El servidor tenía la base de datos abierta desde antes de que existiera esa tabla. Páralo con
`Ctrl + C` y arráncalo otra vez.

**No puedo entrar al panel / se me cierra la sesión sola**
Borra la carpeta `database/data` y reinicia el servidor: se vuelve a crear con el usuario de prueba.
Ojo, esto borra también los cursos y eventos que hayas creado.

**El puerto 3000 ya está en uso (`EADDRINUSE`)**
Hay otro servidor corriendo. Ciérralo con `Ctrl + C` en su terminal, o usa otro puerto:
`npm run dev -- -p 3001`.

**`npm run typecheck` se queja de una ruta nueva que sí existe**
Errores del tipo *"does not satisfy the constraint 'AppRoutes'"*. Next genera esa lista al compilar,
y todavía no conoce tu página. Arranca `npm run dev` y abre la ruta una vez; luego vuelve a
intentarlo.

**Las animaciones no se ven**
Si tu sistema tiene activado "reducir movimiento", la página las desactiva a propósito.
</details>

## Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.9.1 | 2026-11-16 | La portada estrena una sección con las últimas noticias; su tarjeta se comparte con el listado de /noticias |
| 0.9.0 | 2026-11-16 | Listo para Vercel: la base de datos pasa a libSQL/Turso, las imágenes a Vercel Blob y la primera cuenta del panel sale de variables de entorno en lugar de estar escrita en el código. Las fechas se guardan siempre en hora de El Salvador, ya no en la del servidor |
| 0.8.0 | 2026-11-04 | El formulario de contacto guarda las solicitudes en la base de datos (antes se perdían) y el panel estrena su bandeja para atenderlas |
| 0.7.0 | 2026-10-22 | Administración de banners y de usuarios del panel, con roles (admin / editor) y acceso restringido por rol; se unifica el módulo de eventos, que había quedado partido en dos tras un merge |
| 0.6.0 | 2026-10-08 | Evento destacado con banner, hora y botón de inscripción; primer evento real publicado |
| 0.5.0 | 2026-10-08 | Eventos administrables desde el panel, ahora con fecha, lugar y enlace de inscripción |
| 0.4.1 | 2026-10-01 | Se cambia better-sqlite3 por el SQLite incluido en Node: ya no hace falta compilar nada al instalar |
| 0.4.0 | 2026-10-01 | Panel admin: login con sesión segura, base de datos SQLite con migraciones y CRUD de cursos con subida de imágenes; la landing lee los cursos de la base |
| 0.3.0 | 2026-10-01 | Migración a Next.js 16 + TypeScript + Tailwind 4; landing rediseñada con Motion, GSAP y Lenis; formulario validado con Zod |
| 0.2.0 | 2026-09-23 | Login del admin con JWT + bcrypt (proyecto anterior) |
| 0.1.0 | 2026-09-23 | Reestructuración en backend Express + frontend modular (proyecto anterior) |

---
© 2026 UGB Plus · Universidad Gerardo Barrios
