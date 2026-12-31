# TintaFold

[Español](#español) · [English](#english)

## Español

Colores, iconos, estados, etiquetas y notas para tus carpetas de Windows 11. Es gratis, funciona sin conexión y todo queda en tu PC. Solo usa internet para avisarte de versiones nuevas, y se puede desactivar.

**[Descargar TintaFold](https://github.com/RenzoTM2705/TintaFold/releases)** · Versión de prueba: [ayuda a probarla](PRUEBAS.md) o [cuenta un problema](https://github.com/RenzoTM2705/TintaFold/issues).

### Instalar
Necesitas Windows 11 de 64 bits. No hacen falta permisos de administrador.

- **Instalador** (`TintaFold_1.3.0_x64-setup.exe`): lo recomendado. Añade TintaFold al clic derecho.
- **Portable** (`TintaFold_1.3.0_x64-portable.zip`): extrae todo el ZIP en una carpeta y abre `tintafold.exe`. No cambia nada de Windows salvo que lo actives en Ajustes.

**Windows puede avisar al abrirlo**, porque TintaFold no tiene firma digital. Si confías en el archivo, elige «Más información» y después «Ejecutar de todas formas». Para comprobar que nadie lo ha cambiado, compara su huella con la publicada en `TintaFold_1.3.0_SHA256.txt`:

```powershell
Get-FileHash .\TintaFold_1.3.0_x64-setup.exe
```

Si tienes activado el Control inteligente de aplicaciones, Windows puede bloquear TintaFold sin darte opción. No te recomendamos desactivarlo solo por TintaFold.

### Usar
1. Pulsa «Añadir carpeta», o haz clic derecho en una carpeta, «Mostrar más opciones», TintaFold.
2. Elige un color, un símbolo o tu propio icono (ICO o PNG). Con «+» añades tus propios símbolos (PNG, SVG o ICO con fondo transparente). Se ve al momento en el Explorador.
3. Ponle estado, prioridad, etiquetas o una nota.

- **Varias a la vez:** selecciónalas con Ctrl o Mayús.
- **Renombrar archivos:** en los detalles de una carpeta o en su clic derecho. Ves cada nombre nuevo antes de aceptar y puedes deshacer el último cambio. No cambia la extensión ni entra en subcarpetas.
- **Buscar duplicados:** en los detalles de una carpeta o en su clic derecho. Encuentra archivos con el mismo contenido en ella y en sus subcarpetas, aunque tengan otro nombre. No borra nada: te los muestra en el Explorador para que decidas.
- **Analizar espacio:** en los detalles de una carpeta o en su clic derecho. Muestra qué subcarpetas y archivos ocupan más; entra en una carpeta para ver qué hay dentro. No borra nada.
- **Ordenar con reglas:** en los detalles de una carpeta o en su clic derecho. Una regla mueve archivos a otra carpeta del mismo disco según su tipo, su nombre o el tiempo sin cambios. Ves cuáles son y los apruebas antes de moverlos; si lo prefieres, una regla puede mover sola los que lleguen después, mientras TintaFold esté abierto. No borra ni reemplaza nada, y puedes deshacerlo desde el historial. Se pausa en esa pantalla o junto al reloj.
- **Volver atrás:** «Restaurar icono original» deja la carpeta como estaba antes de TintaFold.
- **Quitar de la lista:** la carpeta recupera su icono original. Puedes deshacerlo durante 10 segundos.
- **Tus archivos no se tocan** salvo que uses «Renombrar archivos», que solo cambia sus nombres, o las reglas, que solo los cambian de carpeta. Para el icono, Windows usa un archivo oculto (`desktop.ini`) dentro de la carpeta. Lo demás se guarda fuera de ella.
- **Al cerrar la ventana**, TintaFold queda junto al reloj. Para salir del todo: clic derecho en su icono, «Salir». Se cambia en Ajustes.

### Copia de seguridad
En Ajustes, «Guardar una copia» crea un archivo con tu lista, estados, etiquetas, notas, iconos, reglas y ajustes. **No incluye los archivos de tus carpetas.** El archivo no está cifrado: guárdalo donde guardarías tus notas.

«Restaurar una copia» sustituye lo que haya en TintaFold y vuelve a poner los iconos. Antes guarda lo actual, para que puedas recuperarlo con «Restaurar una automática». Si alguna carpeta está ahora en otro sitio, TintaFold te deja indicar dónde. Las reglas vuelven en pausa hasta que las reanudes.

### Límites
- TintaFold aparece en «Mostrar más opciones», no en el primer menú: Windows reserva ese lugar a programas firmados.
- El menú de la portable admite hasta 15 carpetas a la vez y muestra los 15 primeros estados. Desde la ventana no hay ese límite.
- Un icono personalizado sustituye la vista previa del contenido de la carpeta.
- No se pueden personalizar discos completos ni carpetas de Windows o de programas.
- Las reglas solo miran los archivos de la carpeta elegida, no los de sus subcarpetas. Las automáticas necesitan un disco NTFS o ReFS, lo normal en Windows.
- Si mueves una carpeta a otro disco, indica a TintaFold dónde está.
- Para que el icono se vea en otra PC, activa antes «Guardar el icono dentro de cada carpeta».

### Actualizar
- **Instalador:** TintaFold te avisa de cada versión nueva; pulsa «Actualizar». Desde la 1.3.0 o anteriores, descarga y abre el nuevo. Siempre conserva tus datos.
- **Portable:** sal de TintaFold y sustituye `tintafold.exe`. No borres `portable.txt` ni la carpeta `data`.

### Quitar TintaFold
- **Instalado:** Configuración de Windows, Aplicaciones, Aplicaciones instaladas, TintaFold, Desinstalar. Te pregunta si quieres devolver los iconos originales.
- **Portable:** restaura los iconos que no quieras conservar, desactiva en Ajustes el menú y el inicio con Windows, sal y borra la carpeta.

## English

Colors, icons, statuses, tags and notes for your Windows 11 folders. It is free, works offline and keeps everything on your PC. It only goes online to tell you about new versions, and you can turn that off.

**[Download TintaFold](https://github.com/RenzoTM2705/TintaFold/releases)** · Test version: [help test it](PRUEBAS.md#english) or [report a problem](https://github.com/RenzoTM2705/TintaFold/issues).

### Install
You need 64-bit Windows 11. Administrator rights are not required.

- **Installer** (`TintaFold_1.3.0_x64-setup.exe`): recommended. Adds TintaFold to the right-click menu.
- **Portable** (`TintaFold_1.3.0_x64-portable.zip`): extract the whole ZIP into a folder and open `tintafold.exe`. It changes nothing in Windows unless you turn that on in Settings.

**Windows may warn you when you open it**, because TintaFold has no digital signature. If you trust the file, choose "More info" and then "Run anyway". To check that nobody has changed it, compare its hash with the one published in `TintaFold_1.3.0_SHA256.txt`:

```powershell
Get-FileHash .\TintaFold_1.3.0_x64-setup.exe
```

If Smart App Control is on, Windows may block TintaFold without giving you a choice. We do not recommend turning it off just for TintaFold.

### Use
1. Click "Add folder", or right-click a folder, "Show more options", TintaFold.
2. Choose a color, a symbol or your own icon (ICO or PNG). Use “+” to add your own symbols (PNG, SVG or ICO with a transparent background). File Explorer shows it right away.
3. Give it a status, priority, tags or a note.

- **Several at once:** select them with Ctrl or Shift.
- **Rename files:** in a folder's details or its right-click menu. You see every new name before you accept, and you can undo the last change. It never changes the extension or goes into subfolders.
- **Find duplicates:** in a folder's details or its right-click menu. It finds files with the same content in that folder and its subfolders, even if they have different names. It deletes nothing: it shows them in File Explorer so you can decide.
- **Analyze space:** in a folder's details or its right-click menu. It shows which subfolders and files take up the most space; open a folder to see what is inside. It deletes nothing.
- **Sort with rules:** in a folder's details or its right-click menu. A rule moves files to another folder on the same drive based on their type, name or time unchanged. You see which ones and approve them before they move; if you prefer, a rule can move files that arrive later on its own, while TintaFold is open. It never deletes or replaces anything, and you can undo it from the history. Pause it on that screen or next to the clock.
- **Going back:** "Restore original icon" leaves the folder as it was before TintaFold.
- **Remove from list:** the folder gets its original icon back. You can undo it for 10 seconds.
- **Your files are not touched** unless you use "Rename files", which only changes their names, or rules, which only change their folder. For the icon, Windows uses a hidden file (`desktop.ini`) inside the folder. Everything else is stored outside it.
- **When you close the window**, TintaFold stays next to the clock. To quit completely, right-click its icon and choose "Quit". You can change this in Settings.

### Backup
In Settings, "Save a backup" creates a file with your list, statuses, tags, notes, icons, rules and settings. **It does not include the files in your folders.** The file is not encrypted: keep it where you would keep your notes.

"Restore a backup" replaces what is in TintaFold and puts the icons back. It first saves what you have now, so you can get it back with "Restore an automatic one". If a folder is somewhere else now, TintaFold lets you show where it is. Rules come back paused until you resume them.

### Limits
- TintaFold appears under "Show more options", not in the first menu: Windows reserves that place for signed programs.
- The portable version's menu supports up to 15 folders at once and shows the first 15 statuses. The window has no such limit.
- A custom icon replaces the preview of the folder's contents.
- Whole drives and Windows or program folders cannot be customized.
- Rules only check files in the chosen folder, not in its subfolders. Automatic ones need an NTFS or ReFS drive, the usual kind in Windows.
- If you move a folder to another drive, show TintaFold where it is.
- For the icon to show on another PC, first turn on "Save the icon inside each folder".

### Update
- **Installer:** TintaFold tells you about each new version; press “Update”. From 1.3.0 or earlier, download and open the new one. It always keeps your data.
- **Portable:** quit TintaFold and replace `tintafold.exe`. Do not delete `portable.txt` or the `data` folder.

### Remove TintaFold
- **Installed:** Windows Settings, Apps, Installed apps, TintaFold, Uninstall. It asks whether to put the original icons back.
- **Portable:** restore any icons you do not want to keep, turn off the menu and starting with Windows in Settings, quit and delete the folder.
