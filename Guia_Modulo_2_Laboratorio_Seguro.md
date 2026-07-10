# Modulo 2 - Protegiendo el sistema operativo

## Objetivo del modulo

Aprender a crear un laboratorio seguro usando virtualizacion, para practicar ciberseguridad sin poner en riesgo el equipo principal.

En este modulo aparecen tres ideas centrales:

- **Host:** tu computadora real.
- **Guest:** la maquina virtual donde se hacen las pruebas.
- **Aislamiento:** separacion entre el entorno de practica y tu sistema real.

## Por que usamos una maquina virtual

Una maquina virtual permite instalar un sistema operativo invitado dentro de tu computadora. Para ciberseguridad esto es importante porque:

- Si una practica rompe algo, no afecta directamente al host.
- Se puede volver a un estado anterior usando snapshots.
- Se puede controlar la red para limitar el contacto con internet o con la red domestica.
- Permite documentar un entorno reproducible.

## Modos de red importantes en VirtualBox

| Modo | Que permite | Riesgo | Uso recomendado |
|---|---|---|---|
| NAT | La VM accede a internet usando la conexion del host | Bajo/Medio | Descargas, actualizaciones, practicas basicas |
| Red interna | La VM solo habla con otras VMs en la misma red interna | Bajo | Laboratorios aislados sin internet |
| Solo anfitrion / Host-only | La VM se comunica con el host y otras VMs host-only | Medio controlado | Laboratorios donde necesitas conexion entre host y guest |
| Puente / Bridged | La VM aparece como otro equipo dentro de la red real | Mas alto | Evitar en practicas iniciales salvo necesidad clara |

## Sistema recomendado para este curso

Para este laboratorio usaremos **Kali Linux en VirtualBox**. Kali es gratuito, open source y esta orientado a ciberseguridad, analisis forense y pruebas de penetracion eticas.

La opcion mas practica es descargar la **imagen prearmada oficial para VirtualBox** desde el sitio de Kali. Esto evita instalar desde cero con una ISO y reduce errores de configuracion inicial.

Sitios oficiales:

- Descarga de Kali: https://www.kali.org/get-kali/
- Guia oficial para imagen prearmada en VirtualBox: https://www.kali.org/docs/virtualization/import-premade-virtualbox/
- Guia oficial para instalacion manual en VirtualBox: https://www.kali.org/docs/virtualization/install-virtualbox-guest-vm/

## Instalacion de VirtualBox en Windows

Fuente oficial:

- Descarga de VirtualBox: https://www.virtualbox.org/wiki/Downloads
- Descarga alternativa oficial de Oracle: https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html

Pasos:

1. Entrar a la pagina oficial de descargas de VirtualBox.
2. Descargar **Windows hosts**.
3. Ejecutar el instalador como administrador.
4. Aceptar los componentes por defecto.
5. Confirmar la instalacion de interfaces de red virtuales cuando Windows lo solicite.
6. Reiniciar el equipo si el instalador lo pide.
7. Abrir VirtualBox y verificar que inicia correctamente.

Opcional:

- Instalar el **VirtualBox Extension Pack** desde la misma pagina oficial.
- Para uso personal o educativo suele estar permitido sin costo, pero conviene revisar la licencia antes de usarlo en contextos empresariales.

Verificaciones previas:

- Confirmar que la virtualizacion este activada en BIOS/UEFI.
- En Windows, revisar en el Administrador de tareas > Rendimiento > CPU que figure **Virtualizacion: Habilitada**.
- Si VirtualBox no permite iniciar VMs de 64 bits, probablemente la virtualizacion este desactivada o haya conflicto con Hyper-V.

## Recomendacion de red para este curso

Para el primer laboratorio, conviene elegir:

- **Red interna** si no necesitas internet dentro de la VM.
- **Solo anfitrion / Host-only** si necesitas comunicar tu host con la VM.
- **NAT** solo para instalar paquetes o actualizar el sistema.

Evitaria **Puente / Bridged** en esta etapa porque expone la VM como un dispositivo mas dentro de tu red domestica.

## Pasos sugeridos con Kali prearmado

1. Descargar la imagen oficial de Kali para VirtualBox desde `https://www.kali.org/get-kali/`.
2. Extraer el archivo `.7z` descargado.
3. Abrir VirtualBox.
4. Elegir **Add / Agregar** y seleccionar el archivo `.vbox` extraido.
5. Iniciar la maquina virtual.
6. Ingresar con las credenciales por defecto indicadas por Kali: `kali` / `kali`.
7. Apagar la VM.
8. Configurar la red en modo seguro segun la practica.
9. Crear el snapshot `Instalacion Base Limpia`.

## Configuracion inicial recomendada de la VM Kali

Antes del primer snapshot, revisar estos parametros en VirtualBox:

| Seccion | Valor recomendado | Motivo |
|---|---|---|
| General | Nombre claro, por ejemplo `Kali-Lab-Coderhouse` | Facilita documentar el laboratorio |
| Sistema > Memoria | 4096 MB si el host tiene 8 GB o mas; 2048 MB si el host tiene pocos recursos | Balance entre rendimiento y estabilidad del host |
| Sistema > Procesador | 2 CPU | Suficiente para practicas iniciales |
| Pantalla | 128 MB de memoria de video | Mejora la experiencia grafica |
| Red | NAT para actualizar; luego Red interna o Host-only para laboratorio | Reduce exposicion innecesaria |
| Portapapeles compartido | Desactivado al inicio | Evita transferencias accidentales entre host y guest |
| Carpetas compartidas | Desactivadas al inicio | Evita exponer archivos del host |

Flujo recomendado:

1. Primer arranque con NAT solo si necesitás actualizar Kali.
2. Abrir terminal en Kali y ejecutar actualizaciones basicas.
3. Apagar Kali.
4. Cambiar red a **Red interna** o **Solo anfitrion / Host-only** segun la practica.
5. Crear snapshot `Instalacion Base Limpia`.

## Snapshot recomendado

Despues de instalar el sistema operativo y dejarlo funcionando correctamente, crear un snapshot llamado:

`Instalacion Base Limpia`

Ese snapshot sirve como punto de restauracion antes de hacer pruebas.

## Entregable del modulo

El curso pide un repositorio o documentacion tipo README con:

1. Captura de la configuracion de red de VirtualBox.
2. Justificacion tecnica del modo de red elegido.
3. Captura del administrador de snapshots mostrando el snapshot inicial.
4. Explicacion breve del laboratorio creado.

## Checklist de seguridad

- [ ] VirtualBox instalado desde fuente oficial.
- [ ] Extension Pack instalado desde fuente oficial, si corresponde.
- [ ] ISO descargada desde sitio oficial.
- [ ] Recursos moderados asignados a la VM.
- [ ] Modo de red seleccionado conscientemente.
- [ ] Snapshot inicial creado.
- [ ] Capturas sin informacion sensible innecesaria.
