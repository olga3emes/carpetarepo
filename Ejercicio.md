# Práctica: Git y GitHub

## E0. Instalación y configuración inicial

1. Instalar **Git** en el ordenador según el sistema operativo desde:
    - [https://git\-scm.com/downloads](https://git-scm.com/downloads)
2. Crear una cuenta en **GitHub**:
    - [GitHub](https://github.com/)
3. Realizar la configuración global inicial de Git:

```Shell
git config --global user.name "Nombre Apellido"
git config --global user.email "correo@ejemplo.com"

# Comprobar configuración
git config --list
```

---

# E1. Crear un proyecto e inicializar un repositorio local

1. Crear una carpeta para el proyecto:

```Shell
mkdir practica-git
cd practica-git
```

1. Inicializar el repositorio:

```Shell
git init
```

1. Copiar dentro los archivos proporcionados:
    - hp01
    - hp02
    - hp03
2. Añadir los archivos al área de preparación:

```Shell
git add .
```

1. Crear el primer commit:

```Shell
git commit -m "Añadidos hp01, hp02 y hp03"
```

1. Comprobar el estado del repositorio:

```Shell
git status
```

---

## E1.a) ¿Qué zonas lógicas se pueden identificar? Describir el estado de estas.

Git trabaja principalmente con tres zonas:

| Zona | Descripción |
| --- | --- |
| Working Directory | Archivos que estamos modificando localmente. |
| Staging Area (Index) | Archivos preparados para incluir en el próximo commit. |
| Repository (Local Repository) | Historial de commits almacenados en Git. |

Después del `commit`:

- Working Directory: limpio.
- Staging Area: vacía.
- Repository: contiene el commit realizado.

---

## E1.b) ¿Cómo se deshace el commit hecho? ¿Y si se tratase de la operación de añadido?

### Deshacer el último commit conservando cambios

```Shell
git reset --soft HEAD~1
```

### Deshacer el último commit y sacar los archivos del staging

```Shell
git reset HEAD~1
```

### Deshacer el último commit y eliminar también los cambios

```Shell
git reset --hard HEAD~1
```

### Deshacer un `git add`

Archivo concreto:

```Shell
git restore --staged archivo.html
```

Todos los archivos:

```Shell
git restore --staged .
```

---

## E1.c) Mostrar todos los commits del repositorio

```Shell
git log
```

Versión resumida:

```Shell
git log --oneline --graph 
```

---

## E1.d) Gestión de etiquetas (Tags)

Crear una etiqueta:

```Shell
git tag Trilogía
```

Listar etiquetas:

```Shell
git tag
```

Eliminar una etiqueta:

```Shell
git tag -d Trilogía
```

---

# E2. Crear un repositorio remoto en GitHub

**URL del repositorio:**

```Shell
https://github.com/usuario/repositorio
```

---

## E2.a) Clonar el repositorio y subir cambios

Clonar:

```Shell
git clone https://github.com/usuario/repositorio.git
```

Entrar en la carpeta:

```Shell
cd repositorio
```

Copiar los ficheros:

- hp01
- hp02
- hp03

Añadir y confirmar:

```Shell
git add .
git commit -m "Añadidos hp01 hp02 hp03"
```

Subir cambios:

```Shell
git push origin main
```

---

## E2.b) Gestión de ramas

Crear una rama:

```Shell
git branch desarrollo
```

Listar ramas:

```Shell
git branch
```

Comprobar rama actual:

```Shell
git branch
```

o

```Shell
git status
```

Cambiar de rama:

```Shell
git checkout desarrollo
```

Renombrar la rama:

```Shell
git branch -m desarrollo pruebas
```

---

## E2.c) Eliminar una rama

Si ya está fusionada:

```Shell
git branch -d pruebas
```

Forzar eliminación:

```Shell
git branch -D pruebas
```

---

# E3. Trabajo colaborativo

Dar permisos de colaboración desde:

**Settings → Collaborators → Add people**

---

## E3.a) Crear una rama y modificar hp04

Cada miembro creará una rama distinta:

```Shell
git checkout -b hp041
```

o

```Shell
git checkout -b hp042
```

Modificar:

```PlainText
hp04.html
```

Añadir una frase original a la historia.

Guardar cambios:

```Shell
git add hp04.html
git commit -m "Modificada historia hp04"
```

---

## E3.b) Incorporar cambios a la rama principal

Cambiar a la rama principal:

```Shell
git switch main
```

Fusionar:

```Shell
git merge hp041
```

o

```Shell
git merge hp042
```

Subir al repositorio remoto:

```Shell
git push origin main
```

---

## E3.c) ¿Qué ha pasado? ¿Por qué? ¿Cómo se soluciona?

Probablemente haya ocurrido un **conflicto de fusión (merge conflict)**.

### ¿Por qué?

Porque varias personas han modificado las mismas líneas del archivo.

### ¿Cómo solucionarlo?

1. Abrir el archivo conflictivo.
2. Buscar marcas similares a:

```PlainText
<<<<<<< HEAD
Texto actual
=======
Texto del compañero
>>>>>>> hp041
```

1. Decidir qué contenido conservar.
2. Eliminar las marcas.
3. Guardar.

Después:

```Shell
git add .
git commit -m "Resuelto conflicto de merge"
```

---

## E3.d) ¿Cómo se deshace la incorporación de una rama?

Si el merge aún no se ha confirmado:

```Shell
git merge --abort
```

Si ya está confirmado:

```Shell
git revert -m 1 <hash_del_commit_merge>
```

o

```Shell
git reset --hard <hash_anterior>
```

---

# E4. Crear hp05, hp06 y hp07

## E4.a) Subir los archivos a GitHub

```Shell
git add .
git commit -m "Añadidos hp05 hp06 hp07"
git push origin main
```

---

## E4.b) Releases en GitHub

Una **Release** es una versión publicada oficialmente de un proyecto.

Se crea desde:

**GitHub → Releases → Draft a new release**

### ¿Para qué sirve?

- Distribuir versiones estables.
- Adjuntar archivos descargables.
- Publicar notas de versión.
- Facilitar el seguimiento de cambios.

### Diferencia entre Release y Tag

| Tag | Release |
| --- | --- |
| Marca un commit concreto. | Publica una versión completa. |
| Es una referencia interna de Git. | Es una característica de GitHub. |
| No incluye documentación. | Permite añadir notas y archivos. |

---

## E4.c) ¿Qué son los Issues?

Los **Issues** son incidencias o tareas utilizadas para:

- Reportar errores.
- Proponer mejoras.
- Solicitar funcionalidades.
- Organizar trabajo.

Permiten:

- Asignar responsables.
- Añadir etiquetas.
- Establecer prioridades.
- Relacionarlos con Pull Requests.

---

# E5. Git Stash

Permite guardar cambios temporalmente sin realizar un commit.

---

## Guardar cambios

```Shell
git stash
```

---

## Ver stashes almacenados

```Shell
git stash list
```

---

## Recuperar el último stash

```Shell
git stash apply
```

---

## Recuperarlo y eliminarlo

```Shell
git stash pop
```

---

## Eliminar un stash concreto

```Shell
git stash drop stash@{0}
```

---

## Eliminar todos los stashes

```Shell
git stash clear
```

---

## Ejemplo práctico

1. Modificar un archivo.
2. Ejecutar:

```Shell
git stash
```

1. Cambiar de rama.
2. Volver a la rama original.
3. Recuperar los cambios:

```Shell
git stash pop
```

Los cambios reaparecerán exactamente como estaban.

---

# E6. Crear README.md con Markdown

GitHub utiliza archivos `.md` escritos en **Markdown**.

Documentación:

- [Markdown.es](https://markdown.es/)

Ejemplo de README:

```Markdown
# Práctica Git y GitHub

## Autor
Nombre Apellido

## Descripción
Repositorio creado para realizar las prácticas de Git y GitHub.

## Contenido
- hp01
- hp02
- hp03
- hp04
- hp05
- hp06
- hp07

## Tecnologías utilizadas
- Git
- GitHub
- HTML

## Licencia
Uso académico.
```

---

# E7. Merge Fast\-Forward y Merge No Fast\-Forward

## ¿Qué es un merge Fast\-Forward?

Se produce cuando la rama principal no ha recibido nuevos commits y Git simplemente adelanta el puntero.

```Shell
git merge rama
```

Resultado:

```PlainText
A---B---C (main)
         \
          D---E (rama)
```

Tras el merge:

```PlainText
A---B---C---D---E (main)
```

---

## ¿Qué es un merge No Fast\-Forward?

Fuerza la creación de un commit de merge incluso cuando Git podría realizar un Fast\-Forward.

```Shell
git merge --no-ff rama
```

Resultado:

```PlainText
A---B---C------M (main)
         \    /
          D--E
```

M = Commit de merge.

---

## ¿Para qué se usa?

- Mantener el historial claro.
- Identificar cuándo se integró una rama.
- Facilitar auditorías.
- Mejorar el seguimiento del desarrollo colaborativo.

---

## Diferencias

| Fast\-Forward | No Fast\-Forward |
| --- | --- |
| Historial lineal. | Crea commit de integración. |
| Más limpio. | Más trazabilidad. |
| Menos información histórica. | Más información histórica. |

---

## Evidencias solicitadas

Realizar capturas:

1. Antes de crear la rama.
2. Después de hacer commits en la rama.
3. Antes del merge.
4. Durante el merge.
5. Después del merge.
6. Resultado de:

```Shell
git log --graph --oneline --all
```

---

# E8. Uso de .gitignore

`.gitignore` permite indicar qué archivos o directorios no deben ser gestionados por Git.

Ejemplo para un proyecto web:

```Ignore
# Windows
Thumbs.db
Desktop.ini

# macOS
.DS_Store

# Visual Studio Code
.vscode/

# JetBrains
.idea/

# Dependencias
node_modules/

# Logs
*.log

# Variables sensibles
.env

# Caché
.cache/

# Archivos temporales
tmp/
temp/

# Archivos compilados
dist/
build/
```

---

## Archivos que incluiría en un proyecto web

- `node_modules/`
- `.env`
- `dist/`
- `build/`
- `.vscode/`
- `.idea/`
- `*.log`
- `.DS_Store`
- `Thumbs.db`

---

# E9. Pull Request

Una **Pull Request (PR)** es una solicitud para incorporar cambios de una rama a otra.

---

## ¿Cómo abrir una Pull Request?

1. Crear una rama:

```Shell
git checkout -b nueva-funcionalidad
```

1. Realizar cambios.
2. Hacer commit:

```Shell
git add .
git commit -m "Nueva funcionalidad"
```

1. Subir la rama:

```Shell
git push origin nueva-funcionalidad
```

1. Entrar en GitHub.
2. Pulsar **Compare & Pull Request**.
3. Revisar y crear la Pull Request.

---

## ¿Cómo hacer merge de una Pull Request?

Desde GitHub:

1. Abrir la Pull Request.
2. Revisar diferencias.
3. Pulsar **Merge Pull Request**.
4. Confirmar la operación.

---

## ¿Para qué es útil?

- Revisar código antes de integrarlo.
- Detectar errores.
- Facilitar el trabajo colaborativo.
- Mantener la calidad del proyecto.
- Registrar quién aprobó cada cambio.

---

## Evidencias solicitadas

Realizar capturas de:

1. Creación de la rama.
2. Commits realizados.
3. Rama subida a GitHub.
4. Pull Request creada.
5. Revisión de la Pull Request.
6. Merge realizado.
7. Estado final del repositorio.

---

# Bibliografía

- [Sistemas de Control de Versiones](https://git-scm.com/book/es/v1/Empezando-Acerca-del-control-de-versiones)
- [Git: Documentación Oficial](https://git-scm.com/doc)
- [GitHub: Documentación Oficial](https://github.com/features#documentation)
- [Guías GitHub](https://guides.github.com/)
- [Git: Una guía sencilla](https://rogerdudler.github.io/git-guide/index.es.html)
- [Una referencia visual de Git](http://marklodato.github.io/visual-git-guide/index-en.html)
- [Ayuda de GitHub en español](https://help.github.com/es)

