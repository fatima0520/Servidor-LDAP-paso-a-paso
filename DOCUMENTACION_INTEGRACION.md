# Integración de Apache con LDAP

La máquina `negocio` (192.168.57.7) tiene un servidor web Apache con una página privada en `/privado`. Para entrar, Apache no guarda los usuarios él mismo: pregunta al servidor LDAP de la máquina `ldap` (192.168.57.8) si el usuario y la contraseña son correctos.

## Cuenta de consulta (ldap-reader)

Apache necesita buscar usuarios en LDAP, pero no debe usar la cuenta de administrador, porque tiene demasiados permisos. Por eso se creó una cuenta solo para consultar: `cn=ldap-reader,dc=fati,dc=test` (está en el fichero `files/ldif/ldap-reader.ldif`).

Con `ldapsearch` se comprobó que esta cuenta puede buscar al usuario `jdoe` y ver los miembros del grupo `webusers`.


## Configuración de Apache

Se activaron los módulos `ldap` y `authnz_ldap`, y se creó el archivo `/etc/apache2/conf-available/ldap-auth.conf`. Este archivo protege la ruta `/privado` pidiendo usuario y contraseña, y comprueba los datos en LDAP.

- **URL LDAP:** `ldap://192.168.57.8:389/ou=Usuarios,dc=fati,dc=test?uid?sub?(objectClass=inetOrgPerson)`. Le dice a Apache dónde y cómo buscar:
  - `192.168.57.8:389`: el servidor LDAP y su puerto.
  - `ou=Usuarios,dc=fati,dc=test`: la carpeta del directorio donde están los usuarios.
  - `uid`: el dato que el usuario escribe como nombre (por ejemplo `jdoe`).
  - `sub`: busca también dentro de las subcarpetas.
- **Filtro:** `(objectClass=inetOrgPerson)`. Solo se tienen en cuenta las entradas que son personas.
- **Cuenta de consulta:** `AuthLDAPBindDN "cn=ldap-reader,dc=fati,dc=test"`. Apache entra en LDAP con esta cuenta para encontrar al usuario. Después comprueba la contraseña que ha escrito esa persona.
- **Autorización por grupo:** `Require ldap-group cn=webusers,ou=Grupos,dc=fati,dc=test`. Aunque la contraseña sea correcta, solo entran los miembros del grupo `webusers`. Con `AuthLDAPGroupAttribute memberUid` y `AuthLDAPGroupAttributeIsDN off`, Apache mira si el nombre de usuario (`uid`) está en la lista del grupo.

Este archivo contiene la contraseña de la cuenta de consulta, así que **no se sube al repositorio**.

## Pruebas

Con la contraseña correcta de `jdoe`, Apache deja entrar (`200 OK`):

![Acceso autorizado](image-1.png)

Con una contraseña incorrecta, Apache no deja entrar (`401 Unauthorized`):

![Acceso no autorizado](image-2.png)
