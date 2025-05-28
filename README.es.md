# Encuentra al Usuario Malicioso

Descarga la siguiente [máquina virtual con Ubuntu Server](https://storage.googleapis.com/breathecode/virtualbox/Ubuntu-Server-Find-Malicious-User.ova) y ejecuta la computadora en Virtual Box en tu ordenador.

Acabas de unirte al equipo de ciberseguridad de 4Geeks Academy. El equipo está actualmente configurando un servidor web con Ubuntu para la plataforma de E-Learning. Este equipo está compuesto por:

1. Alejandro
2. Daniela
3. Vanessa
4. Chema
5. Analista (Tú)

Tu contraseña y usuario es:

```bash
usuario: analista
contraseña: analista
```

Este laboratorio simula una situación realista en la que debes auditar la seguridad de un entorno compartido en Linux. Este laboratorio no busca que explotes vulnerabilidades ni analices logs del sistema. Todo el análisis se basa en la **exploración del sistema de archivos y la interpretación de evidencias accesibles como usuario regular**.

## Tu misión

1. **Explorar los directorios y archivos accesibles desde tu cuenta.** Usa comandos básicos como `ls`, `cat`, `cd`, `less`, y `unzip`.

2. **Leer contenido que revele intenciones maliciosas o uso indebido de privilegios.** Algunos usuarios han dejado pistas que pueden ser leídas por otros.

3. **Detectar permisos mal configurados.** Por ejemplo: archivos personales visibles para todos, o usuarios que guardan información sensible sin cifrado adecuado.

4. **Proponer y aplicar soluciones correctivas.** Una vez identificado el usuario malicioso, usa `sudo` para:
   - Revocar privilegios  
   - Eliminar archivos confidenciales  
   - Restaurar la seguridad del sistema

> ⚠️ El objetivo **no es hackear el sistema**, sino detectar un uso indebido de permisos dentro de un entorno compartido mal configurado.


## 💡 AYUDA

- La máquina Ubuntu que hemos diseñado no tiene interfaz gráfica, ya que el objetivo es que practiques tanto tus habilidades en la línea de comandos como tu capacidad para detectar configuraciones inseguras.
- Todas las pistas necesarias se encuentran **dentro del sistema de archivos**, especialmente en los directorios personales de los usuarios.
- Algunos archivos están protegidos por contraseñas y cifrado `.zip`. Presta atención a los nombres de usuario y apellidos que puedan ayudarte a acceder.
- El sistema de directorios principal donde vas a estar investigando activamente es el siguiente:

```bash
|- home
    |-alejandro
    |-analista
    |-chema
    |-daniela
    |-vanessa
    |-vboxuser
```
- Tu punto de partida para empezar a investigar seria `./home`.

> Al iniciar sesión, estarás ubicado en el directorio `/home/analista`

## ⚠️ Advertencia pedagogica

Te recordamos nuevamente que el objetivo de este laboratorio es desarrollar pensamiento crítico y buenas prácticas de auditoría en entornos compartidos. No es necesario realizar una escalada a root, ni acceder a logs ni modificar archivos del sistema más allá de lo estrictamente necesario.

