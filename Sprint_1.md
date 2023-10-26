## Flujo de trabajo:
![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Backend-Grupo01/assets/78186561/cee63f65-63f6-4f3b-a50d-774ea773dbec)

Propuesta de modificación:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/41591773-6185-4ea2-ab15-2ccb026b7e01)

_Nota:_ La zona demarcarda con lineas descontínuas azules es donde el equipo realiza la revisión de los pull request tanto de las ramas de Hotfix/HUX como Feat/HUX

Acción | Quíen | Cuándo | Dónde
-- | -- | -- | --
Revisar pull requests y dejar comentarios | Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando se envíen por alguno de los integrantes del equipo | En el grupo de slack compuesto por nosotros 4
Corregir los comentarios puestos en los pull requests | Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando alguien del equipo informa que hay comentarios | En el grupo de slack compuesto por nosotros 4
Revisar los comentarios corregidos en los pull requests | Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando alguien del equipo informa que los comentarios están corregidos | En el grupo de slack compuesto por nosotros 4
Mergear el pull request en la rama de develop | Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando los comentarios corregidos estén resueltos por quien reportó el comentario | En el repositorio remoto
Verificar que los jobs del GitHub Actions haya ejecutado correctamente| Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando se haya mergeado el pull request en la rama de develop | En el repositorio remoto
Mergear develop a master| Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando las historias de usuario estén terminadas en la rama develop y estemos a un día antes de la reunión de sprint review | En el repositorio remoto
Validar la versión de master en los 3 ambientes de Heroku| Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando las historias de usuario estén desplegadas en los 3 ambientes y estemos a un día antes de la reunión de sprint review | En el repositorio remoto
Las ramas feature se llamarán **Feat/HU0X** y son para desarrollar historias de usuario| Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando las historias de usuario estén desplegadas en los 3 ambientes y estemos a un día antes de la reunión de sprint review | En el repositorio remoto
Las ramas hotfix se llamarán **Hotfix/HU0X** y son para corregir historias de usuario| Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando las historias de usuario estén desplegadas en los 3 ambientes y estemos a un día antes de la reunión de sprint review | En el repositorio remoto
Cuando se finalice un sprint se realizara el merge a la rama main| Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando las historias de usuario estén desplegadas en los 3 ambientes y estemos a un día antes de la reunión de sprint review | En el repositorio remoto
Después de hacer el merge de la rama main se creará una rama release a partir del cual se generará el apk de la aplicación a liberar **[NUEVO PASO EN EL FLUJO DE TRABAJO DE GITFLOW]** | Ivan Sanchez, Diego Martin, Sebastian Pineda, Daniel Henao | Cuando las historias de usuario estén desplegadas en los 3 ambientes y estemos a un día antes de la reunión de sprint review | En el repositorio remoto

## Diseño arquitectónico del sistema

### Diagrama de clases:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/8056911b-1177-440b-a865-62fc128142d9)

### Diagrama de paquetes:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/28d9bef5-5828-47e7-acbb-eb081e18d66a)

### Diagrama de componentes:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/d33e6a49-6ddd-46b5-9753-6e8b268b4b1e)

## Estrategia de pruebas:

### Pruebas E2E manuales:

### Pruebas unitarias usando Espresso: