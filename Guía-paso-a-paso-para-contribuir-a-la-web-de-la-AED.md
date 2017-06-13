## Pasos preliminares: preparación del repo local

1. Debes tener una cuenta abierta en [Github](https://github.com/).

2. Accede al repo de la AED en Github [https://github.com/AsociacionDrupalES/AED](https://github.com/AsociacionDrupalES/AED) y haz un fork a tu cuenta:

![](https://asociaciondrupal.es/sites/default/files/isologo-aed-black-145x41_0.png)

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

![](https://asociaciondrupal.es/sites/default/files/isologo-aed-black-145x41_0.png)

## Cómo contribuir a un issue

1. Busca algún issue abierto al que quieras contribuir con un parche, o bien crea uno nuevo con algún error en la web que hayas detectado. Antes de abrir un nuevo issue, asegúrate que no hay ninguno abierto igual o relacionado.


2. Antes de hacer ningún cambio, sincroniza tus repos local y remoto para incorporar
hasta el último commit en la rama dev del repo de la AED (mainstream):
```
$(dev) git pull upstream dev
$(dev) git push origin dev
```

3. Crea un sub-rama para la issue en tu rama *dev* local:
```
$(dev) git checkout -b myIssue dev
```

4. Haz los cambios que desees en los ficheros fuente y comitéalos:
```
$ git commit -am "Your message"
```

5. Haz *push* a tu repo remoto en Github (el que has forkeado)
```
$ git push origin myIssue
```

6. Crea un pull request desde el repo de la AED. Al crearlo, no olvides pinchar en
*compare across forks* para que aparezcan las ramas del fork de tu cuenta en los desplegables.

**MUY IMPORTANTE: No olvides seleccionar como rama con la que comparar la 'dev' del repo de la AED** 

![](https://asociaciondrupal.es/sites/default/files/isologo-aed-black-145x41_0.png)

7. *Tras la aceptación de tu pull request*, borra la rama *myIssue* en tu repo local y remoto:
```
git branch -d myIssue
git push origin --delete myIssue
```

**¡Y ya está! Ahora a por el próximo issue... :)**
