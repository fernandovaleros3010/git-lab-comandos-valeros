\# Laboratorio: Git — comandos esenciales (`git-lab-comandos-valeros`)



Repositorio práctico reproducible con los 12 ejercicios de flujo de trabajo, ramas, resolución de conflictos, reescritura/recuperación del historial, remotos, diagnóstico, limpieza y etiquetado en Git.



\## Requisitos previos

\- Git instalado y accesible desde la terminal.

\- Una cuenta y repositorio remoto vacío en GitHub/GitLab para el paso de remotos (`origin`).



\## Reproducción paso a paso



1\. \*\*Inicialización y primer commit:\*\* se inicializa el repositorio con `git init -b main`, se configuran `user.name` y `user.email` y se registra el primer commit con `git add` y `git commit`.

2\. \*\*Ciclo básico:\*\* se modifican y crean archivos, se inspeccionan diferencias con `git diff`, se preparan con `git add`, se confirman con `git commit` y se revisa el historial con `git log`.

3\. \*\*Ramas:\*\* se crea y cambia a una rama de trabajo con `git switch -c feature/saludo` y se regresa a `main` con `git switch main`.

4\. \*\*Merge con conflicto y resolución:\*\* se editan líneas coincidentes en `config.txt` en dos ramas distintas, se ejecuta `git merge`, se resuelve el conflicto manualmente, se marca con `git add` y se completa la fusión.

5\. \*\*Rebase interactivo:\*\* se crean commits intermedios en una rama y se ordenan/combinan con `git rebase -i` antes de integrar el resultado en `main`.

6\. \*\*Stash:\*\* se guardan cambios sin terminar con `git stash push`, se cambia de rama y se recuperan con `git stash pop`.

7\. \*\*Deshacer (`revert` vs `reset --hard`):\*\* en una rama desechable se compara `git revert` (crea un commit inverso manteniendo el historial) frente a `git reset --hard` (descarta commits y cambios en el árbol de trabajo).

8\. \*\*Recuperación con `reflog`:\*\* tras retroceder con `git reset --hard`, se localiza el commit anterior mediante `git reflog` y se recupera con `git cherry-pick`.

9\. \*\*Remotos:\*\* se añade el remoto `origin` con `git remote add origin`, se sube la rama inicial con `git push -u origin main` y se sincronizan cambios con `git pull --rebase origin main`.

10\. \*\*`cherry-pick` y `bisect`:\*\* se copia un commit específico con `git cherry-pick` y se acota un commit problemático con `git bisect start` / `good` / `bad` / `reset`.

11\. \*\*Limpieza con `git clean`:\*\* primero se previsualiza con `git clean -nd` y después se borran archivos y carpetas no rastreados con `git clean -fd`.

12\. \*\*Etiquetas:\*\* se crea la etiqueta anotada `v1.0.0` con `git tag -a v1.0.0 -m "..."` y se inspecciona con `git show v1.0.0`.



\## Riesgo de `git clean -fd`

`git clean -fd` elimina de forma \*\*permanente\*\* todos los archivos y directorios \*untracked\* (no rastreados por Git) y no ignorados que haya en el directorio de trabajo. A diferencia de los commits, \*\*estos archivos no pasan por el historial de Git ni aparecen en `git reflog`\*\*, por lo que no se pueden recuperar fácilmente con Git una vez borrados. Siempre conviene comprobar primero con `git clean -nd` (`--dry-run`).

