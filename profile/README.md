# cota

Herramientas web gratuitas para calcular y convertir, en 12 idiomas.
Free web tools to calculate and convert, in 12 languages.

Cada herramienta responde una pregunta concreta en el primer pantallazo: la cifra, su unidad y de dónde sale. Sin cuentas, sin descargas y sin enviar tus datos: el cálculo corre en tu navegador.

## Herramientas

| Herramienta | Qué calcula | Estado |
| :--- | :--- | :--- |
| Hogar | Consumo eléctrico, climatización, solar y materiales de obra | En desarrollo |

Todas se publicarán juntas en `cotakit.com`, una por subdirectorio (`cotakit.com/hogar/`), en español, inglés, portugués, francés, alemán, italiano, neerlandés, japonés, coreano, chino, ruso y turco.

## Cómo trabajamos

- **La respuesta va primero.** El dato con su unidad, la fórmula a la vista y la fuente de cada valor.
- **Funciona sin JavaScript.** El HTML trae el resultado inicial y la tabla; el JavaScript solo agrega la calculadora interactiva.
- **Accesible.** WCAG 2.2 AA en claro y oscuro, verificado en cada cambio con axe y Lighthouse.
- **Privado por diseño.** Sin cuentas ni rastreo propio. Los anuncios, cuando lleguen, piden consentimiento primero.
- **Liviano.** Sitios estáticos con un tope de JavaScript por página.

## Arquitectura

- Un repositorio y un Worker de Cloudflare por herramienta, todos construidos desde la misma base.
- `cota-hub` sirve la raíz del dominio: la portada de la familia, `robots.txt`, `ads.txt` y la política de privacidad común.
- Stack: Astro, React (solo para islas interactivas), Tailwind CSS con tokens cerrados y TypeScript. Pruebas con Vitest, Playwright y Lighthouse CI.

## Repositorios

| Repositorio | Qué es | Visibilidad |
| :--- | :--- | :--- |
| [`.github`](https://github.com/Cota-Tools/.github) | Este perfil y los archivos de comunidad por defecto | Público |
| `cota-base` | Base de la familia: plantilla de sitio estático de SEO programático | Privado |
| `cota-hogar` | Herramienta Hogar | Privado |
| `cota-hub` | Raíz de `cotakit.com` | Privado |

## Contacto

- Seguridad: ver [SECURITY.md](https://github.com/Cota-Tools/.github/blob/main/SECURITY.md).
- Todo lo demás: `hola@cotakit.com`.
