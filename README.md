# Diseño e implementación de infraestructura de red corporativa

**Proyecto integrador grupal · ISTEA · Laboratorio de Redes y Servidores II · Diciembre de 2026**

Rediseño y simulación de una infraestructura corporativa multisede con Cisco Packet Tracer. El proyecto aborda segmentación, escalabilidad, seguridad, enrutamiento y continuidad de servicios ante fallos de conectividad.

**Alcance:** 54 dispositivos, cinco integrantes y ocho semanas de trabajo. Mis principales contribuciones fueron el despliegue de la WLAN de sucursal y la implementación y validación de la VPN IPsec.

## Contexto y objetivos

La empresa ficticia partía de una red plana, con puntos únicos de falla y sin controles adecuados de acceso entre áreas. El equipo propuso una arquitectura jerárquica de tres capas para interconectar Casa Central, una sucursal, una red heredada y un sitio remoto, manteniendo la separación de recursos y el control de acceso.

## Arquitectura general

Esquema lógico simplificado de los componentes principales:

```mermaid
flowchart TD
    ISP["Internet / ISP"]
    subgraph CENTRAL["Casa Central"]
        B["Core y enrutamiento"]
        BD["Distribución"]
        BA["Acceso y servicios"]
        B --> BD --> BA
    end
    subgraph SUCURSAL["Sucursal"]
        C["Core y enrutamiento"]
        CD["Distribución"]
        CA["Acceso"]
        C --> CD --> CA
        CA --> W["WLC y 2 Access Points"]
        W --> E["Wi-Fi empleados"]
        W --> G["Wi-Fi invitados"]
        L["Red Legacy"] --- C
    end
    B <-->|MAN redundante / OSPF| C
    B --- ISP
    C --- ISP
    ISP --- R["Sitio remoto · Servidor FTP"]
    C -. Túnel IPsec .-> R
```

La arquitectura grupal incluyó VLANs y VLSM, OSPF y redistribución con EIGRP, LACP, Rapid-PVST, HSRP y rutas flotantes, NAT/PAT, servicios DHCP/DNS/Web/FTP, seguridad de capa 2 y administración por SSH.

## Mis contribuciones individuales

### 1. Red inalámbrica de la sucursal

**Problema:** era necesario separar a empleados e invitados, controlar el acceso a los servicios internos y permitir la navegación sin exponer la red corporativa a usuarios externos.

**Implementación:**

- Configuré una controladora Cisco WLC y dos Access Points.
- Segmenté la WLAN en VLANs independientes para empleados (20) e invitados (40), utilizando una VLAN de gestión.
- Implementé autenticación WPA2-Enterprise para empleados mediante RADIUS.
- Configuré el control de acceso mediante ACLs: empleados con acceso a los servicios internos e Internet; invitados con acceso únicamente a Internet.

**Resultado:** las estaciones inalámbricas obtuvieron direcciones IP de la VLAN correspondiente; se validaron la autenticación de empleados y el aislamiento de los invitados.

### 2. Conectividad remota mediante VPN IPsec

**Problema:** el acceso al servidor FTP remoto debía realizarse mediante un canal cifrado y limitarse al segmento asignado a Ingeniería.

**Implementación:**

- Configuré el túnel IPsec entre los routers de la sucursal y del sitio remoto.
- Definí el tráfico protegido y la excepción de NAT/PAT necesaria.
- Apliqué y validé las restricciones de acceso mediante ACLs.

**Resultado:** se estableció el túnel, se comprobaron las asociaciones de seguridad y el incremento de los contadores de paquetes cifrados. La conexión FTP desde Ingeniería fue exitosa y las pruebas desde las VLANs de empleados e invitados fueron bloqueadas.

## Resolución de incidencias

