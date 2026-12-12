Moonlight TV 1.6.36 – "Can't save settings" fix for LG webOS

English | Español

English
Problem

When Moonlight TV 1.6.36 is installed on an LG webOS TV with webOS Dev Manager, it shows:

Can't save settings. Can't find a writable directory to save settings

Settings and pairing data may be lost every time the app is closed.

Cause
The app folder /media/developer/apps/usr/palm/applications/com.limelight.webos is owned by root.
It does not contain the conf and cache folders the app needs.
The Dev Manager session runs as the user prisoner (not root), so Moonlight cannot create them.
Fix

The IPK in this repository is the official Moonlight TV 1.6.36 package with only two empty folders added: conf and cache (mode 0777) inside the app directory. The binary, libraries and metadata are untouched.

Note: the ar headers of the IPK must keep the exact layout of the original package, otherwise Dev Manager fails with Failed to extract package. The included script takes care of that.

Download

Get the IPK from the Releases page.

File: com.limelight.webos_1.6.36_arm_fixed.ipk
SHA-256: 776ab6e07d56605f2464fe6ec274bb2664ce673fafe32a8466345ed1ac28b9b6
Install
Uninstall the current Moonlight from webOS Dev Manager.
Install com.limelight.webos_1.6.36_arm_fixed.ipk.
Open Moonlight, change a setting, close the app and open it again. If the error is gone and the setting persists, it worked.
Build it yourself (optional)

Download the original package from https://repo.webosbrew.org/apps/com.limelight.webos/ and run:

python fix_moonlight_ipk.py com.limelight.webos_1.6.36_arm.ipk

It needs only Python 3 and works on Windows, Linux and macOS. The output is structurally the same package, but not byte-identical to the IPK in the release (compression and timestamps differ), so its hash will be different.

Tested

Installed with webOS Dev Manager on one LG webOS TV (older model): the error is gone and settings are saved. Other TVs have not been tested. Feedback is welcome in the issues.

Credits and license

Moonlight TV is made by mariotaku and contributors and is licensed under GPL-3.0. This repository only redistributes the official 1.6.36 package with two empty folders added, under the same license. It is not affiliated with the Moonlight TV project.

Related discussions: #317, #638, #505.

Español
Problema

Al instalar Moonlight TV 1.6.36 en un TV LG con webOS usando webOS Dev Manager, aparece:

Can't save settings. Can't find a writable directory to save settings

Los ajustes y el emparejamiento pueden perderse cada vez que se cierra la app.

Causa
La carpeta de la app /media/developer/apps/usr/palm/applications/com.limelight.webos pertenece a root.
No contiene las carpetas conf y cache que la app necesita.
La sesión de Dev Manager se ejecuta como el usuario prisoner (no root), así que Moonlight no puede crearlas.
Solución

El IPK de este repositorio es el paquete oficial de Moonlight TV 1.6.36 con solo dos carpetas vacías añadidas: conf y cache (permisos 0777) dentro del directorio de la app. El binario, las librerías y los metadatos no se tocan.

Nota: las cabeceras ar del IPK deben conservar exactamente el formato del paquete original, si no Dev Manager da Failed to extract package. El script incluido lo respeta.

Descarga

Descarga el IPK desde la página de Releases.

Archivo: com.limelight.webos_1.6.36_arm_fixed.ipk
SHA-256: 776ab6e07d56605f2464fe6ec274bb2664ce673fafe32a8466345ed1ac28b9b6
Instalación
Desinstala el Moonlight actual desde webOS Dev Manager.
Instala com.limelight.webos_1.6.36_arm_fixed.ipk.
Abre Moonlight, cambia un ajuste, cierra la app y vuelve a abrirla. Si el error desapareció y el ajuste se conserva, funcionó.
Hazlo tú mismo (opcional)

Descarga el paquete original desde https://repo.webosbrew.org/apps/com.limelight.webos/ y ejecuta:

python fix_moonlight_ipk.py com.limelight.webos_1.6.36_arm.ipk

Solo necesita Python 3 y funciona en Windows, Linux y macOS. El resultado es estructuralmente el mismo paquete, pero no idéntico byte a byte al IPK de la release (cambian la compresión y las fechas), por lo que su hash será distinto.

Probado

Instalado con webOS Dev Manager en un TV LG con webOS (modelo antiguo): el error desapareció y los ajustes se guardan. No se probó en otros TV. Se agradecen comentarios en los issues.

Créditos y licencia

Moonlight TV es obra de mariotaku y colaboradores, bajo licencia GPL-3.0. Este repositorio solo redistribuye el paquete oficial 1.6.36 con dos carpetas vacías añadidas, bajo la misma licencia. No está afiliado al proyecto Moonlight TV.

Discusiones relacionadas: #317, #638, #505.
