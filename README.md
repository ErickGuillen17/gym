# Mi rutina de gimnasio (PWA)

App web estática, sin cuentas ni servidor. Funciona sin internet una vez instalada.
Los datos viven en el navegador de cada teléfono (localStorage); el respaldo se hace desde **Ajustes → Descargar respaldo**.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La app completa (HTML, CSS y JS en un solo archivo) |
| `manifest.webmanifest` | Nombre, colores e íconos para instalarla |
| `sw.js` | Service worker: cachea la app para uso sin internet |
| `icon-192.png`, `icon-512.png` | Íconos |
| `plantilla-rutina.json` | Formato para cargar una rutina con **Ajustes → Importar archivo** |

## Publicar en GitHub Pages

1. Creá un repositorio nuevo, por ejemplo `gym`. Puede ser público; no contiene datos de nadie.
2. Subí todos los archivos a la raíz de la rama `main` (Add file → Upload files, o `git push`).
3. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. En 1–2 minutos queda en `https://<tu-usuario>.github.io/gym/`. Pages usa HTTPS, que la PWA necesita.

## Instalar en el celular

- **iPhone (Safari):** abrir el enlace → Compartir → *Agregar a inicio*. Usarla siempre desde ese ícono.
- **Android (Chrome):** abrir el enlace → menú ⋮ → *Instalar app*.

En iPhone, Safari puede borrar los datos de sitios que no se usan por un tiempo si se abren desde el navegador; instalada en la pantalla de inicio está mucho mejor protegida. Igual: respaldo cada par de semanas (la app avisa).

## Publicar cambios

Cuando cambiés cualquier archivo, subí también `sw.js` con un valor nuevo en `VERSION` (por ejemplo `gym-v2`), para que los teléfonos descarguen la versión nueva.

## Cargar una rutina

Copiá `plantilla-rutina.json`, editala y abrila desde **Ajustes → Importar archivo**. Un archivo que solo trae `days` reemplaza la rutina y conserva el historial; un respaldo completo (con `sessions`) reemplaza todo.

Campos de cada ejercicio: `sets` (1–10), `lo` y `hi` (rango de repeticiones), `rir` (texto, por ejemplo `"1–2"`), `inc` (cuánto subir de peso al completar el rango), `tip` (nota opcional).

## Siguiente paso posible

Para sincronizar entre dispositivos o que un entrenador/fisio vea el progreso: agregar autenticación y una base de datos (por ejemplo Supabase con Row Level Security por usuario). Ojo: si se guardan datos de salud de pacientes, aplica la Ley 8968 (datos sensibles, consentimiento informado).