| Incidencia | Acción aplicada | Resultado |
| --- | --- | --- |
| Clientes Wi-Fi obtenían direcciones IP del segmento de gestión o no completaban DHCP | Revisión de interfaces dinámicas del WLC, VLANs, troncales y configuración FlexConnect | Asignación IP en las VLANs correspondientes y conectividad funcional |
| Limitaciones del WLC en Packet Tracer | Uso del modelo WLC-3504 y ajuste de la configuración de switching de los AP | WLAN operativa en el simulador |
| Interferencias de NAT/PAT con el tráfico destinado al túnel | Excepción de traducción para el tráfico protegido y revisión del filtrado | Tráfico autorizado encaminado por IPsec |
| Necesidad de proteger la red interna y el sitio remoto | Validación de las ACLs mediante pruebas positivas y negativas | Accesos autorizados permitidos y accesos no autorizados rechazados |

## Pruebas de validación

| Prueba | Resultado documentado |
| --- | --- |
| DHCP de clientes inalámbricos | Cada cliente recibió configuración IP de su VLAN |
| Autenticación WPA2-Enterprise con RADIUS | Credenciales válidas aceptadas; incorrectas rechazadas |
| Wi-Fi de empleados | Acceso a intranet e Internet |
| Wi-Fi de invitados | Acceso a Internet y bloqueo de recursos internos |
| VPN IPsec | Asociación IKE establecida y asociaciones IPsec activas |
| FTP desde Ingeniería hacia el sitio remoto | Conexión exitosa a través del túnel |
| Acceso al sitio remoto desde empleados e invitados | Bloqueado por las políticas de acceso |
| Tráfico cifrado | Presencia de ESP en modo Simulation y aumento de contadores IPsec |

Herramientas de diagnóstico utilizadas: `ipconfig`, `ping`, `show vlan brief`, `show interfaces trunk`, `show access-lists`, `show crypto isakmp sa` y `show crypto ipsec sa`.

## Tecnologías y su finalidad

| Tecnología | Aplicación |
| --- | --- |
| Cisco Packet Tracer | Simulación de la topología y validación de configuraciones |
| VLANs, trunks y ACLs | Segmentación y control de acceso |
| WLC, Access Points y FlexConnect | Administración centralizada y switching de la WLAN |
| WPA2-Enterprise y RADIUS | Autenticación centralizada de clientes inalámbricos |
| DHCP | Asignación dinámica de direcciones IP en las VLANs de usuario |
| IPsec, IKE y NAT/PAT | Conectividad cifrada y tratamiento del tráfico hacia el sitio remoto |
| OSPF, EIGRP, HSRP, LACP y Rapid-PVST | Enrutamiento y redundancia implementados como parte del proyecto grupal |

## Limitaciones y mejoras futuras

El laboratorio se validó mediante simulación y no sobre hardware físico. Entre las limitaciones documentadas se encuentran:

- La VPN termina en un solo router de la sucursal, sin un segundo túnel de contingencia.
- La VLAN de Ingeniería comparte el segmento de gestión; la restricción del túnel se aplica a esa subred, no a usuarios individuales.
- Las opciones criptográficas de IKEv1 se seleccionaron por compatibilidad con Packet Tracer y no se recomiendan para nuevas implementaciones productivas.
- El DHCP Snooping quedó configurado pero desactivado en el laboratorio debido a una limitación del simulador con los Port-channel.

Como evolución se propone validar el diseño en hardware real, separar Ingeniería de la gestión, adoptar IKEv2 con parámetros criptográficos actuales, incorporar redundancia al túnel y monitoreo centralizado de red.

## Documentación técnica

El informe grupal **Diseño e implementación de infraestructura — Simulación y Validación sobre Cisco Packet Tracer** contiene la topología, direccionamiento, cronograma, análisis de riesgos y evidencias de pruebas. Los puntos 5 (Wi-Fi) y 7 (IPsec) documentan mis contribuciones principales.

Este repositorio de portfolio presenta el resumen técnico; el informe completo y el archivo de simulación `.pkt` no están adjuntos por el momento.

## Equipo — Grupo 6

- Juan Manuel Roig Courtis
- Alejandro Barrios
- **Juan Cruz Billalba**
- Emanuel Lenesmidt
- Thomas Machado

> Proyecto académico realizado en Cisco Packet Tracer. Los resultados reflejan el comportamiento del entorno simulado, no una infraestructura corporativa en producción.
