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