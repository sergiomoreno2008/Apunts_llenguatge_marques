# Proxmox

[← Índice general](../00_Indice.md)

## Publicar en Proxmox: subir los archivos

Procedimiento del entorno que usamos para Strata. La carpeta pública se sirve con el Node/Express ya preparado por clase.

Dos terminales, dos máquinas: gabri@SMART2LENO es tu Ubuntu local (WSL). super@gcabreusan es la sesión remota. No copies el texto del prompt ni el símbolo $; escribe solo los comandos.

### 1 · En Ubuntu local: entrar al proyecto y preparar un ZIP

```bash
cd /mnt/c/Users/gabri/Documents/GitHub/DAM1M04_Exercici004
zip -r ~/strata.zip index.html estil.css assets
```

Si la web tiene más páginas o una carpeta css, inclúyelas. Solo comprime archivos que existan. Revisa que el ZIP contenga index.html en su raíz, no una carpeta de más. No hace falta incluir demo.html ni demo.css si los eliminaste.

### 2 · En Ubuntu local: copiar y abrir la conexión SSH

```bash
scp -P 20127 -i ~/.ssh/id_rsa ~/strata.zip \
    gcabreusan@ieticloudpro.ieti.cat:~/strata.zip

ssh -p 20127 -i ~/.ssh/id_rsa gcabreusan@ieticloudpro.ieti.cat
```

scp usa -P mayúscula; ssh usa -p minúscula. -i indica la clave privada. La passphrase desbloquea esa clave local: no es necesariamente la contraseña del usuario del servidor. Al escribirla no aparecen caracteres.

### 3 · Dentro del servidor: descomprimir en la carpeta pública

```bash
ls -lh ~/strata.zip
cd ~/nodejs_server
mkdir -p public/strata
unzip -o ~/strata.zip -d public/strata
ls -l public/strata/index.html
```

-o sobrescribe archivos con el mismo nombre. Extraer un ZIP no borra archivos antiguos que ya no contiene. Si se ha eliminado una página, revisa por separado si también queda una copia obsoleta en el servidor.

### 4 · Solo si la aplicación todavía no está iniciada

```bash
npm install --omit=dev
pm2 start server/app.js --name app
pm2 list
pm2 save
```

Si app ya aparece online, no vuelvas a iniciarla como otro proceso. Cambiar HTML, CSS o imágenes estáticas normalmente no requiere reiniciar Express. pm2 save guarda la lista; el arranque automático tras reiniciar la máquina requiere además la configuración de startup del entorno.

Alternativa de clase: proxmoxConnect.sh y proxmoxSendFile.sh usan config.env. Ese archivo va en la carpeta de configuración, no en public. El puerto web 3000 es distinto del puerto SSH 20127.


---

## Proxmox: comprobar y actualizar

GitHub, el disco local y el servidor son tres lugares distintos. Subir a GitHub no actualiza Proxmox por sí solo.

### Ruta del disco y URL que corresponde

| Archivo en el servidor | Dirección del navegador |
| --- | --- |
| `~/nodejs_server/public/index.html` | https://gcabreusan.ieti.site/ |
| `~/nodejs_server/public/strata/index.html` | https://gcabreusan.ieti.site/strata/ |
| `~/nodejs_server/public/strata/estil.css` | https://gcabreusan.ieti.site/strata/estil.css |
| `~/nodejs_server/public/strata/assets/img/…` | https://gcabreusan.ieti.site/strata/assets/img/… |

public no se escribe en la URL si Express sirve esa carpeta como raíz estática. En nuestro despliegue, el dominio base podía seguir mostrando Hola món mientras Strata estaba dentro de /strata/. Usa la URL donde esté realmente tu index.

### Pruebas dentro del servidor

```bash
cd ~/nodejs_server
pm2 list
ls -lh public/strata/index.html public/strata/estil.css
curl -I http://127.0.0.1:3000/strata/
pm2 logs app --lines 20 --nostream
```

online: el proceso se ejecuta; no garantiza por sí solo que la página sea correcta. HTTP 200: el recurso responde correctamente. 404: ruta no encontrada. El navegador confirma además que cargan CSS, imágenes y enlaces.

### Actualizar solo el index desde tu Ubuntu local

```bash
scp -P 20127 -i ~/.ssh/id_rsa \
  "/mnt/c/Users/gabri/Documents/GitHub/DAM1M04_Exercici004/index.html" \
  "gcabreusan@ieticloudpro.ieti.cat:~/nodejs_server/public/strata/index.html"
```

Después abre la URL publicada y fuerza recarga con Ctrl+F5. Si cambiaste CSS o imágenes, súbelos también conservando sus carpetas. El index que copias debe ser el que acabas de modificar.

### Interpretar lo que muestra la terminal

100%: transferencia terminada; no abre una sesión SSH interactiva. Permission denied (publickey): autenticación fallida. No such file: ruta o máquina incorrecta; ~ depende del usuario actual. exit: cierra SSH, pero la app bajo PM2 puede seguir activa.

Para enseñarlo al profesor: abre la URL pública; conecta por SSH; muestra los archivos en public y pm2 list. Comprueba también una imagen o el CSS desde su URL para demostrar que los recursos están en el servidor.

