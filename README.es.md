# Mente que Sana · Sitio del retiro vivencial

🇬🇧 [English](README.md) · 🇪🇸 Español

Sitio web del retiro **Mente que Sana** en el Valle Sagrado, Cusco (Perú): dos días de psiconeuroinmunología, neurociencia y sabiduría andina. El sitio presenta el programa, las sedes, el calendario de fechas y los precios, y convierte visitas en contactos por formulario y WhatsApp.

> *"El pensamiento que te enferma también puede sanarte."*

## Funcionalidades

- **Inicio** narrativo: hero, manifiesto, introducción científica, contador de cupos, testimonios y llamada a la acción.
- **Experiencia:** línea de tiempo del programa y lo que incluye.
- **Sedes** con página por sede (`/sedes/:slug`); la ruta antigua `/lugar` redirige a `/sedes/urubamba`.
- **Calendario** de fechas, con opción de medio día.
- **Precios** y **comunidad**.
- **Contacto:** formulario reactivo, tarjeta de WhatsApp y mapa de ubicación.
- **Bilingüe** español/inglés con un servicio propio de idioma (`core/i18n`).
- **SSR y prerenderizado:** las rutas principales se generan como HTML estático en el build.

## Stack

| Capa | Tecnología |
|---|---|
| Framework | Angular 20 (standalone) + Angular SSR |
| Estilos | SCSS con tokens (`_variables`, `_mixins`, `_typography`), diseño 100 % propio sin librerías de UI |
| Animaciones | Angular Animations (transiciones de ruta y microinteracciones) |
| Formularios | Reactive Forms |
| Despliegue | GitHub Actions → FTP a Hostinger |

### Identidad visual

Estética **Tierra Viva**. Tipografías: Cormorant Garamond (titulares), Cinzel (subtítulos), Lato (cuerpo) y Space Mono (etiquetas, precios y datos). La paleta vive en `src/styles/_variables.scss` y también se expone como variables CSS en `:root`.

## Estructura

```text
src/app/
├── core/components/      # navbar, footer
├── core/i18n/            # servicio de idioma y textos ES/EN
├── features/             # home, experience, sedes, place, calendar, pricing, community, contact
└── shared/               # componentes, directivas y animaciones reutilizables
```

## Desarrollo local

```bash
npm install
npm start                       # http://localhost:4200
npm run build                   # build con SSR y prerender
npm run serve:ssr:mente-que-sana
```

## Despliegue

Cada push a `master` ejecuta `.github/workflows/deploy.yml`, que compila el sitio y lo sube por FTP a Hostinger.

---

Desarrollado por [Juan Diego Huamán](https://www.linkedin.com/in/juandiegohuaman/) · [NeoWeb](https://neoweb.website)
