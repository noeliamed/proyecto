# Informe de pruebas

Todas las órdenes se ejecutan desde el directorio `ansible/`, con el
escenario levantado (`tofu apply` y `ansible-playbook site.yaml`). Antes de
empezar se definen dos variables de shell:

```
cd ansible
IP_WEB=$(awk -F'[ =]' '/^web /{print $3}' hosts)
OPT="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null"
```

## Modificación 1: disco independiente para MariaDB y SFTP restringido

Qué demuestra: los datos de MariaDB viven en un disco aparte, distinto del
del sistema, y el usuario `cliente1` solo puede subir ficheros a su directorio.

### 1.1. El disco independiente está montado y los datos de MariaDB viven en él

* Dónde: en mi equipo, en `ansible/`
* comprobación:

  ```
  virsh -c qemu:///system domblklist bd
  ansible bd -b -m shell -a "findmnt -n -o SOURCE,FSTYPE /var/lib/mariadb; mysql -N -e 'SELECT @@datadir'"
  ansible bd -b -m shell -a "systemctl stop mariadb && umount /var/lib/mariadb && echo ficheros_sin_disco=\$(ls -A /var/lib/mariadb | wc -l); mount /var/lib/mariadb && systemctl start mariadb && mysql -N guestbook -e 'SHOW TABLES'"
  ```

* Resultado esperado:
  * `domblklist`: dos discos, `vda` con `bd.qcow2` y `vdb` con `bd-datos.qcow2`.
  * `findmnt`: `/dev/vdb1 xfs`, y `mysql` devuelve `/var/lib/mariadb/`.
  * Con el disco desmontado aparece `ficheros_sin_disco=0` (el disco del
    sistema no tiene ningún dato de MariaDB) y, tras volver a montarlo, `SHOW TABLES`
    devuelve `messages`.

### 1.2. `cliente1` solo puede subir a su jaula: sin salir de ella, sin shell y sin contraseña

* Dónde: en mi equipo, en `ansible/` (la clave `claves/sftp_cliente1` la genera la receta)
* comprobación:

  ```
  printf 'pwd\nls\n' | sftp $OPT -i claves/sftp_cliente1 -b - cliente1@$IP_WEB
  printf 'cd /etc\n' | sftp $OPT -i claves/sftp_cliente1 -b - cliente1@$IP_WEB
  ssh $OPT -i claves/sftp_cliente1 cliente1@$IP_WEB
  sftp $OPT -o PubkeyAuthentication=no -o BatchMode=yes cliente1@$IP_WEB
  ```

* Resultado esperado:
  1. `Remote working directory: /` y un único directorio, `subidas`.
  2. Un error `No such file or directory` (dentro de la jaula `/etc` no existe).
  3. `This service allows sftp connections only.` y la conexión se cierra (sin shell).
  4. `Permission denied (publickey).` (no se admite contraseña).

## Modificación 2: servidor NFS que guarda lo subido por SFTP y Apache lo publica

Qué demuestra: lo que `cliente1` sube por SFTP no se guarda en `web` sino en
la máquina `nas`, y Apache lo sirve desde ahí.

### 2.1. `nas` exporta solo a `web` (y a `backup` en solo lectura) y `web` lo tiene montado

* Dónde: en mi equipo, en `ansible/`
* Comprobación:

  ```
  ansible nas -b -a "exportfs -v"
  ansible web -a "findmnt -n -o SOURCE,FSTYPE,TARGET /srv/sftp/cliente1/subidas"
  ```

* Resultado esperado:
  * `exportfs`: `/srv/nfs/ficheros` con `10.10.10.11(` ... `rw` ... `root_squash` ...`)` y
    `10.10.10.14(` ... `ro` ... `no_root_squash` ...`)`. Ninguna otra IP.
  * `findmnt`: `10.10.10.13:/srv/nfs/ficheros nfs4 /srv/sftp/cliente1/subidas`.

### 2.2. Un fichero subido por SFTP acaba en `nas`, con propietario 2001, y Apache lo publica

* Dónde: en mi equipo, en `ansible/`
* COmprobación:

  ```
  echo "prueba-informe-nfs" > /tmp/prueba_informe.txt
  echo "put /tmp/prueba_informe.txt subidas/prueba_informe.txt" | sftp $OPT -i claves/sftp_cliente1 -b - cliente1@$IP_WEB
  ansible nas -b -a "ls -ln /srv/nfs/ficheros/prueba_informe.txt"
  ansible web -a "curl -si -H 'Host: www.noelia.org' http://localhost/ficheros/prueba_informe.txt"
  ```

* Resultado esperado:
  * `ls -ln`: `-rw-r--r-- 1 2001 2001 19` ... `/srv/nfs/ficheros/prueba_informe.txt`
    (el fichero está físicamente en `nas`, con UID y GID 2001).
  * `curl`: `HTTP/1.1 200 OK` y, como cuerpo, `prueba-informe-nfs`.

## Modificación 3: copias de seguridad automáticas con verificación y restauración

Qué demuestra: la máquina `backup` copia la base de datos y los ficheros del
NAS, comprueba que las copias sirven, y con ellas se recuperan los datos tras
una pérdida.

### 3.1. La copia automática se ejecuta, queda verificada y está programada

* Dónde: en mi equipo, en `ansible/` (se lanza a mano lo que el cron lanzaría)
* Comprobación:

  ```
  ansible backup -b -a "/usr/local/bin/backup-todo"
  ansible backup -b -m shell -a "tail -4 /var/log/backup.log; cat /etc/cron.d/backup"
  ```

* Resultado esperado:
  * La primera orden termina con `CHANGED | rc=0`.
  * Las cuatro últimas líneas del registro son, por este orden: `BD OK` (con `N filas`),
    `NAS OK` (con `N ficheros`), `VERIFICACION BD OK` y `VERIFICACION NAS OK`.
  * `/etc/cron.d/backup` contiene una línea que ejecuta `/usr/local/bin/backup-todo`.

### 3.2. Si se pierden la base de datos y un fichero, se recuperan con `restore.yaml`

* Dónde: en mi equipo, en `ansible/`
* Comprobación:

  ```
  ansible bd -b -m shell -a "echo \"INSERT INTO messages (name, message, created_at) VALUES ('informe', 'prueba-restauracion', NOW());\" | mysql guestbook"
  ansible nas -b -m shell -a "echo contenido-restauracion > /srv/nfs/ficheros/prueba_restauracion.txt && chown 2001:2001 /srv/nfs/ficheros/prueba_restauracion.txt"
  ansible backup -b -a "/usr/local/bin/backup-todo"
  ansible bd -b -a "mysql guestbook -e 'DROP TABLE messages'"
  ansible nas -b -a "rm /srv/nfs/ficheros/prueba_restauracion.txt"
  ansible-playbook restore.yaml -e confirmar=si
  ansible bd -b -m shell -a "mysql -N guestbook -e \"SELECT COUNT(*) FROM messages WHERE message='prueba-restauracion'\""
  ansible nas -b -a "cat /srv/nfs/ficheros/prueba_restauracion.txt"
  ```

* Resultado esperado:
  * `restore.yaml` termina con `failed=0` y en la salida aparece `Base de datos restaurada`.
  * El `SELECT COUNT(*)` devuelve `1` (el mensaje borrado ha vuelto).
  * El último `cat` devuelve `contenido-restauracion` (el fichero borrado ha vuelto).
