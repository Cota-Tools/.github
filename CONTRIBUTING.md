# Cómo contribuir

Gracias por querer mejorar cota. Antes de abrir un pull request, leé esta guía y el `README.md` y el `AGENTS.md` del repositorio.

## Reportar un problema

- Buscá primero si ya existe un issue parecido.
- Usá la plantilla de error o de propuesta. Incluí la URL, el idioma, el navegador y los pasos para reproducirlo.
- Las vulnerabilidades no van en issues: seguí [SECURITY.md](SECURITY.md).

## Preparar el entorno

Cada repositorio de herramienta usa Node 24, pnpm y [`just`](https://github.com/casey/just):

```sh
just setup    # dependencias y hooks de Git
just dev      # servidor local
just verify   # lint, formato, tipos, guardianes y pruebas unitarias
just ci       # build, auditoría SEO, enlaces, E2E con axe y Lighthouse
```

## Cambios

- Una rama por tarea, creada desde `main`.
- Commits con la forma `tipo(alcance): título`, en español: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` o `revert`. El cuerpo va en viñetas con `[FEAT]`, `[FIX]`, `[REFACTOR]`, `[TEST]`, `[SEC]`, `[CHORE]` o `[DOCS]`. El hook `commit-msg` lo verifica.
- Código, identificadores y comentarios en inglés. Documentación y textos de la interfaz en el idioma que corresponda.
- No agregues dependencias sin abrir antes un issue que lo justifique.
- Todo texto visible se traduce a los 12 idiomas. Si no podés traducir uno, dejalo marcado en el pull request.
- `just verify` y `just ci` tienen que pasar antes de pedir revisión.

## Pull requests

- Completá la plantilla: qué cambia, cómo se verificó y el impacto en SEO y accesibilidad.
- Un pull request resuelve un solo tema. Si crece, partilo.
- Quien mantiene el repositorio revisa y hace el merge.

Al participar aceptás el [código de conducta](CODE_OF_CONDUCT.md).
