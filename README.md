# Servidor-LDAP-paso-a-paso

Práctica de configuración de un servidor LDAP con OpenLDAP, integrado después con Apache.

## Infraestructura (Vagrant)

Se despliegan tres máquinas basadas en `debian/bookworm64` mediante el `Vagrantfile`:

| Máquina | Nombre | IP |
|---------|--------|----|
| dns | dns.fati.test | 192.168.57.5 |
| negocio | negocio.fati.test | 192.168.57.7 |
| ldap | ldap.fati.test | 192.168.57.8 |

## Instalación de OpenLDAP

En la máquina `ldap` se instalan los paquetes `slapd` y `ldap-utils`, y se reconfigura `slapd` con el dominio `fati.test` y la organización `Empresa S.A.`.

Verificación de la estructura base del árbol (DIT):

```bash
sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=fati,dc=test"
```

![salida del comando ldapsearch.](ldapsearch.png)

## Estructura del directorio (LDIF)

Las unidades organizativas `Usuarios` y `Grupos` se definen en `files/ldif/unidades_organizativas.ldif` y se cargan con `ldapadd`.

![Salida esperada del comando ldapadd](ldapadd1.png)

El grupo `webusers` se define en `files/ldif/grupos.ldif` y se carga también con `ldapadd`.

![Salida del comando ldapadd](ldapadd2.png)

## Usuario de prueba (jdoe)

La contraseña de `jdoe` se cifra con `slappasswd` y el hash obtenido se guarda en el campo `userPassword` de `files/ldif/usuarios.ldif`.

![contraseña cifrada con el comando slappasswd ](slappasswd.png)

El usuario se carga en el servidor con:

```bash
ldapadd -x -D "cn=admin,dc=fati,dc=test" -W -f /vagrant/files/ldif/usuarios.ldif
```

![Salida esperada del comando ldapadd](ldapadd3.png)

## Comprobación de la autenticación (LDAP Bind)

Con la contraseña correcta, `ldapwhoami` devuelve el DN del usuario:

![Salida del comando ldapwhoami con contraseña correcta](ldapwhoami1.png)

Con una contraseña equivocada, el servidor rechaza el acceso (`Invalid credentials (49)`):

![Salida del comando ldapwhoami con contraseña  incorrcta](ldapwhoami2.png)

## Integración de Apache con LDAP

Apache, en la máquina `negocio`, protege la ruta `/privado` y valida las credenciales de los usuarios contra el servidor LDAP.

Primero se crea una cuenta de consulta, `ldap-reader`, para que Apache busque usuarios sin usar la cuenta administradora. Su contraseña se cifra con `slappasswd` y el hash se guarda en `files/ldif/ldap-reader.ldif`:

![hash con slappasswd](image.png)

Después se carga con `ldapadd` y se comprueba con `ldapsearch` que puede buscar a `jdoe` y leer el grupo `webusers`.

En `negocio` se instala Apache, se crea la página `/var/www/html/privado/index.html` y se configura la autenticación LDAP en `ldap-auth.conf`, con autorización por pertenencia al grupo `webusers`. Este archivo contiene una contraseña, por lo que no se sube al repositorio.

Acceso a `/privado` con la contraseña correcta de `jdoe` (`200 OK`):

![alt text](image-1.png)

Acceso con una contraseña incorrecta (`401 Unauthorized`):

![alt text](image-2.png)