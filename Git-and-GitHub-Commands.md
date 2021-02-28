==================================
RESET
https://git-scm.com/docs/git-reset
==================================

Retroceder Commit conservando los cambios (1 = numero de saltos hacia atraz en los commits)
 - git reset --mixed HEAD~1

Revertir Commit conservando los cambios (1 = numero de saltos hacia atraz en los commits)
 - git reset --soft HEAD~1

Eliminar Commit (1 = numero de saltos hacia atraz en los commits)
 - git reset --hard HEAD~1

Actualizar eliminacion de commit en GitHub
 - git push origin <branch_name> -f

================
BORRADO DE RAMAS
================

Eliminar Repositorio Local
 - git branch -d <branch_name>

Eliminar Repositorio Remoto
 - git push origin --delete <branch_name>



 ===============================
ACTUALIZACION DE URL RAMA REMOTA
================================
Vizualizar url actual
 - git remote -v

Cambiar url remota del proyecto
 - git remote set-url origin <nueva_url>

 Actualizar informacion reposotorio Local
 - git remote update