# Reporte Tecnico de Configuracion - Laboratorio Seguro con VirtualBox

## Autor

Adrian Montiel

## Objetivo

Este reporte documenta la creacion y configuracion inicial de una maquina virtual para practicas de ciberseguridad. El objetivo es contar con un entorno controlado, actualizado y recuperable mediante snapshots, reduciendo el riesgo para el sistema operativo principal.

## Entorno utilizado

| Componente | Descripcion |
|---|---|
| Host | Computadora personal del estudiante |
| Hipervisor | Oracle VirtualBox |
| Guest | Maquina virtual de practica |
| Sistema operativo invitado | Kali Linux |
| Usuario de trabajo | kali |
| Red inicial requerida | NAT |
| Red aislada para laboratorio | Red interna, intnet |
| Snapshot requerido | Hardening Inicial |

## 1. Eleccion del sistema operativo

Se eligio **Kali Linux** porque es una distribucion gratuita y ampliamente utilizada en ciberseguridad. Incluye herramientas orientadas a analisis de redes, auditorias, pruebas de seguridad y aprendizaje practico.

En lugar de instalar desde una ISO manual, se utilizo una imagen prearmada oficial para VirtualBox. Esto reduce errores de instalacion y permite comenzar rapidamente con una configuracion funcional.

## 2. Creacion de la maquina virtual

La maquina virtual fue importada en VirtualBox a partir de la imagen oficial de Kali Linux para VirtualBox.

Recursos asignados:

- Memoria RAM: 2048 MB.
- Procesadores: 2 CPU.
- Video: 128 MB.
- Disco virtual: imagen prearmada de Kali Linux.

Estos recursos son moderados y suficientes para comenzar, evitando consumir en exceso los recursos del host.

## 3. Configuracion de red inicial en NAT

La consigna solicita configurar la red en modo **NAT** antes de iniciar la maquina por primera vez.

NAT permite que la maquina virtual tenga salida a internet a traves del host, sin quedar visible como un equipo independiente dentro de la red domestica. Esto es util para descargar actualizaciones y preparar el sistema con menor exposicion que el modo puente.

![Configuracion de red NAT](evidencias/01-red-nat-inicial.png)

## 4. Usuario con permisos limitados

En Kali se trabaja con el usuario `kali`, no directamente como `root`. Esto es importante porque trabajar siempre como administrador aumenta el riesgo de ejecutar acciones peligrosas o modificar el sistema accidentalmente.

Cuando se requiere una tarea administrativa, se utiliza `sudo`, elevando privilegios solo para ese comando puntual.

Comandos sugeridos para evidenciarlo:

```bash
whoami
id
groups kali
```

La evidencia muestra que el usuario activo es `kali` y que pertenece al grupo `sudo`, por lo que puede elevar privilegios cuando sea necesario, sin trabajar permanentemente como `root`.

![Usuario limitado kali](evidencias/02-usuario-limitado-kali.png)

## 5. Actualizacion del sistema

Como medida de hardening basico, se actualiza el sistema operativo. Mantener el sistema actualizado reduce riesgos asociados a paquetes vulnerables o desactualizados.

Comandos utilizados:

```bash
sudo apt update
sudo apt upgrade -y
```

La evidencia muestra que, luego de ejecutar nuevamente los comandos, el sistema informa que todos los paquetes estan actualizados y que no hay paquetes pendientes de actualizacion.

![Sistema actualizado](evidencias/03-sistema-actualizado.png)

## 6. Snapshot inicial

La consigna solicita apagar la maquina virtual y crear un snapshot llamado **Hardening Inicial**.

El snapshot permite volver a un estado conocido y estable si una practica genera errores, cambios no deseados o una configuracion insegura.

![Snapshot Hardening Inicial](evidencias/04-snapshot-hardening-inicial.png)

## 7. Configuracion de red aislada para practicas posteriores

Luego de realizar las actualizaciones iniciales, se configuro la red en **Red interna** con nombre `intnet`.

Esta configuracion permite mantener el laboratorio controlado y limitar la exposicion de la maquina virtual. A diferencia del modo puente, la VM no queda publicada como un dispositivo mas dentro de la red domestica, lo que reduce la superficie de ataque.

![Configuracion de red interna](evidencias/07-red-interna-laboratorio.png)

## 8. Buenas practicas aplicadas

- Se utilizo una imagen oficial de Kali Linux.
- Se asignaron recursos moderados a la VM.
- Se uso NAT para permitir actualizaciones iniciales sin exponer la VM como equipo independiente.
- Se evito el modo puente para no hacer visible la VM en la red domestica.
- Se trabaja con usuario `kali` y uso puntual de `sudo`.
- Se creo una instantanea inicial para recuperacion.
- Se documentaron capturas como evidencia del proceso.

## Conclusion

La configuracion realizada permite contar con un laboratorio seguro para practicas iniciales de ciberseguridad. El uso de VirtualBox, Kali Linux, red NAT para actualizaciones, usuario no root y snapshot inicial permite reducir riesgos y mantener un entorno recuperable. Para practicas posteriores, la red interna aporta una capa adicional de aislamiento frente a la red domestica.
