# Web corporativa - Chatarras y Metales Comarca de Medina

Diseño y desarrollo de la web de un gestor autorizado de residuos industriales en Salamanca, orientada a captar clientes entre talleres e industria. Presenta sus servicios y facilita el contacto.

Web en vivo: https://www.chatarrasmedina.es

> El código es privado; aquí documento qué hace el proyecto y cómo está construido.

## Capturas

Página principal:

![Página principal](docs/Hero.png)

Servicios:

![Servicios](docs/Servicios.png)

## El proyecto

La empresa gestiona residuos industriales y necesitaba una web comercial que explicara con claridad sus servicios y generara contacto con clientes potenciales. El sitio se organiza en torno a sus líneas de negocio:

- Gestión de baterías de plomo.
- Recogida de chatarra y metales.
- CAT (Centro Autorizado de Tratamiento) de vehículos fuera de uso.

## Lo que construí

- Web corporativa con página principal y secciones por servicio y por sector (talleres, industria, agricultura), pensada para captación de clientes.
- Llamadas a la acción claras (solicitar recogida, llamar) y botón de WhatsApp para contacto directo.
- Sección de legalidad para transmitir confianza (gestor autorizado, trazabilidad).

## Enfoque técnico

- SEO trabajado con React Helmet: títulos, descripciones, Open Graph y Twitter Card por página, más metadatos de geolocalización (negocio local en Salamanca) para posicionar en búsquedas de la zona.
- Interfaz con componentes reutilizables y diseño responsive.
- Build estático: el sitio se compila a archivos estáticos, rápido y fácil de alojar.

## Stack

- React + TypeScript
- Vite
- Tailwind CSS + shadcn/ui
- React Router
- React Helmet (SEO y metaetiquetas)
