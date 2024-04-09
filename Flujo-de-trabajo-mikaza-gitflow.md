## Flujo de trabajo para el proyecto MiKa Za
### GitFlow:


**Branches principales:** 
* master: Representa la última versión estable del proyecto
* develop: Representa el estado actual del desarrollo, incluyendo todas las funcionalidades completadas que aún no se han lanzado.  


**Branches de funcionalidad:** 
* feature/HUXXX: Se utilizan para desarrollar nuevas funcionalidades. Se crean a partir de develop y se fusionan de vuelta en develop una vez que la funcionalidad está completa.  


**Branches de publicación:** 
* release/version-x.x.x: Se utilizan para preparar una nueva versión del software para ser lanzada. Se crean a partir de develop y una vez que están listas se fusionan tanto en develop como en master.
* hotfix/nombre: Se utilizan para corregir problemas críticos en la versión actual del software que se encuentra en master. Se crean a partir de master y una vez que están listas se fusionan tanto en master como en develop.  


Por lo que, el flujo de trabajo será de la siguiente manera:
* Se crea una rama feature a partir de develop para trabajar en una nueva funcionalidad.
* Una vez que la funcionalidad está completa, se fusiona la rama feature de vuelta en develop.
* Se crea una rama release a partir de develop para preparar una nueva versión del software.
* Una vez que la versión está lista, se fusiona la rama release tanto en develop como en master.  


Si surge un problema crítico en la versión en master, se crea una rama hotfix a partir de master, se corrige el problema y se fusiona de vuelta en master y develop.
