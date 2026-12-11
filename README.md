# UTP Prioriza · v2.1

Asistente académico para organizar tareas y tiempo. App web instalable (PWA), sin servidor.

**Novedades v2.1 / What's new**
- Idioma **Español / Runasimi (quechua)** — selector en la pantalla de ingreso, en la barra superior y en Ajustes.
- **Registro con usuario y contraseña** la primera vez; las siguientes veces entra directo. Se puede cerrar sesión en Ajustes.
- **Instalable como app** (celular o computadora) y funciona sin conexión.

## Publicar en GitHub (sin comandos)
1. Entra a https://github.com/new, crea un repositorio público llamado `utp-prioriza`.
2. Pulsa **uploading an existing file** y arrastra TODO el contenido de esta carpeta (incluida la carpeta `icons`). Pulsa **Commit changes**.
3. Ve a **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. En 1–2 minutos tu app estará en `https://TU-USUARIO.github.io/utp-prioriza/`.

### Con comandos (Git)
```bash
git init && git add . && git commit -m "UTP Prioriza v2.1"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/utp-prioriza.git
git push -u origin main
```
Luego activa Pages como en el paso 3.

## Instalar como app
- **Android (Chrome):** abre el enlace → menú ⋮ → *Instalar app* (o el botón *Instalar app* en Ajustes).
- **iPhone (Safari):** Compartir → *Añadir a pantalla de inicio*.
- **Computadora (Chrome/Edge):** icono de instalar en la barra de direcciones.
- Para un **APK** de Android: pega el enlace de GitHub Pages en https://www.pwabuilder.com

## Editar el quechua
Todas las traducciones están en `i18n-qu.js` (texto en español → quechua). Lo que no esté ahí se muestra en español. La traducción es inicial: conviene que la revise un hablante nativo. Los meses se muestran en español.

## Seguridad: qué es y qué no es la cuenta
El usuario y la contraseña se guardan **solo en el navegador de este dispositivo** (la contraseña como hash PBKDF2, nunca en texto plano). Sirve para separar el acceso en un dispositivo compartido, pero **no es una cuenta en la nube**: no se sincroniza entre dispositivos y quien tenga acceso al navegador puede borrar los datos del sitio. Para cuentas reales con sincronización haría falta un servidor (por ejemplo Firebase o Supabase).

## Archivos
`index.html` (app) · `i18n-qu.js` (quechua) · `sw.js` (offline) · `manifest.webmanifest` + `icons/` (instalación)
