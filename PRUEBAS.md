## Modificación 1: disco independiente para MariaDB y SFTP restringido

Qué demuestra: los datos de MariaDB viven en un disco aparte, distinto del
del sistema, y el usuario `cliente1` solo puede subir ficheros a su directorio.

### 1.1. El disco independiente está montado y los datos de MariaDB viven en él

* Dónde: dentro de la máquina `bd`
* Orden:

  ```
  lsblk -f
  findmnt -n -o SOURCE,FSTYPE /var/lib/mariadb
  sudo mysql -N -e "SELECT @@datadir"
  sudo systemctl stop mariadb
  sudo umount /var/lib/mariadb
  ls -A /var/lib/mariadb | wc -l
  sudo mount /var/lib/mariadb
  sudo systemctl start mariadb
  sudo mysql -N guestbook -e "SHOW TABLES"
  ```

* Resultado esperado:
  * `lsblk -f`: una línea `vdb1` con `xfs`, etiqueta `datosbd` y punto de montaje `/var/lib/mariadb`.
  * `findmnt`: `/dev/vdb1 xfs`.
  * `SELECT @@datadir`: `/var/lib/mariadb/`.
  * Con el disco desmontado, `ls -A ... | wc -l` devuelve `0`: el disco del sistema no
    contiene ningún dato de MariaDB.
  * Tras volver a montarlo, `SHOW TABLES` devuelve `messages`.

### 1.2. `cliente1` solo puede subir a su jaula: sin salir de ella, sin shell y sin contraseña

* Dónde: en mi equipo, en `ansible/` (la clave `claves/sftp_cliente1` la genera la receta)
* Orden:

  ```
  sftp -o StrictHostKeyChecking=no -i claves/sftp_cliente1 cliente1@<IP NAT de web>
  sftp> pwd
  sftp> ls
  sftp> cd /etc
  sftp> exit
  ssh -o StrictHostKeyChecking=no -i claves/sftp_cliente1 cliente1@<IP NAT de web>
  sftp -o StrictHostKeyChecking=no -o PubkeyAuthentication=no cliente1@<IP NAT de web>
  ```

* Resultado esperado:
  1. `pwd` devuelve `Remote working directory: /` y `ls` muestra un único directorio, `subidas`.
  2. `cd /etc` da un error `No such file or directory` (dentro de la jaula `/etc` no existe).
  3. `ssh` responde `This service allows sftp connections only.` y cierra la conexión (no hay shell).
  4. El último `sftp` responde `Permission denied (publickey).` (no se admite contraseña).

## Modificación 2: servidor NFS que guarda lo subido por SFTP y Apache lo publica

Qué demuestra: lo que `cliente1` sube por SFTP no se guarda en `web` sino en
la máquina `nas`, y Apache lo sirve desde ahí.

### 2.1. `nas` exporta solo a `web` (y a `backup` en solo lectura) y `web` lo tiene montado

* Dónde: dentro de `nas` y dentro de `web`
* Orden:

  En `nas`:

  ```
  sudo exportfs -v
  ```

  En `web`:

  ```
  findmnt -n -o SOURCE,FSTYPE,TARGET /srv/sftp/cliente1/subidas
  ```

* Resultado esperado:
  * En `nas`, el directorio `/srv/nfs/ficheros` aparece exportado solo a dos clientes:
    `10.10.10.11(` ... `rw` ... `root_squash` ... `)` y
    `10.10.10.14(` ... `ro` ... `no_root_squash` ... `)`.
  * En `web`: `10.10.10.13:/srv/nfs/ficheros nfs4 /srv/sftp/cliente1/subidas`.

### 2.2. Un fichero subido por SFTP acaba en `nas`, con propietario 2001, y Apache lo publica

* Dónde: en mi equipo (subida), dentro de `nas` y dentro de `web`
* Orden:

  En mi equipo, en `ansible/`:

  ```
  echo "prueba-informe-nfs" > /tmp/prueba_informe.txt
  sftp -o StrictHostKeyChecking=no -i claves/sftp_cliente1 cliente1@<IP NAT de web>
  sftp> put /tmp/prueba_informe.txt subidas/prueba_informe.txt
  sftp> exit
  ```

  En `nas`:

  ```
  ls -ln /srv/nfs/ficheros/prueba_informe.txt
  ```

  En `web`:

  ```
  curl -si -H "Host: www.noelia.org" http://localhost/ficheros/prueba_informe.txt
  ```

* Resultado esperado:
  * `put` termina con `100%` y sin error.
  * En `nas`: `-rw-r--r-- 1 2001 2001 19` ... `/srv/nfs/ficheros/prueba_informe.txt`
    (el fichero está físicamente en `nas`, con UID y GID 2001).
  * En `web`: `HTTP/1.1 200 OK` y, como cuerpo, `prueba-informe-nfs`.

## Modificación 3: copias de seguridad automáticas con verificación y restauración

Qué demuestra: la máquina `backup` copia la base de datos y los ficheros del
NAS, comprueba que las copias sirven, y con ellas se recuperan los datos tras
una pérdida.

### 3.1. La copia automática se ejecuta, queda verificada y está programada

* Dónde: dentro de la máquina `backup` (se lanza a mano lo que el cron lanzaría)
* Orden:

  ```
  sudo /usr/local/bin/backup-todo; echo "salida: $?"
  sudo tail -4 /var/log/backup.log
  cat /etc/cron.d/backup
  ```

* Resultado esperado:
  * `salida: 0`.
  * Las cuatro líneas del registro, por este orden: `BD OK` (con `N filas`),
    `NAS OK` (con `N ficheros`), `VERIFICACION BD OK` (con `filas restauradas`) y
    `VERIFICACION NAS OK` (con `ficheros verificados`).
  * `/etc/cron.d/backup` contiene una línea que ejecuta `/usr/local/bin/backup-todo`.

### 3.2. Si se pierden la base de datos y un fichero, se recuperan con `restore.yaml`

* Dónde: dentro de `bd`, de `nas` y de `backup`, y en mi equipo (`ansible/`)
* Orden, en este orden y cada paso en su terminal:

  1. En `bd`:

     ```
     sudo mysql guestbook -e "INSERT INTO messages (name, message, created_at) VALUES ('informe', 'prueba-restauracion', NOW());"
     ```

  2. En `nas`:

     ```
     echo contenido-restauracion | sudo tee /srv/nfs/ficheros/prueba_restauracion.txt
     sudo chown 2001:2001 /srv/nfs/ficheros/prueba_restauracion.txt
     ```

  3. En `backup`:

     ```
     sudo /usr/local/bin/backup-todo; echo "salida: $?"
     ```

  4. En `bd` (se pierde la tabla):

     ```
     sudo mysql guestbook -e "DROP TABLE messages;"
     ```

  5. En `nas` (se pierde el fichero):

     ```
     sudo rm /srv/nfs/ficheros/prueba_restauracion.txt
     ```

  6. En mi equipo, en `ansible/`:

     ```
     ansible-playbook restore.yaml -e confirmar=si
     ```

  7. En `bd`:

     ```
     sudo mysql -N guestbook -e "SELECT COUNT(*) FROM messages WHERE message='prueba-restauracion';"
     ```

  8. En `nas`:

     ```
     cat /srv/nfs/ficheros/prueba_restauracion.txt
     ```

* Resultado esperado:
  * Paso 3: `salida: 0`.
  * Paso 6: termina con `failed=0` y en la salida aparece `Base de datos restaurada`.
  * Paso 7: devuelve `1` (el mensaje borrado ha vuelto).
  * Paso 8: devuelve `contenido-restauracion` (el fichero borrado ha vuelto).
