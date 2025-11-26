# Guía Maestra de Actualización: Aruba 2530 (AOS-S)

**Objetivo:** Actualizar el firmware de la versión `YA.16.06` a la `YA.16.11` (o superior) para solucionar problemas de compatibilidad con transceptores SFP.



### FASE 0: Preparativos (Lo que necesitas)

1.  **Software de Servidor TFTP:** Descarga **Tftpd64** (es gratis, ligero y estándar).
2.  **El archivo de Firmware:**
    *   Descárgalo de [Aruba Support Portal](https://asp.arubanetworks.com/downloads).
    *   Busca tu modelo (2530) y asegúrate de que el archivo empiece por **YA** (Ejemplo: `YA_16_11_0014.swi`).
    *   *Tip:* Coloca este archivo en la misma carpeta donde instalaste Tftpd64.
3.  **Cable de Consola:** Fundamental por si pierdes acceso por red.
4.  **Cable de Red (Ethernet):** Para transferir el archivo.



### FASE 1: Diagrama de Conexión y Red

Para evitar problemas con la red corporativa, haremos esto de forma **local y aislada**.

**Diagrama Físico:**
```text
      [ LAPTOP ] <===========================> [ SWITCH ARUBA ]
          |                                          |
          |--- (Cable Ethernet UTP) ---> Puerto 1 ---|
          |                                          |
          |--- (Cable Consola USB) ----> Puerto Consola


**Configuración IP (Ejemplo):**
Necesitamos que tu laptop y el switch estén en el mismo rango para que "se vean".

1.  **En tu Laptop:**
    *   Desactiva el Wi-Fi.
    *   Configura la tarjeta de red Ethernet con IP fija:
        *   IP: `192.168.1.10`
        *   Máscara: `255.255.255.0`
    *   **MUY IMPORTANTE:** Desactiva temporalmente el **Firewall de Windows**. (El Firewall bloquea el TFTP y es la causa #1 de errores).

2.  **En el Switch (Vía Consola):**
    Asignaremos una IP temporal a la VLAN 1 para la transferencia.
    ```bash
    config terminal
    vlan 1
    ip address 192.168.1.1 255.255.255.0
    exit
    exit
    ```

3.  **Prueba de conexión:**
    Desde tu laptop, abre CMD y escribe: `ping 192.168.1.1`. Si responde, estamos listos.



### FASE 2: El Backup (Seguro de Vida)

Antes de tocar nada, guardamos la configuración actual.

**Opción A: Método Rápido (Texto)**
1.  En tu terminal (Putty/TeraTerm), activa el log o prepárate para copiar.
2.  Ejecuta:
    ```bash
    no page  <-- (Evita que te pida presionar espacio para avanzar)
    show running-config
    ```
3.  Copia todo el texto que salió en pantalla y pégalo en un Bloc de Notas. Guárdalo como `backup_config_2530.txt`.

**Opción B: Método Profesional (TFTP)**
Si ya tienes el Tftpd64 abierto:
```bash
copy startup-config tftp 192.168.1.10 backup_config.cfg
```
*(Comentario: Copia la config de arranque hacia tu servidor TFTP 192.168.1.10 con el nombre backup_config.cfg)*



### FASE 3: La Actualización (Paso a Paso)

El switch tiene dos particiones: **Primary** (donde estás ahora) y **Secondary**.
**Estrategia:** Actualizaremos la **Secondary Image**.
*¿Por qué?* Si algo falla o la luz se corta durante el proceso, tu imagen "Primary" sigue intacta y el switch podrá arrancar. Es lo más seguro.

**Pasos:**

1.  Abre **Tftpd64** en tu laptop. Asegúrate de que en "Server interface" aparezca tu IP `192.168.1.10`.
2.  En la consola del switch, ejecuta este comando (reemplaza el nombre del archivo exactamente como se llame el tuyo):

    ```bash
    copy tftp flash 192.168.1.10 YA_16_11_0014.swi secondary
    ```

    *   **copy tftp flash:** Orden de copiar desde TFTP a la memoria Flash.
    *   **192.168.1.10:** La IP de tu laptop.
    *   **YA_16...swi:** El nombre del archivo.
    *   **secondary:** El destino (la partición secundaria).

3.  **Espera:** Verás signos de exclamación `!!` o puntos `..` mientras carga. Al finalizar dirá "Validating and Writing... Success".

4.  **Verifica que se subió:**
    ```bash
    show flash
    ```
    *Deberías ver que la "Secondary Image" ahora tiene la versión nueva, y la "Primary" sigue con la vieja.*



### FASE 4: Reinicio y Validación

Ahora le diremos al switch que arranque desde la partición nueva (Secondary).

1.  **Comando de reinicio:**
    ```bash
    boot system flash secondary
    ```
    *(Te preguntará si quieres continuar. Escribe `y`)*.

2.  **Espera:** El switch tardará unos 3 minutos.

3.  **Verificar versión:**
    Cuando vuelva, entra y escribe:
    ```bash
    show version
    ```
    *Debe decir `YA.16.11.xxxx`.*



### FASE 5: Solución del SFP (El Gran Final)

Ahora que tienes el sistema nuevo, vamos a hacer que reconozca tu transceptor del puerto 27.

1.  Entra a configuración:
    ```bash
    configure terminal
    ```
2.  Aplica (o reaplica) el comando mágico:
    ```bash
    allow-unsupported-transceiver
    ```
3.  **IMPORTANTE:** Si el SFP está conectado, **sácalo**. Espera 5 segundos y **vuélvelo a meter**.
4.  Revisa:
    ```bash
    show interfaces brief
    ```

Ahora sí, el puerto 27 debería mostrar el tipo de módulo y levantar el enlace.

###Troubleshooting Rápido
*   **Error "General Failure" o "Timeout" al copiar:** Es el Firewall de Windows. Desactívalo o permite la aplicación Tftpd64.
*   **No ping:** Revisa que el cable Ethernet esté conectado al puerto 1 y que hayas configurado la IP en la VLAN 1 del switch.

