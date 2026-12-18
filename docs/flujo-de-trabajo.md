# Flujo de trabajo con Git

## Ramas (GitHub Flow)
- `main`: siempre estable. Solo recibe cambios por Pull Request.
- Una rama por tarea, que se borra al fusionarla:
  `feature/<tema>`, `fix/<tema>`, `refactor/<tema>`, `docs/<tema>`, `chore/<tema>`
- Nombres en minúscula, con guiones, sin tildes ni ñ.

## Commits (Conventional Commits, en español)
`<tipo>(<alcance>): <descripción en imperativo y minúscula>`

| Tipo | Cuándo |
|---|---|
| feat | funcionalidad nueva |
| fix | corrección de error |
| refactor | cambio interno sin cambiar comportamiento |
| test | pruebas |
| docs | documentación |
| chore | configuración, dependencias |
| ci | integración continua |

Ejemplo: `feat(seguridad): agregar login con JWT`

## Ciclo de trabajo
1. `git switch main && git pull`
2. `git switch -c feature/mi-tarea`
3. Commits pequeños que compilen.
4. `git push -u origin feature/mi-tarea`
5. Pull Request hacia `main`, con título en formato Conventional Commits.
6. Squash and merge y borrar la rama.

## Versiones
SemVer `MAJOR.MINOR.PATCH`, con etiquetas `v0.x.y` mientras esté en construcción.

## Nunca se sube
`.env`, claves, tokens, `target/`, `node_modules/`, `dist/`.
