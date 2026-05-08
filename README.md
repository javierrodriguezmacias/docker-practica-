# AdGuard Home Docker Setup

Este proyecto proporciona una configuración lista para usar de **AdGuard Home** utilizando Docker Compose. AdGuard Home es un software de red para bloquear anuncios y rastreo, y tomar el control de tu red.

## 📋 Requisitos Previos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## 🚀 Despliegue Rápido

Para poner en marcha el servicio, ejecuta el siguiente comando en la raíz del proyecto:

```bash
docker-compose up -d
```

Una vez iniciado, puedes acceder a la interfaz de configuración inicial en:
`http://localhost:3000`

## 📂 Estructura del Proyecto

- `docker-compose.yml`: Define el servicio y las configuraciones de red/volúmenes.
- `confdir/`: Contiene el archivo `AdGuardHome.yaml` con la configuración del servicio.
- `workdir/`: Almacena los datos persistentes, como filtros, estadísticas y sesiones.

## 🛠️ Puertos Configurados

El contenedor utiliza los siguientes puertos para su funcionamiento:

| Puerto | Protocolo | Descripción |
| :--- | :--- | :--- |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP/TCP | DHCP (Servidor y Cliente) |
| 80/443 | TCP/UDP | Interfaz Web (HTTP/HTTPS) y DNS-over-HTTPS |
| 3000 | TCP | Panel de Control (Configuración Inicial) |
| 853 | TCP/UDP | DNS-over-TLS |
| 5443 | TCP/UDP | DNS-over-HTTPS / DNS-over-QUIC |
| 6060 | TCP | Puerto de depuración/rendimiento |

## 💾 Persistencia de Datos

Los datos se mantienen de forma persistente fuera del contenedor mediante los volúmenes definidos:

- `./workdir` -> `/opt/adguardhome/work`
- `./confdir` -> `/opt/adguardhome/conf`

## 🛑 Detener el Servicio

Para detener y eliminar los contenedores, ejecuta:

```bash
docker-compose down
```
