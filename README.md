# HP DeskJet 3630 en TrueNAS SCALE

Compartir una **HP DeskJet 3630** conectada por USB a TrueNAS SCALE para
imprimir desde Windows mediante **CUPS/IPP** y escanear mediante
**SANE + AirSane/eSCL** con **NAPS2**.

```{=html}
<details>
```
```{=html}
<summary>
```
Estado del proyecto
```{=html}
</summary>
```
-   [x] Impresión desde Windows mediante IPP.
-   [x] Escáner publicado mediante AirSane/eSCL.
-   [x] Escaneo desde NAPS2.
-   [x] Acceso de AirSane restringido mediante `access.conf`.
-   [x] Configuración de acceso persistente mediante volumen Docker.
-   [x] Contenedor recreado y servicios comprobados.

```{=html}
</details>
```
## Arquitectura

``` text
                         Red local
                             |
                 +-----------+-----------+
                 |                       |
             Windows                  TrueNAS SCALE
             192.168.1.14             192.168.2.19
                 |                       |
          +------+-------+          +----+------------------+
          |              |          |                       |
        IPP/631       eSCL/8090    CUPS                  AirSane
          |              |          |                       |
          |           NAPS2         HPLIP                   SANE
          |              |          |                       |
          +--------------+----------+-----------------------+
                                      |
                                  USB printer
                                      |
                              HP DeskJet 3630
```

## Servicios

  -----------------------------------------------------------------------------------------
  Servicio                            Endpoint
  ----------------------------------- -----------------------------------------------------
  CUPS web                            `http://192.168.2.19:631`

  Impresora IPP                       `ipp://192.168.2.19:631/printers/HP-DeskJet-3630`

  AirSane/eSCL                        `http://192.168.2.19:8090/eSCL`

  Capacidades eSCL                    `http://192.168.2.19:8090/eSCL/ScannerCapabilities`
  -----------------------------------------------------------------------------------------

## Requisitos

-   TrueNAS SCALE con Docker Compose.
-   HP DeskJet 3630 conectada por USB al servidor.
-   Cliente Windows con acceso de red a TrueNAS.
-   NAPS2 para escanear desde Windows.
-   Imagen Docker `jdrtronix/cups-hplip:latest`.

## Despliegue

El Compose utilizado está en
[`docker-compose.yaml`](docker-compose.yaml):

``` yaml
services:
  cups:
    image: jdrtronix/cups-hplip:latest
    container_name: cups-hplip
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /mnt/data/apps/cups-hplip/config:/etc/cups
      - /mnt/data/apps/cups-hplip/sane:/etc/sane.d
      - /mnt/data/apps/cups-hplip/airsane/access.conf:/etc/airsane/access.conf:ro
      - /dev/bus/usb:/dev/bus/usb
    environment:
      TZ: Europe/Madrid
```

Crear el archivo persistente de control de acceso de AirSane:

``` text
allow local on *
allow 192.168.1.14
```

En la instalación documentada, el archivo del host se encuentra en:

`/mnt/data/apps/cups-hplip/airsane/access.conf`

El Compose lo monta en `/etc/airsane/access.conf` como solo lectura.

> **Personalización:** sustituye `192.168.1.14` por la IP real del
> cliente autorizado. Se recomienda reservar esa IP en DHCP. No amplíes
> el rango permitido sin revisar quién podrá acceder al escáner.

## Configuración de Windows

### Impresión

Añadir una impresora de red mediante IPP:

``` text
ipp://192.168.2.19:631/printers/HP-DeskJet-3630
```

### Escaneo

En NAPS2, añadir un escáner eSCL mediante dirección manual:

-   Dirección: `192.168.2.19`
-   Puerto: `8090`
-   Protocolo: HTTP

Endpoint de capacidades:

``` text
http://192.168.2.19:8090/eSCL/ScannerCapabilities
```

## Verificación

Desde Windows:

``` powershell
curl.exe -sS -o NUL -w "AirSane HTTP %{http_code}`n" http://192.168.2.19:8090/eSCL/ScannerCapabilities
curl.exe -sS -o NUL -w "CUPS HTTP %{http_code}`n" http://192.168.2.19:631/
```

Ambos endpoints deben devolver `HTTP 200`. La comprobación HTTP no
sustituye a una prueba física: imprimir una página y realizar un escaneo
desde NAPS2.

## Incidencia relevante: AirSane rechazaba conexiones remotas

Inicialmente, Windows podía establecer TCP con el puerto 8090, pero las
peticiones HTTP terminaban con `Empty reply from server`. CUPS, en
cambio, respondía correctamente.

La captura de paquetes confirmó que las peticiones GET llegaban al
servidor y que la conexión se cerraba desde el lado de TrueNAS. La
configuración de ejemplo de AirSane no incluía una regla explícita para
el cliente Windows.

Se corrigió añadiendo:

``` text
allow 192.168.1.14
```

Después de montar `access.conf` desde el host como volumen persistente y
recrear el contenedor, Windows volvió a recibir `HTTP 200` y NAPS2 pudo
conectar y escanear.

El procedimiento detallado, las rutas persistentes, las comprobaciones y
el mantenimiento están documentados en [`RUNBOOK.md`](RUNBOOK.md).

## Persistencia y copias de seguridad

Respaldar estos elementos:

-   `docker-compose.yaml`
-   `/mnt/data/apps/cups-hplip/config/`
-   `/mnt/data/apps/cups-hplip/sane/`
-   `/mnt/data/apps/cups-hplip/airsane/access.conf`

Para aplicar cambios:

``` bash
cd /mnt/data/glyaxz/glyaxz/dockers/hpprinter
docker compose config
docker compose up -d
```

Evitar `docker compose down -v`.

## Seguridad

-   El contenedor utiliza `privileged: true` y `network_mode: host`;
    ambos aumentan su exposición y privilegios.
-   No publicar CUPS ni AirSane directamente en Internet.
-   Limitar `access.conf` a los clientes que necesiten escanear.
-   Revisar las interfaces en las que escuchan los servicios, incluidas
    LAN, Tailscale y bridges Docker.
-   La imagen utiliza la etiqueta `latest`; realizar una copia de
    seguridad antes de actualizar.

## Documentación

-   **[RUNBOOK.md](RUNBOOK.md):** procedimiento técnico completo,
    configuración, diagnóstico de la incidencia e instrucciones de
    mantenimiento.
-   **[docker-compose.yaml](docker-compose.yaml):** ejemplo de
    despliegue empleado en esta instalación.

## Resultado

Impresión y escaneo de la HP DeskJet 3630 desde Windows, centralizados
en TrueNAS SCALE mediante CUPS, HPLIP, SANE y AirSane.

