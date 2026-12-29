# SuperRASP


<p align="center">
  <a href="https://github.com/dcg0/SuperRASP/actions/workflows/security.yml"><img src="https://github.com/dcg0/SuperRASP/actions/workflows/security.yml/badge.svg" alt="Security checks"></a>
  <a href="https://github.com/dcg0/SuperRASP/security"><img src="https://img.shields.io/badge/security-policy%20available-brightgreen?logo=github" alt="Security policy available"></a>
</p>

![Estado](https://img.shields.io/badge/estado-pr%C3%B3ximamente-d8e55b?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Raspberry%20Pi-8fcf58?style=flat-square)
![Consumo](https://img.shields.io/badge/consumo-ultra%20bajo-697526?style=flat-square)
![Marca](https://img.shields.io/badge/DC%20Laboratory-private%20cloud-202612?style=flat-square)

**SuperRASP** es una plataforma de nube privada y NAS de bajo consumo, diseñada para funcionar 24/7 sobre hardware compacto basado en Raspberry Pi. El objetivo es ofrecer almacenamiento propio, acceso remoto seguro, VPN, filtrado de anuncios y servicios de red sin depender de una computadora de alto consumo o de una nube pública.

> **Estado del proyecto:** Próximamente · En desarrollo. Esta documentación describe la arquitectura y el alcance inicial; las instrucciones definitivas se publicarán cuando se cierre la primera versión instalable.

<p align="center">
  <img src="assets/superrasp-cover.png" alt="SuperRASP, Super NAS potente y accesible" width="860">
</p>

## Qué resuelve

SuperRASP busca centralizar archivos, respaldos, servicios y acceso remoto en un equipo pequeño, silencioso y eficiente. Está pensado para hogares, talleres, oficinas pequeñas, laboratorios y usuarios que desean conservar el control de sus datos sin mantener un servidor tradicional encendido.

## Funciones previstas

| Área | Descripción |
|---|---|
| **Nube privada** | Acceso a documentos y recursos dentro de la red propia. |
| **NAS** | Almacenamiento compartido para archivos, respaldos y proyectos. |
| **24/7 de bajo consumo** | Operación continua con hardware compacto y consumo reducido. |
| **VPN** | Acceso remoto mediante una red privada, sin exponer servicios directamente a internet. |
| **Bloqueador de anuncios** | Filtrado de anuncios y rastreadores para los dispositivos conectados. |
| **Conexión remota** | Administración y acceso desde fuera de casa u oficina mediante una configuración segura. |
| **Servicios de red** | Base para DNS local, monitoreo, compartición y automatizaciones futuras. |
| **Respaldos** | Destino central para copias de equipos y documentos importantes. |

## Arquitectura propuesta

La primera versión se organizará en servicios aislados, con almacenamiento persistente y una administración clara:

<p align="center">
  <img src="assets/superrasp-network.svg" alt="Arquitectura propuesta de SuperRASP" width="860">
</p>

- **Hardware:** Raspberry Pi compatible, fuente estable, almacenamiento SSD y red Ethernet preferentemente.
- **Sistema base:** Linux ligero y actualizado.
- **Servicios:** contenedores o paquetes independientes para NAS, VPN, filtrado DNS y monitoreo.
- **Persistencia:** volúmenes separados para configuración, documentos, respaldos y logs.
- **Acceso:** red local por defecto; acceso remoto solo mediante VPN y credenciales individuales.

## Hardware objetivo

La selección final dependerá de disponibilidad y pruebas de rendimiento. Como referencia inicial:

- Raspberry Pi con arquitectura de 64 bits y memoria suficiente para los servicios elegidos.
- SSD externo para datos y respaldos; evitar usar una microSD como único almacenamiento de operación.
- Fuente de alimentación oficial o de calidad equivalente.
- Conexión Ethernet para transferencias y estabilidad.
- Disipación adecuada para operación continua.
- UPS opcional para apagados controlados y protección ante cortes.

## Seguridad desde el inicio

SuperRASP no debe exponerse directamente a internet durante las primeras pruebas. La configuración recomendada es:

1. Mantener la administración en la red local.
2. Usar VPN para el acceso remoto.
3. Cambiar credenciales iniciales inmediatamente.
4. Separar usuarios y permisos.
5. Mantener el sistema y los servicios actualizados.
6. Respaldar configuración y datos en otro dispositivo.
7. Probar restauraciones antes de guardar información crítica.
8. No publicar claves, archivos `.env`, certificados ni respaldos en GitHub.

## Roadmap

- [x] Definir concepto y alcance.
- [x] Diseñar identidad visual de SuperRASP.
- [x] Publicar página de presentación en DC Laboratory.
- [x] Documentar funciones y arquitectura inicial.
- [ ] Seleccionar hardware de referencia.
- [ ] Preparar instalador reproducible.
- [ ] Integrar almacenamiento NAS.
- [ ] Integrar VPN con configuración segura.
- [ ] Integrar bloqueador DNS.
- [ ] Añadir panel de estado y monitoreo.
- [ ] Documentar respaldos y restauración.
- [ ] Ejecutar pruebas de consumo, temperatura y estabilidad.
- [ ] Publicar la primera versión instalable.

## Estructura del repositorio

```text
SuperRASP/
├── assets/
│   ├── superrasp-cover.png
│   └── superrasp-network.svg
└── README.md
```

## Desarrollo y contribuciones

El proyecto pertenece a **DC Laboratory**. Durante la etapa inicial se priorizan seguridad, bajo consumo, documentación clara y recuperación confiable antes de añadir funciones adicionales.

Las propuestas deben describir el problema, el hardware probado, el consumo observado, los servicios involucrados y cualquier impacto sobre privacidad o seguridad.

## Aviso importante

SuperRASP se encuentra en desarrollo. No uses una versión experimental como único respaldo de información crítica. Mantén siempre una copia independiente y verifica la restauración.

## Licencia

La licencia se definirá junto con la primera versión pública del código y los archivos de instalación.

---

**SuperRASP · Private cloud de bajo consumo · DC Laboratory**

[Volver a la página del proyecto](https://dcg0.github.io/DC-laboratory/superrasp.html)

[Ver DC Laboratory](https://dcg0.github.io/DC-laboratory/)
> **Nota:** el `.gitignore` de este repositorio sigue el estándar universal de DC-LAB, adaptado a este proyecto conservando sus reglas específicas.
