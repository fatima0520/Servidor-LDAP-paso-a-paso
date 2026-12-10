# Integración de Apache con LDAP

Apache, en la máquina `negocio` (192.168.57.7), protege la ruta `/privado` y valida las credenciales de los usuarios directamente contra el servidor LDAP de la máquina `ldap` (192.168.57.8).

## Cuenta de consulta (ldap-reader)

Apache no usa la cuenta administradora. Se creó una cuenta de servicio, `cn=ldap-reader,dc=fati,dc=test` (fichero `files/ldif/ldap-reader.ldif`), que busca usuarios y lee la pertenencia a grupos. Se comprobó con `ldapsearch` que puede buscar a `jdoe` en `ou=Usuarios` y leer `memberUid` del grupo `webusers`. En esta práctica se usan las ACL predeterminadas de Debian, que no son una configuración de mínimo privilegio para producción.

## Configuración de Apache

Se habilitaron los módulos `ldap` y `authnz_ldap` y el archivo `/etc/apache2/conf-available/ldap-auth.conf`, que protege `<Location "/privado">` con autenticación básica contra LDAP.

- **URL LDAP:** `ldap://192.168.57.8:389/ou=Usuarios,dc=fati,dc=test?uid?sub?(objectClass=inetOrgPerson)`. Indica el servidor y el puerto, la base de búsqueda (`ou=Usuarios,dc=fati,dc=test`), el atributo de usuario (`uid`), el alcance (`sub`, todo el subárbol) y el filtro de entradas (`objectClass=inetOrgPerson`).
- **Cuenta de consulta:** `AuthLDAPBindDN "cn=ldap-reader,dc=fati,dc=test"`. Apache la usa para encontrar el DN del usuario y después valida la contraseña que este presenta.
- **Autorización por grupo:** `Require ldap-group cn=webusers,ou=Grupos,dc=fati,dc=test`, con `AuthLDAPGroupAttribute memberUid` y `AuthLDAPGroupAttributeIsDN off`, porque la pertenencia se compara con el nombre de usuario (`uid`) y no con su DN.

El archivo de configuración contiene la contraseña de la cuenta de consulta, por lo que no se sube al repositorio.

## Pruebas

Acceso con `jdoe` y su contraseña correcta (`200 OK`):

![Acceso autorizado](image-1.png)

Acceso con una contraseña incorrecta (`401 Unauthorized`):

![Acceso no autorizado](image-2.png)

## Aviso

La práctica usa HTTP y LDAP sin TLS deliberadamente, para centrarse en la integración. No debe usarse esta configuración en producción.