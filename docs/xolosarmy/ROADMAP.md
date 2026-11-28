# Xolos Ramírez TV — Roadmap estratégico

> Plataforma audiovisual federada de Xolos Ramírez, desarrollada sobre nuestro fork de [PeerTube](https://github.com/Chocobozzz/PeerTube) e integrada progresivamente con xolosArmy Network.
>
> **Corte documental:** 27 de noviembre de 2026 · **Estado:** planificación pública, no autorización de despliegue · **Repositorio:** [xolosArmy/PeerTube](https://github.com/xolosArmy/PeerTube)

## Visión

Construir **Xolos Ramírez TV** como una plataforma de publicación, preservación y distribución audiovisual propia, basada en software libre y federación. Su evolución contempla procedencia verificable de los contenidos, integración con Tonalli Memo y nuevas vías de apoyo voluntario a creadores mediante eCash (XEC) y, sujeto a validación técnica, el token RMZ.

El proyecto **no se limita a operar un servidor PeerTube**: combina infraestructura confiable, experiencia audiovisual, identidad de los contenidos y una economía no custodial de creadores.

**Instancia:** https://video.xolosramirez.com

## Principios de diseño

1. **Soberanía audiovisual:** los originales, sus metadatos y los medios de recuperación permanecen bajo controles definidos por Xolos Ramírez.
2. **Federación e interoperabilidad:** preservar las funciones y protocolos de PeerTube y seguir su evolución upstream.
3. **Recuperación verificable:** una publicación no se considera preservada solo porque existe su URL o un hash; exige copias recuperables y pruebas de restauración.
4. **Identidad persistente:** distinguir UUID/shortUUID de PeerTube, identificadores editoriales y referencias verificables a versiones o derivados. `recovery_of` se reserva para un caso de recuperación con nueva publicación y requiere gobernanza específica.
5. **Seguridad y privacidad por defecto:** metadatos externos tratados como no confiables; mínimo privilegio y ninguna exposición pública de detalles sensibles de operación.
6. **Pagos no custodiales:** ninguna clave privada ni firma autónoma en PeerTube, bots, puentes o servidores; las operaciones que involucren fondos requieren autorización expresa del titular en Tonalli Wallet.
7. **Cambios graduales:** preferir plugins, servicios puente y adaptadores a modificaciones invasivas del núcleo; pruebas y revisión antes de activar funciones productivas.

## Estado y líneas del portafolio

Los estados reflejan el [roadmap maestro de xolosArmy Network](https://github.com/xolosArmy/roadmap) y sus decisiones asociadas a la fecha de corte. **PLANNED** y **RESEARCH** no significan funciones implementadas.

| ID | Línea de trabajo | Estado | Prioridad / horizonte |
| --- | --- | --- | --- |
| **XR-TV-OPS-01** | Operación PeerTube, respaldo cifrado, restauración y continuidad | **ACTIVE**; mejoras operativas por fases | Operaciones · P2 |
| **TM-MEDIA-02** | Vista previa de videos y metadatos públicos de PeerTube en Tonalli Memo | **PLANNED** | Ingeniería · P2 |
| **XR-TV-TIP-01** | Apoyo voluntario: XEC inicialmente; posible flujo XEC/RMZ desde Tonalli Wallet | **PLANNED** | Ingeniería · P1 |
| **TM-VIDEO-01** | Puente de procedencia audiovisual PeerTube → manifiesto verificable → borrador de Tonalli Memo | **PLANNED** | Ingeniería · P1 |
| **XR-TV-LIVE-01** | Transmisiones en directo y apoyo voluntario verificable | **RESEARCH** | Investigación · P2 |
| **XR-TV-MEMBER-01** | Membresías voluntarias en XEC y acceso controlado a contenido | **RESEARCH** | Largo plazo · P3 |

### Horizonte A — Base audiovisual y continuidad

**Objetivo:** publicar y recuperar contenidos con identidad y disponibilidad controladas.

- [x] Disponer de una instancia PeerTube pública e integrar su primer contenido de referencia al sitio de Xolos Ramírez.
- [x] Demostrar recuperación técnica aislada de base de datos, API e información audiovisual; no equiparar esta prueba con disponibilidad permanente ni reproducción integral extremo a extremo.
- [x] Consolidar diagnóstico y línea base documental del programa de continuidad.
- [ ] Completar adjudicación, pruebas y validación de almacenamiento externo inmutable y custodia desconectada.
- [ ] Validar la coherencia de capturas, monitoreo, alertas, objetivos de recuperación y restauración periódica antes de habilitar automatización.
- [ ] Establecer procedimientos de mantenimiento, actualizaciones, moderación, federación y restauración auditables.

**Dependencia principal:** `XR-TV-OPS-01`. Las acciones de producción siguen sujetas a compuertas y autorización humana independiente.

### Horizonte B — Distribución, metadatos e identidad audiovisual

**TM-MEDIA-02 · Lectura y vista previa**

- [ ] Diseñar adaptador **solo lectura** para consultar metadatos públicos de PeerTube mediante API.
- [ ] Mostrar ficha de video en vistas de Feed/Tx de Tonalli Memo: identificadores verificables, título, canal, duración y miniatura cuando estén disponibles.
- [ ] Aplicar allowlist de origen, saneamiento de metadatos, privacidad, accesibilidad y pruebas de interfaz responsive.

**TM-VIDEO-01 · Procedencia verificable**

- [ ] Redactar RFC de manifiesto audiovisual determinista: fuente, UUID, versiones, referencias de archivos y hashes calculados sobre bytes definidos.
- [ ] Definir idempotencia, tratamiento de cambios, publicación efectiva y relación entre video original, transcodificaciones y copias de recuperación.
- [ ] Prototipar un puente que genere **borradores** para Tonalli Memo sin firmar ni transmitir transacciones.
- [ ] Validar compatibilidad con límites del formato TM1, pruebas sin fondos y aprobación humana en Tonalli Wallet antes de cualquier operación de cadena.

**Importante:** un registro on-chain puede acreditar una referencia o compromiso criptográfico, pero **no conserva por sí mismo el archivo audiovisual**. La preservación depende de XR-TV-OPS-01.

### Horizonte C — Apoyo voluntario y economía de creadores

**XR-TV-TIP-01 · Propinas**

- [ ] Fase 1: diseñar un botón de apoyo con dirección XEC de tesorería **previamente verificada**, sin custodia ni firma por parte de PeerTube.
- [ ] Alinear llamadas a la acción en PeerTube y en la web de Xolos Ramírez, con textos accesibles en español e inglés.
- [ ] Fase posterior: explorar intención de pago XEC/RMZ aprobada por la persona en Tonalli Wallet; validar red, token, tarifas, recibos, integridad y UX.
- [ ] Ejecutar pruebas con datos de prueba y revisión de seguridad antes de usar fondos reales.

**XR-TV-LIVE-01 · Directos** — *investigación, no disponibilidad certificada*

- [ ] Validar primero el streaming real, reproducción, latencia, moderación y recuperación ante fallos.
- [ ] Investigar notificaciones visuales de apoyo voluntario con verificación y deduplicación, sin conceder privilegios automáticos.
- [ ] Definir controles antiabuso, privacidad y degradación segura; nunca tratar una transacción sin confirmar como pago final.

**XR-TV-MEMBER-01 · Membresías** — *investigación de largo plazo*

- [ ] Especificar autenticación TonalliAuth, vinculación voluntaria de cuenta, consentimiento y protección de datos.
- [ ] Diseñar pago **push** renovable mediante acción voluntaria en XEC; no suponer cargos automáticos desde una wallet.
- [ ] Definir derechos de acceso temporales, expiración/revocación y autorización efectiva de manifiestos y segmentos HLS; un enlace no público no equivale a control de acceso seguro.
- [ ] Validar recibos, reorgs, cancelaciones, pruebas de seguridad y restauración antes de la decisión de producto.

## Dependencias y criterios de avance

```text
PeerTube público + continuidad verificable (XR-TV-OPS-01)
        ├── TM-MEDIA-02: metadatos públicos en Tonalli Memo
        ├── TM-VIDEO-01: manifiesto + borrador TM1 + firma humana
        └── XR-TV-TIP-01: apoyo no custodial XEC
                    └── XR-TV-LIVE-01: apoyo voluntario en directo (investigación)

TonalliAuth + pagos XEC validados + autorización real HLS
        └── XR-TV-MEMBER-01: membresías (investigación de largo plazo)
```

Para pasar de **RESEARCH** a **PLANNED**, cada iniciativa necesita un RFC delimitado, modelo de amenazas, dependencias confirmadas y decisión de producto. Para pasar de **PLANNED** a implementación, requiere pruebas de aceptación y autorización separada. La inclusión en este roadmap **no permite despliegues ni movimientos de fondos**.

## Gobernanza de este fork

- **Este archivo** describe la visión y el orden público de trabajo de Xolos Ramírez TV. No es el roadmap oficial de PeerTube upstream ni sustituye sus políticas de mantenimiento.
- El **roadmap maestro de xolosArmy Network** es la fuente de seguimiento del portafolio y los estados de los proyectos.
- Los expedientes de continuidad, evaluaciones, pruebas y dictámenes de Tlamatini/Tlacuilo se conservan en el sistema documental interno; aquí se publican solo hitos sanitizados.
- Ningún detalle operativo sensible (credenciales, direcciones internas, inventarios privados, procedimientos de acceso o evidencias forenses) debe incorporarse a un repositorio público.
- Toda modificación a esta hoja de ruta debe pasar por una **pull request** con fecha, motivo, proyectos afectados y diferencias entre lo entregado y lo propuesto.
- El operador humano mantiene la autoridad sobre producción, identidad, llaves, compras y firmas.

## Referencias públicas

- [Xolos Ramírez TV — instancia PeerTube](https://video.xolosramirez.com)
- [Sitio oficial de Xolos Ramírez](https://xolosramirez.com)
- [Roadmap público de xolosArmy Network](https://github.com/xolosArmy/roadmap)
- [PeerTube upstream](https://github.com/Chocobozzz/PeerTube)

---

*Documento de orientación estratégica; los objetivos no constituyen fechas de lanzamiento ni promesas de funcionalidad.*
