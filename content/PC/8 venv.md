---
title: Venv
tags:
  - software
  - linux
  - python
noteOrder: "8"
---
Un ambiente virtual (venv) es un espacio de trabajo separado, creado como una carpeta, para proyectos especificamente de python. Contiene su propia copia dedicada de **python interpreter**, su propio **pip** y sus propias librerías y paquetes instalados. 
 Al usarlo, nos aseguramos de que la instalación o actualización de los paquetes de un proyecto nunca romperán accidentalmente el sistema operativo que tenemos ya que este también depende de las librerías globarles de python.
# Comandos escenciales
---
## Instalación 
``` Bash
sudo apt install python3-venv
``` 

## Crear un ambiente virutal
``` Bash
python3 -m venv env_name
```
Esto creara un folder en el directorio actual donde estará el env.
## Activar el env
``` Bash
source env_name/bin/activate
```
Al correr esto, la terminal mostrará que estas en este environment, lo que significa que cualquier comando a partir de ahora usara las librerías de python en el env.

## Desactivar env
``` Bash
deactivate
```
Sales del env, regresando tu terminal a la ambiente global.

## Verificaciones
``` Bash
which python # Verifica la activacion del env, imprime el path que esta activo
pip list # Enlista los paquetes instalados actualmente
pip freeze > requirements.txt # Guarda una lista de los paquetes instalados para futura referencia
```

## Borrar env
``` Bash
rm -rf env_name
```
Elimina el ambiente entero y todo lo que se instaló.