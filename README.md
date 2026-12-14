# Hola Vercel

Primer proyecto de mi ruta para aprender desarrollo web frontend: una página estática desplegada en Vercel, construida con un flujo de trabajo de equipo (ramas, Pull Requests y previews).

**Sitio en producción:** [hola-vercel-cyan.vercel.app](https://hola-vercel-cyan.vercel.app)

## Herramientas

- **Git y GitHub**: control de versiones y repositorio remoto.
- **pnpm**: gestor de paquetes.
- **servor**: servidor local con recarga automática.
- **oxlint**: linter que analiza el código JavaScript y TypeScript en busca de problemas.
- **oxfmt**: formateador de código.
- **Vercel**: despliegue y previews de cada Pull Request.

## Cómo ejecutarlo en local

Necesitas tener instalados Node.js y pnpm.

```bash
git clone git@github.com:orlas135/hola-vercel.git
cd hola-vercel
pnpm install
pnpm run dev
```

El último comando abre el sitio en el navegador y lo recarga cada vez que guardas un cambio.

## Scripts disponibles

| Comando              | Qué hace                                         |
| -------------------- | ------------------------------------------------ |
| `pnpm run dev`       | Levanta el servidor local con recarga automática |
| `pnpm run lint`      | Analiza el código y reporta problemas            |
| `pnpm run lint:fix`  | Aplica las correcciones seguras                  |
| `pnpm run fmt`       | Formatea los archivos del proyecto               |
| `pnpm run fmt:check` | Verifica el formato sin modificar nada           |

## Flujo de trabajo

Cada cambio se hace en una rama propia, se revisa en un Pull Request con su preview de Vercel y, al hacer merge a `main`, se despliega a producción.

## Qué aprendí

- En esta primera parte de la curva de aprendizaje, aprendí cómo puedo empezar a utilizar pnpm como gestor de paquetes que serán utilizadas en mi herramienta.

- Aprendí también cómo puedo desplegar mis aplicaciones en Vercel y cómo trabajr con Pull Requests, realizar cambios en ramas diferentes y fusionar esos cambios
  con la rama principal.

- Por último, aprendí markdown y cómo documentar bien los commits que hago a cada una de las ramas, entre otros comandos útiles de git.
