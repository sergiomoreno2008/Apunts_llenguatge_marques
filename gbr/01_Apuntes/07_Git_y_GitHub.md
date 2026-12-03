# Git y GitHub

[← Índice general](../00_Indice.md)

## Git: rama, commit, push y pull

Git guarda versiones locales. GitHub aloja el repositorio remoto. Una rama permite desarrollar cambios antes de integrarlos.

| Acción | Qué hace |
| --- | --- |
| `Guardar en VS Code` | Escribe cambios en el archivo local; todavía no crea un commit. |
| `git add` | Prepara archivos para el próximo commit. |
| `git commit` | Crea una versión local de lo que estaba preparado. |
| `git push` | Sube commits de tu rama al remoto. |
| `git fetch` | Actualiza información del remoto, sin incorporar los cambios a tus archivos. |
| `git pull` | Trae cambios y los integra en la rama actual según la estrategia indicada. |
| `Pull Request / merge` | Propuesta de integración / integración efectiva de ramas. |

### Crear tu rama desde main actualizado

Terminal dentro del repositorio correcto, con los cambios anteriores guardados en Git.

```bash
git status
git switch main
git pull --ff-only origin main
git switch -c gabri
git push -u origin gabri
```

Si gabri ya existe: usa git switch gabri; no vuelvas a crearla con -c. Cada alumno usa su propia rama. Tu rama sigue en la misma carpeta: no necesitas copiar el proyecto ni crear otra carpeta por rama.

### Después de editar y guardar archivos

Ejemplo: adapta los nombres a los archivos que existan realmente.

```bash
git add historia.html concerts.html contacte.html css/gabri.css
git commit -m "Crear historia, conciertos y contacto"
git push
```

### Comprobar dónde estás antes de tocar nada

```bash
git branch --show-current
git remote -v
git status
git diff
git diff --cached
```

branch --show-current: rama actual. remote -v: repositorio remoto. status: cambios preparados, sin preparar y archivos nuevos. diff: cambios sin preparar; diff --cached: cambios ya preparados para el commit.

Orden: guardar → add → commit → push → Pull Request → merge. Un commit en tu rama todavía no está en main ni en Proxmox.


---

## GitHub Desktop y VS Code

El workspace reúne carpetas en una ventana. Por sí mismo no copia los archivos ni cambia el repositorio al que pertenecen.

### Crear la rama desde GitHub Desktop

1. En Current repository, elige el repositorio compartido del grupo. Si hay nombres parecidos, usa View on GitHub para comprobar dueño y URL. 2. En Current branch, selecciona main. 3. Pulsa Fetch origin; si aparece Pull origin, púlsalo para traer cambios. 4. Abre Current branch → New branch, escribe gabri y créala desde main. 5. Pulsa Publish branch para publicarla. Si arriba vuelve a aparecer Fetch origin, revisa la rama en GitHub para confirmar que está. 6. Pulsa Open in Visual Studio Code. Comprueba abajo que aparece gabri.

### Guardar y subir tu trabajo

1. Guarda los archivos en VS Code (Ctrl+S). 2. Vuelve a Desktop y mira la lista Changes. Revisa los archivos incluidos. 3. Escribe un mensaje concreto en Summary. 4. Pulsa Commit to gabri. 5. Pulsa Push origin. El commit local pasa a GitHub. 6. Abre el repositorio en GitHub y selecciona la rama gabri para comprobarlo.

| Lo que ves | Significado / acción |
| --- | --- |
| `M / Modified` | Archivo seguido por Git que ha cambiado respecto al commit. |
| `U / Untracked` | Archivo nuevo que Git todavía no sigue. Debe añadirse y confirmarse. |
| `Dos repositorios en Source Control` | Cada uno tiene su lista de cambios y su propio botón de commit. |
| `Workspace en el título de VS Code` | Ventana que puede agrupar varias carpetas; no es un repositorio adicional. |
| `No aparece en GitHub Desktop` | File > Add local repository; selecciona la carpeta que contiene el repositorio. |
| `File was not found en una pestaña` | Puede ser una pestaña de un archivo eliminado. No pulses Create File si lo borraste a propósito. |

Lo que pasó con Servidor: la web podía estar en DAM1M04_Exercici004 y la copia para publicar en DAM-LlenguatgeMarques/Servidor/public. Son ubicaciones distintas, posiblemente repositorios distintos. Un commit en el primero no guarda automáticamente los cambios del segundo.

### Si no aparecen los cambios esperados

En Desktop pulsa Repository → Show in Explorer y compara esa ruta con la del archivo abierto en VS Code. Después comprueba la rama. No crees otro repositorio ni copies carpetas hasta identificar la ubicación correcta.


---

## Unir el trabajo con Pull Requests

Cada alumno sube su rama. La integración final va a main y después ambos actualizan sus copias.

### Crear y fusionar la Pull Request

1. Haz commit y push de tu rama. 2. En GitHub abre Pull requests → New pull request. 3. Selecciona base: main y compare: gabri. 4. Revisa Files changed: deben aparecer tus cambios previstos. 5. Crea la PR con título y descripción claros. Relaciona la Issue correspondiente. 6. Revisad el resultado y resolved conflictos, si los hay. 7. Pulsa Merge pull request y confirma cuando esté listo para integrar.

La señal es Merged, no solo Closed. Una PR cerrada puede haberse descartado sin integrar. La insignia morada Merged confirma la integración. Comprueba después los archivos en la rama main.

### Después del merge, en cada ordenador

```bash
git switch main
git pull --ff-only origin main
```

Ambos deben actualizar main para tener la versión integrada en su ordenador. Si vas a continuar una rama personal existente, guarda primero sus cambios y actualízala así:

```bash
git switch gabri
git merge main
```

### Si pull avisa de cambios locales que se sobrescribirían

No se ha completado la actualización. Ejecuta git status y revisa los cambios. Guárdalos en un commit de la rama adecuada o apártalos temporalmente con stash. No uses un reset destructivo para quitar el error.

Solo estando en main: stash guarda cambios temporalmente y pop los reaplica; puede haber conflictos.

```bash
git stash push -u -m "Cambios temporales antes de actualizar"
git pull --ff-only origin main
git stash pop
```

### Si hay conflicto

Git marca los fragmentos con <<<<<<`<, ======= y >`>>>>>>. Abre el archivo, combina el contenido que deba quedar y elimina los marcadores. Guarda, usa git add y termina el merge con un commit cuando Git lo pida. Revisa la web antes de subir.

Organización: repartid páginas y evitad cambiar el mismo bloque del CSS común a la vez. Las Issues sirven para describir y asignar tareas; una PR con Closes #8 puede cerrar la Issue 8 al integrarse en la rama predeterminada.

