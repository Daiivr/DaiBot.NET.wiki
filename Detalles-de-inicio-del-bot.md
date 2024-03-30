**Lea la sección Solución de problemas si tiene problemas para ejecutar el programa.**

**P:** _¿Necesito firmware personalizado para ejecutar esto?_                                                                                               
**R:** Si.

**P:** _¿Necesito una Nintendo switch pirateable para ejecutar esto?_                                                                                       
**R:** Si.

**P:** _¿Cómo sé si mi Nintendo Switch es hackeable?_                                                                                                       
**R:** Intente instalar el firmware personalizado: siga una guía de texto actualizada de una fuente confiable (no nos solicite un enlace, ¡puedes ser ingenioso!). Si puedes instalar un firmware personalizado, ¡entonces estás listo para comenzar!

**P:** _¿Debo ejecutar esto en EmuNAND para evitar un ban?_                                                                                                 
**R:** No, EmuNAND debe permanecer desconectado siempre y no lo necesita para SysBot.NET. Solo debes realizar funciones en línea en SysNAND/SysCFW. Conectarse a ambos es un riesgo de baneo.

**P:** _¿Necesito una copia legítima del juego para ejecutar esto?_                                                                                         
**R:** Sí, los juegos pirateados harán que tu Switch sea baneada. Debe comprar los juegos y ejecutar copias legítimas en línea.

**P:** _¿Puedo usar esto en SM/USUM, XY/ORAS, etc.?_                                                                                                  
**R:** No, esto solo funcionara para SWSH, BDSP, LA, SV y LGPE. Si un tipo de bot específico no especifica para qué juegos funciona, funcionara para todos estos juegos. De lo contrario, solo se admiten los juegos especificados.

**P:** _¿Cómo instalo esto?_                                                                                                                                
**R:** Descargue la última confirmación ([enlace a la página de descarga](https://github.com/Daiivr/DaiBot.NET/releases)), luego descargue la ultima version disponible, extraiga y ejecute el ejecutable. Actualmente, solo se admiten plataformas de 64 bits.


***
## Uso general del programa
Para un mejor uso de DaiBot.NET, recomendamos una instalación limpia de Atmosphère en su tarjeta SD con tan pocos extras como sea necesario.
* Acople sus joycons y desactive todos los controles adicionales. También es aceptable [desconectar todos los controles por completo](https://www.nintendo.co.uk/Support/Nintendo-Switch/How-to-Delete-Pairing-from-a-Nintendo-Switch-Console-1471336.html) del menú del sistema.
* Asegúrese de que su PC esté en la misma red local que su consola sin ningún servicio VPN/DNS en ejecución. Si su enrutador es de doble banda, asegúrese de que su PC y consola estén en la misma banda. Debe tener una conexión Wi-Fi e Internet confiable, ya que el tiempo es importante para estos bots.
* Deshabilite el modo de suspensión para su consola. Instrucciones oficiales [aquí](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22353/~/how-to-change-the-sleep-mode-settings). Algunos juegos permiten el uso de la `Anti inactividad` que presiona `B` periódicamente.
* Requisitos actuales para Atmosphère, sys-botbase y ldn_mitm:
  * Se requiere **sys-botbase** o **USB-Botbase** para que DaiBot.NET se comunique con el Switch
    * **sys-botbase**: Descargue `sys-botbase.zip` versión 2.31 desde [Releases](https://github.com/olliz0r/sys-botbase/releases/tag/v2.31) y extraiga el contenido a la raíz de su tarjeta SD. Esto se conecta en el puerto 6000. Reinicie su Switch luego.
    * **USB-Botbase**: Si no puede mantener una conexión Wi-Fi estable, considere [USB-Botbase](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection) en su lugar.
  * Se recomienda la última versión de [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere/releases) y [Hekate](https://github.com/CTCaer/hekate/releases). Siga sus instrucciones de instalación.
  * Solo SWSH: [ldn_mitm](https://github.com/spacemeowx2/ldn_mitm/releases/tag/v1.16.0) permite conectarse a SWSH sin estar en línea. Es necesario para Raid Bot, una función útil para contrarrestar softbans y desconexiones en tradebots, y opcional en caso contrario. No es necesario si elige ejecutar USB-Botbase.
* Deshabilite cualquier proceso de lectura/escritura de RAM basado en CFW y trucos (por ejemplo, a través de EdiZon o Checkpoint) que puedan cambiar su RAM. Se sabe que CaptureSight y Tesla causan problemas. Muchos mods de Layeredfs caen en esta categoría.
* Todos sus archivos deben estar en algún lugar accesible para el bot. No coloque sus archivos de bot en OneDrive.

## Modo
* El modo se establece en el archivo `config.json` y determina en qué juego está ejecutando los bots.
* Para generar un archivo `config.json`, abra el programa una vez y ciérrelo. El archivo estará en la misma carpeta donde está su `SysBot.exe`. Abra el archivo en un editor de texto y edite el `Modo` para el juego que desea automatizar:
   * `1` para Espada y Escudo
   * `2` para Diamante brillante y Perla brillante
   * `3` para Leyendas: Arceus
   * `4` para Escarlata y Violeta
   * `5` para Let's Go, Pikachu/Eevee
* Si lo hizo correctamente, el juego debería mostrarse en el encabezado como "(SWSH)", "(BDSP)", "(LA)", "(SV)" o "(LGPE)".
* No puede mezclar bots de diferentes juegos (por ejemplo, Sword y Shield pueden estar en la misma instancia del programa, Sword y Brilliant Diamond no pueden estar en la misma instancia del programa). Ejecute el bot para cada juego en una carpeta separada.
* Agregar un tipo de bot que no es compatible con el juego actual generará un mensaje de error.
## Requisitos dentro del juego
Asegúrate de que el juego esté configurado correctamente:
* Párese en el área correcta para el bot que desea ejecutar. Ciertas consideraciones se enumeran en la página asociada de la Wiki.
* Si está tratando de ejecutar un bot de tradeo, asegúrese de poder operar en línea y de haber realizado los tutoriales una vez para deshacerse de las indicaciones de ayuda dentro del juego.
* Establezca su velocidad de texto en Rápido. Esta es una configuración en el juego.
* Configure su PC en el juego en la caja 1 para cualquier cosa que implique recibir Pokémons o intercambiarlos.
* Deberías estar parado en el mundo exterioro sin ningún menú del juego abierto al iniciar el bot.
* Deshabilite los controles casuales desde la configuración del juego para SWSH.
