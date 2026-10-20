# FILMATCH — instaladores

Aquí solo se publican los instaladores de FILMATCH, sin código fuente:

- **PC (Windows)**: `FILMATCH-Setup-<versión>.exe`, en las Releases `desktop-v<versión>`.
- **Android**: `FILMATCH-<versión>.apk`, en las Releases `mobile-v<versión>`.

La app comprueba sola si hay una versión nueva (al iniciar sesión y desde
Ajustes → Buscar actualizaciones) y la instala con un clic. Antes de ejecutar
nada verifica que el SHA-256 del fichero descargado coincide con el que
publica la cuenta principal; si no coincide, lo borra y no instala.

Cada Release lleva el SHA-256 de su fichero en las notas, por si quieres
comprobarlo a mano:

```powershell
Get-FileHash .\FILMATCH-Setup-2.1.0.exe -Algorithm SHA256
```
