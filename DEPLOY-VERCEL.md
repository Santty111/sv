# Desplegar en Vercel

Tu proyecto ya está listo para Vercel. Elige **una** de estas formas:

---

## Opción 1: Arrastrar la carpeta (la más rápida)

1. Entra en **[vercel.com](https://vercel.com)** e inicia sesión (o crea cuenta con GitHub/Email).
2. Haz clic en **"Add New..."** → **"Project"**.
3. Arrastra la carpeta **`gds`** (la que contiene `index.html`, los GIFs y `1.mp3`) a la zona de drag & drop.
4. Vercel detectará que es un sitio estático. Pulsa **"Deploy"**.
5. Cuando termine, te dará una URL tipo `https://gds-xxxx.vercel.app`.

---

## Opción 2: Con la terminal (Vercel CLI)

1. Instala Vercel CLI (solo una vez):
   ```bash
   npm i -g vercel
   ```
2. Abre una terminal en la carpeta del proyecto:
   ```bash
   cd "c:\Users\ASUS TUF F15\Desktop\salvame\gds"
   ```
3. Ejecuta:
   ```bash
   vercel
   ```
4. La primera vez te pedirá iniciar sesión en Vercel (en el navegador).
5. Responde a las preguntas:
   - **Set up and deploy?** → Yes
   - **Which scope?** → tu cuenta
   - **Link to existing project?** → No
   - **Project name?** → (Enter para aceptar "gds" o escribe otro nombre)
   - **In which directory is your code?** → ./ (Enter)
6. Para dejarlo en producción:
   ```bash
   vercel --prod
   ```

---

## Opción 3: Con Git (GitHub + Vercel)

1. Crea un repositorio en GitHub y sube el contenido de la carpeta `gds`.
2. En [vercel.com](https://vercel.com): **Add New...** → **Project** → **Import** el repo.
3. Deja el **Framework Preset** en "Other" y **Deploy**. Cada vez que hagas push a GitHub, Vercel desplegará solo.

---

**Importante:** En la carpeta deben estar todos los archivos que usa la página:
- `index.html`
- `vercel.json`
- `output-onlinegiftools (1).gif`
- `2.gif`
- `1.mp3`

Si falta alguno, la página no se verá o no sonará igual que en local.
