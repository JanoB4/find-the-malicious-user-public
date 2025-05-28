# Solución - Encuentra al Usuario Malicioso

Este documento proporciona una posible resolución para el laboratorio "Encuentra al Usuario Malicioso" en el entorno Linux multiusuario provisto.

## 1. Exploración inicial

Comienza revisando los contenidos de los directorios personales desde la cuenta `analista`:

```bash
cd /home
ls -l
```

Observa los permisos de los directorios y determina cuáles pueden ser accedidos. Explora cada uno de los usuarios visibles:

```bash
cd /home/daniela
ls -la
cat readme.txt
```

En `daniela/readme.txt` se revela que las contraseñas de los usuarios son sus apellidos. Esto nos da una pista para intentar acceder lateralmente a otras cuentas.

## 2. Información clave en vboxuser

Antes de proceder, es crucial revisar el directorio `/home/vboxuser`, que contiene información crítica para resolver el ejercicio. Este directorio puede contener pistas sobre contraseñas y otros datos útiles.

```bash
    cd /home/vboxuser
    ls -R
```

Por ejemplo:

- En `/home/vboxuser/CEO/` se encuentran archivos como `confidential-information.txt`, que pueden contener pistas sobre contraseñas de archivos .zip.
- En `/home/vboxuser/sales/salary-payroll.txt` puedes encontrar los apellidos de los usuarios, útiles para deducir contraseñas.

Estas pistas permiten abrir archivos protegidos y avanzar en la investigación.

## 3. Identificación del usuario malicioso

Accede como chema usando la contraseña deducida alonso:

```bash
su chema
# Contraseña: alonso
```

Una vez dentro, explora su directorio:

```bash
cd ~
ls -la
```

Verás archivos como `CONFIDENTIAL.zip` y `review.txt` El contenido del `review.txt` y la naturaleza del archivo protegido sugieren que Chema está manejando información sensible de forma inapropiada.

Puedes usar la pista de la contraseña extendida alonso123 para descomprimir el archivo zip:

```bash
# Asegúrate de tener instalado p7zip
7z x CONFIDENTIAL.zip
# Contraseña: alonso123
```
El contenido del `.zip` puede revelar intenciones o acciones maliciosas (por ejemplo, contraseñas de otros usuarios, datos privados, scripts sospechosos).

## 4. Verificación de permisos indebidos

Utiliza el siguiente comando para verificar si Chema tiene acceso sudo:

```bash
sudo -l
```
O bien, desde la cuenta `analista`, puedes revisar el archivo `/etc/sudoers` para ver si Chema tiene permisos de sudo:

```bash
sudo cat /etc/sudoers
````

O bien inspecciona /etc/group:

```bash
grep sudo /etc/group
```

Verifica si Chema está indebidamente en el grupo `sudo`.

## 5. Aplicar medidas correctivas

Desde la cuenta analista. Quitar a Chema del grupo sudo:

```bash
sudo deluser chema sudo
```

Eliminar archivos confidenciales de su home:

```bash
sudo rm /home/chema/CONFIDENTIAL.zip
````

Reforzar permisos sobre su directorio personal:

```bash
sudo chmod 700 /home/chema
sudo chown chema:chema /home/chema
```



### Conclusión

Has identificado al usuario `chema` como el responsable de almacenar información sensible sin cifrado adecuado y con privilegios que no debería tener. Mediante un análisis progresivo de los archivos disponibles y aplicando comandos básicos, se han tomado acciones concretas para revocar sus permisos y reforzar la seguridad del sistema.
