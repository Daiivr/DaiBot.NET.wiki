## Compilando SysBot.Pokemon
Puede compilar esta solución con Visual Studio 2022. Use `Git > Clone Repository...` para hacer una copia de este repositorio.

### Antes de compilar
* Asegúrese de tener instalado el [SDK de .NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
* Esta debe ser la aplicación de compilación; Runtime no es suficiente.

### Instrucciones de construcción
1. Instale un IDE. Este ejemplo utiliza [Visual Studio 2022](https://translate.google.com/website?sl=auto&tl=es&hl=es-419&client=webapp&u=https://visualstudio.microsoft.com/downloads/) .

2. Seleccione `Git > Clone Repository` y proporcione la URL `https://github.com/Daiivr/DaiBot.NET`.                                                        
![](https://user-images.githubusercontent.com/30205550/225780794-1c973c99-c27d-4279-b7d8-ef4ebacba3d9.png)                                                  
Si ya tenía una carpeta en la Ruta, puede eliminarla para clonar una copia nueva o seleccionar una carpeta nueva.                                          
                                     ![](https://user-images.githubusercontent.com/30205550/225830596-7008a442-3b78-4a24-8e24-49590ebabab3.png)
3. En la barra de menú superior, seleccione "x64". Luego seleccione "SysBot.Pokemon.WinForms" como proyecto de inicio. Puede elegir "Debug" o "Release".    
![](https://user-images.githubusercontent.com/30205550/215206866-f7680356-f8e2-4656-8a73-87613a74e96a.png) 
4. Si ha habido nuevos cambios desde que clonaste el repositorio, puedes obtenerlos seleccionando `Git > Pull`. Esto supone que no ha realizado ningún cambio.                                                                                                                                                                 
![](https://user-images.githubusercontent.com/30205550/226114974-f8c44636-c957-414a-a12f-3da528d1c828.png)
5. Abra la solución en Explorador de soluciones. Haga clic derecho en la solución y seleccione "Rebuild Solution", o utilícela `Build > Rebuild Solution` en el menú superior.                                                                                                                                       
![](https://user-images.githubusercontent.com/30205550/225781029-6bc76ed3-ea89-48b4-8f08-4b66ae8cbeb6.png) ![]( https://user-images.githubusercontent.com/30205550/225823398-da3f8ca8-6308-48f7-a207-1840748f9827.png)    
6. El programa se construirá en la ubicación de la ventana "Salida" en la parte inferior. Navegue a esta carpeta de Winforms para encontrar `DaiBot.exe`.     
![](https://i.imgur.com/bWzKSMG.png)     
### Construyendo como un solo archivo
Opcionalmente, puede compilar localmente como un único archivo. Esto no le permitirá agregar archivos DLL adicionales en la misma carpeta, así que asegúrese de haber agregado PKHeX Core a la carpeta NuGet y cualquier dependencia en la solución antes de publicarla.
1. Haga clic derecho en "SysBot.Pokemon.Winforms" en el Explorador de soluciones y seleccione "Publish".                                                            
![](https://user-images.githubusercontent.com/30205550/226063171-04b0d7c2-c5e6-4161-ab86-616cfb62d4ad.png)
2. Haga clic en "Show all settings" y asegúrese de que su configuración utilice un perfil x64 (Release o Debug están bien). Seleccione una ubicación de destino y marque "Produce Single File". Tu configuración debería verse así.                                                                                        
![](https://private-user-images.githubusercontent.com/30205550/292265949-c4ea1cca-8b77-45fa-8127-5070ee30252d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE4MzI4MTksIm5iZiI6MTcxMTgzMjUxOSwicGF0aCI6Ii8zMDIwNTU1MC8yOTIyNjU5NDktYzRlYTFjY2EtOGI3Ny00NWZhLTgxMjctNTA3MGVlMzAyNTJkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzMwVDIxMDE1OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTY0YWUyYmIzZTA0ZjE1NzMwMzJiMjg1Yzc3MDNiODQ3MTY4ZjIyZTY2ZTc3MmQ2YTYwNzFlY2M0M2FmYjEzMmMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.q6j4-wMyKtggNpkPE6rQ_aS4BV92zSU0qowH-Lo3dLM)
3. Guarde su configuración y haga clic en "Publish". Esto debería generarse en la carpeta que seleccionó.