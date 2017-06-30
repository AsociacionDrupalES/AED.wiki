## Pasos preliminares: preparación del repo local

1. Debes tener una cuenta abierta en [Github](https://github.com/). Loguéate a tu cuenta.

2. Accede al repo de la AED en Github [https://github.com/AsociacionDrupalES/AED](https://github.com/AsociacionDrupalES/AED) y haz un fork a tu cuenta:

![aed-contribuir-1](https://user-images.githubusercontent.com/12266539/27069861-ecd54da0-5016-11e7-93ba-e9f464597529.jpg)

3. Clona a tu máquina local la rama *dev* del fork de tu cuenta:
```
$ git clone -b dev https://github.com/tuCuenta/AED.git
```
4. Añade el repo de la AED como remoto con el nombre **_upstream_**:
```
$ cd AED
$(dev) git remote add upstream https://github.com/AsociacionDrupalES/AED
```
De manera que la estructura de repos quedaría así:

![aed-repos](https://user-images.githubusercontent.com/12266539/27069864-ed04f276-5016-11e7-9376-28ea124111dc.jpg)

## Cómo contribuir a un issue

1. Busca algún issue abierto al que quieras contribuir con un parche, o bien crea uno nuevo con algún error en la web que hayas detectado. Antes de abrir un nuevo issue, asegúrate que no hay ninguno abierto igual o relacionado.


2. Antes de hacer algún cambio, sincroniza tus repos local y remoto para incorporar
hasta el último commit en la rama dev del repo de la AED (mainstream):
```
$(dev) git pull upstream dev
$(dev) git push origin dev
```
3. Importa la configuración que viene del repo a tu BBDD local, ya que puede haber cambiado:
```
$(dev) drush cim
```

3. Crea un sub-rama para la issue en tu rama *dev* local. Para nombrar la rama utiliza el formato '_<num.issue>-<descripción>_':
```
$(dev) git checkout -b nn-myIssue dev
```

4. Haz los cambios que desees en los ficheros fuente y/o mediante la UI (exporta la configuración en este caso). Finalmente haz commit:
```
$(nn-myIssue) drush cex
$(nn-myIssue) git commit -am "Your message"
```

5. Haz *push* a tu repo remoto en Github (el que has forkeado)
```
$(nn-myIssue) git push --set-upstream origin nn-myIssue
```

6. *Desde el repo de la AED* crea un pull request:

![aed-contribuir-2a](https://user-images.githubusercontent.com/12266539/27069863-ed0256d8-5016-11e7-85c9-78acf486b74a.jpg)

> **MUY IMPORTANTE: No olvides seleccionar como rama con la que comparar la 'dev' del repo de la AED** (púlsa el enlace _compare across forks_ para mostrar las ramas). Tampoco olvides asignarte el pull request y sobre todo, *asignar a un reviewer* (al menos a nuestro amigo @capynet)

![aed-contribuir-2b](https://user-images.githubusercontent.com/12266539/27069862-ecfbcb2e-5016-11e7-866c-cba5badd64c5.jpg)

7. *Tras la aceptación de tu pull request*, borra la rama *myIssue* en tu repo local y remoto:
```
$(dev) git branch -d nn-myIssue
$(dev) git push origin --delete nn-myIssue
```

**¡Y ya está! Ahora a por el próximo issue... :)**

(_Y perdonad por el spanglish y las patadas al diccionario, pero nosotros nos entendemos..._)