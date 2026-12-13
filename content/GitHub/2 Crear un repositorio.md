---
title: Crear un repositorio
tags:
  - Github
noteOrder: "2"
draft: false
---
Un repositorio Repsoitorio es el contenedor de un proyecto donde Git rastrea cada cambio en el historial de archivos y GitHub lo aloja en la nube para respaldarlo y colaborar.
# Conceptos basicos
---

Un repositorio **local** es la carpeta que vive en tu computadora en la carpeta oculta *.git*, mientras que el repositorio **remoto** esta alojado en los servidores de Github.

Git presenta los archivos en tres estados:
- **Working Directory:** Archivos modificados en tu carpeta actual.
- **Staging Area:** Es el espacio donde eliges qué cambios incluir en la siguiente versión.
- **Repository (.git):** El historial permanente de versiones guardadas.

Un **commit** es como una fotografia, son los archivos actuales de tu repositorio en un momento puntual, cada commit esta identificado por un valor **hash** único y un mensaje descriptivo que asigna quien hace el commit.

Una **Branch** o rama, es una linea de desarrollo independiente, aqui es donde los colaboradores del repo empujan sus cambios al servidor de github. Normalmente la rama principal donde vive la version oficial y funcional del proyecto es llamada **main**.

Cuando se **Clona** un archivo, lo que se esta haciendo es crear una copia exacta de un repositorio remoto, junto con todos los archivos y el historial de cambios previos y esta copia quedara estrictamente vinculada con el repo original que se clonó.

Un **Fork** hace una copia independiente de un repo ajeno, y este se vincula con la cuenta que creo el Fork, todos los cambios que se hagan en este Fork seran independientes del repo original.

**Pull Request** es la solicitud en Github para revisar e integrar los cambios de una Branch a otra, usualmente se hace de una Branch paralela a la main con la intención de actualizar o mejorar partes del proyecto principal.

![[Branches.png]]

# Archivos esenciales
---

| **Archivo**      | **Función**                                                                                                                                               |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`README.md`**  | Portada del proyecto, normalmente en formato Markdown. Se usa para explicar qué hace el código, cómo instalarlo y cómo usarlo.                            |
| **`.gitignore`** | Lista de archivos y carpetas que Git debe ignorar (contraseñas, archivos `.env`, compilados, dependencias pesadas como `node_modules/` o `__pycache__/`). |
| **`LICENSE`**    | Define los permisos legales bajo los cuales otros pueden usar, modificar o distribuir tu código (MIT, Apache 2.0, GPL, etc.).                             |

![[gitignore.png]]

# Como crear un repositorio nuevo
---

El flujo normal para crear un proyecto es crear un proyecto localmente en tu maquina, crear el espacio en la pagina de **Github** y vincular ambos.

## 1. Crea el repo vacio
Entra en tu cuenta de GitHub > user > Repositorios > New
Ingresa los datos necesarios para el repositorio: Nombre, Descripción, Visibilidad. 

>[!note] Si ya creaste los archivos README o .gitignore marca las opciones para no crearlos.

Cuando creas un repositorio público sin archivo de **Licencia, se aplican las leyes estándar de derechos de autor**; osea que nadie tiene permiso legal para copiar, modificar o distribuir tu código, aunque sea visible. 
Elegir una licencia define exactamente qué pueden y qué no pueden hacer otras personas con tu trabajo. Las licencias de código abierto se dividen en dos grupos: **permisivas** y **copyleft**.

| **Licencia**            | **Tipo**        | **¿Qué permite?**                                                         | **Condición principal**                                                                                                 |
| ----------------------- | --------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **MIT**                 | Permisiva       | Uso comercial, modificación, distribución y uso privado.                  | Incluir el aviso de copyright y la licencia original en copias del software.                                            |
| **Apache 2.0**          | Permisiva       | Igual que MIT, pero añade una concesión explícita de derechos de patente. | Conservar el copyright, incluir el archivo `NOTICE` (si existe) y documentar cambios significativos.                    |
| **GNU GPLv3**           | Copyleft        | Uso comercial, modificación y distribución.                               | Reciprocidad: cualquier proyecto derivado que se distribuya debe liberar su código fuente bajo la misma licencia GPLv3. |
| **The Unlicense / CC0** | Dominio público | Renuncia total (o casi total) a los derechos de autor.                    | Ninguna; cualquiera puede usar el código sin siquiera dar atribución.                                                   |

>[!note]- Usa MIT cuando...
> Quieres que la gente use tu código sin fricción. Es corta, fácil de entender y compatible con casi cualquier otro proyecto.

>[!note]- Usa Apache 2-0 cuando...
> Es un proyecto de investigación, robótica o ingeniería con posible impacto de patentes. Protege tanto a los usuarios como a los colaboradores frente a reclamos de patentes sobre el código aportado.

Copia la URL HTTPS o SSH que aparece en pantalla.

## 2. Inicia Git en local
Abre la terminal en la carpeta de tu proyecto e inicializa git con

``` Bash
cd ~/tu_proyecto
git init -b main
git status
```
>[!note] En la salida del `git status` no debe de mostrar ningun archivo del gitignore (.env, .db, etc. )

![[gitinit.png]]

## 3. Inicial cuenta de github localmente
Si es la primera vez que inicias un repositorio, es necesario iniciar tu cuenta localmente en git. 

``` Bash
git config --global user.name "Ro-Baca"
git config --global user.email "robbadbac@gmail.com"

git add .
git commit -m "Initial commit"
git push -u origin main
```

También puede que sea necesario registar tu llave de ssh en tu usuario de github:
``` Bash
cat ~/.ssh/*.pub
```

- Copia el resulta, que es la llave de acceso del dispositivo
- Ve a Github > Settings > SSH and GPS key > New SSH Key y pega la llave que copiaste.
- En el dispositivo copia los comandos:
``` Bash
git remote set-url origin git@github.com:usuario/mi_proyecto.git
git push -u origin main
``` 

## 4. Primer commit
Agrega tus archivos al **Staging Area** y guarda la primera versión en el historial local

``` Bash
git add .
git commit -m "Initial commit"
git remote add origin <URL_SSH_O_HTTPS_DE_TU_REPO>
git push -u origin main
```

## 5. Vincula con Github y subir los cambios
Conecta tu repositorio local con la URL que copiaste en el primer paso y sube la rama `main`:

``` Bash
git remote add origin https://github.com/usuario/mi-proyecto.git
git push -u origin main
```
>[!info] La bandera `-u` vincula ambas ramas para que en el futuro baste con escribir `git push`



