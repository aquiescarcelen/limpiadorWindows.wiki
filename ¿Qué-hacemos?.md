🧹 Introducción
LimpiaWPS es un script en formato .bat y .exe diseñado para eliminar de forma segura WPS Office, 360 Xtreme Browser y RAV Endpoint Protection.
Estos programas suelen instalarse sin consentimiento, consumir recursos, mostrar publicidad o comprometer la privacidad del usuario.

El script es parte del sistema Centinela 3, un conjunto de herramientas gratuitas de protección contra contenido inapropiado y software potencialmente peligroso.

📌 [Descargar ejecutable aquí](https://bit.ly/LimpiadorWindows)
📌 Más herramientas: https://bit.ly/Centinela3

⚙ Requisitos
Para asegurar el funcionamiento correcto del script, se deben cumplir los siguientes requisitos:

✅ Sistema operativo: Windows 7, 8, 10 u 11

🔐 Permisos: Ejecutar como Administrador

📁 Acceso completo a:

Registro de Windows

Carpetas del sistema

Firewall de Windows

Archivo hosts

Nota: Si se ejecuta sin privilegios de administrador, el script mostrará un mensaje de advertencia y se detendrá automáticamente.

🚀 ¿Qué hace el script paso a paso?
Verifica privilegios de administrador.

Detiene procesos activos: wpsupdate.exe, RavAgent.exe, 360XTremeBrowser.exe, etc.

Crea copia de seguridad del archivo hosts.

Desinstala automáticamente los programas (si están instalados).

Elimina carpetas residuales en:

Program Files

AppData

Program Files (x86)

Borra entradas del Registro de Windows.

Agrega reglas de bloqueo al Firewall de Windows.

Modifica el archivo hosts para bloquear dominios de actualización.

Desactiva tareas programadas asociadas.

Muestra un resumen del proceso.

🧱 Dominios bloqueados
El script añade líneas al archivo hosts para redirigir estos dominios a 127.0.0.1 (localhost):

python-repl
Copiar
Editar
wpscdn.com  
update.kingsoft.com  
klive.live.com  
upgrade.wps.com  
www.wps.com  
dl.browser.360.com  
update.browser.360.com  
update.ravendpoint.com  
license.rising.com  
...
Esto evita que los programas puedan reconectarse o reinstalarse automáticamente.

🔥 Firewall: Reglas configuradas
Se configuran reglas específicas en el Firewall para bloquear salidas de red de los ejecutables más comunes:

ksolaunch.exe (WPS)

wpsupdate.exe

360XTremeBrowser.exe

Updater.exe (360)

Ravmond.exe (RAV)

RavAgent.exe

🧑‍💻 Uso del ejecutable
Si no deseas manipular scripts manualmente, puedes descargar el archivo ejecutable (.exe) que incluye exactamente el mismo contenido del script.

Pasos:

Descargar desde: https://bit.ly/LimpiadorWindows

Hacer clic derecho > Ejecutar como administrador

Seguir las instrucciones que aparecen en pantalla

🤝 Créditos y contacto
Desarrollado por:

Ing. Patricio Córdova Montesdeoca
📧 aquiescarcelen@gmail.com

Este proyecto es parte de Centinela 3, un sistema gratuito para proteger equipos del acceso a contenidos peligrosos de Internet.

🛠 ¿Cómo contribuir?
¿Quieres mejorar el script o sugerir nuevas funciones?

Haz un fork del repositorio

Crea un pull request

O simplemente abre un issue