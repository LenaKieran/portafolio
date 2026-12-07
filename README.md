# Portafolio · Luisen Moro

Sitio estático de una página (`index.html`). No necesita build, framework ni base de datos.

## 1. Subirlo a GitHub
1. Descarga esta carpeta (`index.html`, `README.md`, `CLAUDE.md`, `.gitignore`) a tu computadora, por ejemplo en `~/portafolio`.
2. En GitHub crea un repositorio nuevo: **New repository** → nombre `portafolio` → sin README → **Create**.
3. En la terminal (Warp):
   ```bash
   cd ~/portafolio
   git init
   git add .
   git commit -m "Portafolio v3"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/portafolio.git
   git push -u origin main
   ```

## 2. Abrirlo en Claude Code
```bash
cd ~/portafolio
claude
```
Claude Code lee `CLAUDE.md` con las reglas del proyecto (estilo, idioma, no inventar métricas). Pídele cambios en español, por ejemplo: "cambia el titular del cierre" o "agrega un caso nuevo a sistemas". Para publicar: `git add . && git commit -m "..." && git push`.

## 3. Desplegar en Vercel
1. Entra a vercel.com con tu cuenta de GitHub.
2. **Add New… → Project** → importa el repo `portafolio`.
3. Framework Preset: **Other**. Build Command: vacío. Output Directory: vacío (o `.`).
4. **Deploy**. En un minuto tienes `portafolio-xxx.vercel.app`.
5. Cada `git push` a `main` vuelve a publicar solo.

### Dominio propio (opcional)
Vercel → tu proyecto → **Settings → Domains** → agrega, por ejemplo, `luisenmoro.com` y sigue los registros DNS que te indica en tu proveedor de dominio.

## 4. Supabase (solo si guardas datos)
Hoy el sitio no guarda nada: el contacto es por correo, WhatsApp y LinkedIn. Supabase hace falta solo si agregas algo como un formulario de contacto. En ese caso:
1. En Supabase crea un proyecto y una tabla `contact_messages` (`id`, `created_at`, `name`, `email`, `message`).
2. Activa **RLS** y crea una política que permita solo `insert` al rol `anon` (nadie puede leer desde el navegador).
3. Copia la **Project URL** y la **anon public key** (Settings → API). Nunca uses la `service_role` key en el sitio.
4. Pídele a Claude Code: "agrega un formulario de contacto que guarde en la tabla contact_messages de Supabase usando supabase-js desde CDN". La anon key puede ir en el HTML porque RLS la limita a insertar.
5. Lee los mensajes en el panel de Supabase (Table Editor).
