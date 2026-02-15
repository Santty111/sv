# Subir a GitHub (repositorio "sv")

El repo local ya está creado y con el primer commit. Solo falta crear el repo en GitHub y hacer push.

---

## Pasos

### 1. Crear el repositorio en GitHub

1. Entra en **https://github.com** e inicia sesión.
2. Clic en el **+** (arriba derecha) → **New repository**.
3. **Repository name:** `sv`
4. Deja **Public**.
5. **No marques** "Add a README", "Add .gitignore" ni "Choose a license" (ya tienes contenido).
6. Clic en **Create repository**.

### 2. Conectar y subir desde tu PC

Abre **PowerShell** o **Terminal** en la carpeta del proyecto y ejecuta (cambia `TU_USUARIO` por tu usuario de GitHub):

```powershell
cd "c:\Users\ASUS TUF F15\Desktop\salvame\gds"

git remote add origin https://github.com/TU_USUARIO/sv.git
git branch -M main
git push -u origin main
```

**Ejemplo:** si tu usuario es `gabita`, sería:
```powershell
git remote add origin https://github.com/gabita/sv.git
git branch -M main
git push -u origin main
```

Te pedirá usuario y contraseña. En GitHub ya no se usa contraseña normal; usa un **Personal Access Token**:
- GitHub → Settings → Developer settings → Personal access tokens → Generate new token.
- Marca al menos `repo`.
- Usa ese token como contraseña cuando te pida.

---

Listo. Tu código quedará en **https://github.com/TU_USUARIO/sv**.
