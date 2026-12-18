<!--Esta documentación NO ES completamente fiel al proposito de Hikarune, esto está orientado a un proyecto TFG por lo que con el fin de cuadrar los puntos solicitados, parte del contenido se ha visto alterado
La documentación oficial de Hikarune está visible en la página web, apartado de documentación o datos públicos.
-->
# TFG ISA: diseño, desarrollo y despliegue de Hikarune

**Ciclo:** Administración de Sistemas Informáticos en Red (ASIR/ISA)  
**Módulo:** Proyecto de Administración de Sistemas Informáticos en Red  
**Autores:** Andrés Ruslan Abadías Otal (`@nisamov`) y Vladyslav Ostroushko (`@vuladisulavu-dot`)  
**Centro:** IES Sierra de Guara  
**Fecha:** Diciembre de 2026  
**Público objetivo del proyecto:** jóvenes de 16 a 35 años, grupos y comunidades, creadores y empresas locales.

> **Alcance de esta memoria.** Este documento explica el proyecto tal como está organizado en el repositorio en diciembre de 2026. La configuración de un servidor concreto puede ser distinta. Las funciones que dependen de proveedores externos —por ejemplo, correo, pagos, traducción o retransmisión multimedia— requieren configuración y no se consideran activas por el mero hecho de existir en el código.

<div style="page-break-after: always;"></div>

## Índice

1. [Definición de la idea de proyecto y justificación](#1-definición-de-la-idea-de-proyecto-y-justificación)
2. [Análisis del sector productivo y entorno empresarial](#2-análisis-del-sector-productivo-y-entorno-empresarial)
3. [Estudio de viabilidad técnica y arquitectura del sistema](#3-estudio-de-viabilidad-técnica-y-arquitectura-del-sistema)
4. [Estimación de recursos y presupuesto económico inicial](#4-estimación-de-recursos-y-presupuesto-económico-inicial)
5. [Guion de trabajo y calidad del diseño](#5-guion-de-trabajo-y-calidad-del-diseño)
6. [Fuentes y documentación consultada](#6-fuentes-y-documentación-consultada)

<div style="page-break-after: always;"></div>

# 1. Definición de la idea de proyecto y justificación

## 1.1. Justificación y contexto

Hikarune es una plataforma social y de comunicación autoalojable. Permite crear comunidades, ordenar conversaciones y ofrecer herramientas para la participación, la personalización y la moderación. El proyecto combina una aplicación web, un servicio de servidor, un panel separado para el personal y un cliente de escritorio.

La idea responde a dos necesidades relacionadas: que grupos y comunidades puedan comunicarse en un espacio propio, y que quienes administran ese espacio tengan herramientas para controlar el acceso, organizar contenidos, atender avisos y conservar sus datos. En el caso de las empresas locales, la plataforma también puede servir como punto de contacto con sus clientes y como escaparate de novedades o catálogos.

El proyecto prioriza que la infraestructura y los datos puedan gestionarse por su operador, en lugar de depender por completo de una plataforma social de terceros. La base actual utiliza tecnologías conocidas y un despliegue que puede ejecutarse en un servidor Linux, principalmente mediante contenedores.

## 1.2. Objetivos

**Objetivo general:** diseñar, implementar y documentar una plataforma de comunidades con comunicación en tiempo real, herramientas de administración y una arquitectura que pueda instalarse y mantenerse en infraestructura propia.

| Nº | Objetivo específico | Indicador de comprobación |
|---|---|---|
| OE1 | Ofrecer acceso mediante una interfaz web adaptable | Navegación y uso desde pantalla grande y móvil |
| OE2 | Organizar usuarios en comunidades, canales y conversaciones privadas | Crear espacios y comprobar acceso con distintos permisos |
| OE3 | Mantener una experiencia coherente entre web y escritorio | Usar el mismo servicio desde navegador y aplicación Electron |
| OE4 | Separar la administración de la experiencia normal del chat | Acceso al panel Staff con permisos diferenciados |
| OE5 | Persistir los datos entre reinicios y actualizaciones | Verificar la base de datos, archivos y procedimiento de copia |
| OE6 | Reducir riesgos comunes de cuenta, contenido y archivos | Revisar controles implementados y pruebas asociadas |
| OE7 | Permitir despliegue y actualización repetibles | Seguir la documentación de instalación y actualización |
| OE8 | Documentar límites, costes y funciones sujetas a proveedores externos | Contrastar la memoria con el código y los archivos de despliegue |

## 1.3. Alcance y funcionalidades

Las funciones disponibles en el código se agrupan en las siguientes áreas. La disponibilidad de algunas depende de permisos, planes configurados o servicios externos.

### Cuentas y experiencia personal

- Registro e inicio de sesión, sesiones, invitaciones y ajustes de cuenta.
- Perfiles con avatar, biografía, temas, insignias, colores y elementos de personalización.
- Gestión de dispositivos, preferencias, privacidad y solicitudes sociales.
- Recuperación y comunicaciones por correo cuando se configura un proveedor compatible.
- Verificación en dos pasos (2FA) para las cuentas que la habilitan.
- Barreras y controles de edad asociados al requisito de edad mínima del proyecto, fijado en 16 años. Su configuración y el cumplimiento legal deben revisarse antes de abrir el servicio al público.

### Comunidades y comunicación

- Comunidades —denominadas también espacios en la aplicación— con categorías y canales.
- Roles jerárquicos y permisos por comunidad y canal; invitaciones, solicitudes de acceso y sanciones.
- Mensajes directos y conversaciones de grupo, con menciones, respuestas, edición, reacciones, mensajes fijados y búsqueda.
- Foros, hilos, encuestas, eventos y avisos, según el tipo de canal o función.
- Archivos multimedia, GIF, imágenes, avatares, emojis y otros elementos de presentación.
- Presencia, estados, indicadores de escritura, notificaciones y actualizaciones en tiempo real.
- Canales de voz y llamadas privadas con audio y vídeo mediante WebRTC. El servidor coordina la señalización, mientras que los medios se intercambian entre los dispositivos. El cifrado de extremo a extremo descrito para voz y vídeo no equivale a cifrar de extremo a extremo los mensajes almacenados.
- Notificaciones Web Push cuando el usuario las activa y el navegador y el servidor están configurados para ello.

### Participación, personalización y economía interna

- Niveles, reputación, insignias, misiones, recompensas y monedas virtuales de la plataforma, como Bits.
- Tienda de elementos de perfil y ventajas que pueden depender del plan.
- Suscripciones y regalos con integración de Stripe en el servidor; el cobro real requiere claves, configuración de precios y webhooks válidos.
- Centro de contenido, comunidades destacadas, actualizaciones, eventos y páginas públicas.
- Funciones opcionales como anuncios propios o recompensados y traducción, sujetas a ajustes y servicios configurados.

### Moderación, soporte y automatización

- Denuncias, tickets de soporte, sanciones, filtros y herramientas de moderación automática.
- Detección de comportamientos que podrían corresponder a cuentas automatizadas, con herramientas de revisión.
- Panel de Staff independiente de la interfaz del chat, con gestión de usuarios, comunidades, personal, seguridad, pagos, copias, estadísticas y auditoría.
- Plataforma de bots, panel de desarrolladores, bots autorizados y webhooks para integrar eventos de otras herramientas.
- Tareas programadas y herramientas de bienvenida que el personal puede configurar.
- Página de estado independiente con servicios, incidencias y mantenimientos.

Los controles automáticos ayudan a ordenar y revisar contenido, pero no sustituyen la supervisión humana ni garantizan que se detecten todos los casos. Las opciones de pago, correo, análisis externo, voz o traducción requieren revisar sus dependencias y políticas antes de usarlas en producción.

## 1.4. Delimitación y límites conocidos

- La interfaz web es la aplicación principal. La PWA permite instalarla desde navegadores compatibles; el cliente Electron ofrece una ventana de escritorio para Windows y Linux. No se describe aquí una aplicación móvil nativa.
- La mensajería de texto no cuenta con cifrado de extremo a extremo: el servicio procesa y almacena mensajes para prestar funciones de chat, búsqueda y moderación. Las conexiones de voz/vídeo y las notificaciones push tienen mecanismos de cifrado propios, que no deben confundirse con el cifrado de los mensajes.
- Las salas WebRTC entre pares tienen límites de escala: el tráfico multimedia se reparte entre los participantes y no lo retransmite un servidor de medios central. Las redes restrictivas pueden requerir un servicio TURN.
- La aplicación se ejecuta con un único proceso de servidor porque parte del estado de tiempo real se mantiene en memoria. Añadir réplicas no es una ampliación directa: antes habría que diseñar almacenamiento compartido del estado y probar la compatibilidad con SQLite.
- La presencia, las conexiones en vivo y algunos límites dependen del proceso activo; un reinicio puede interrumpir conexiones, aunque el cliente pueda reconectarse.
- El código contempla integraciones y controles, pero no acredita por sí mismo la configuración real de producción, el cumplimiento legal, la disponibilidad del servicio ni la recepción de pagos.

<div style="page-break-after: always;"></div>

# 2. Análisis del sector productivo y entorno empresarial

## 2.1. Usuarios y necesidades

| Perfil | Necesidades principales |
|---|---|
| Jóvenes y estudiantes | Conversar, participar en grupos y personalizar su perfil |
| Usuarios y comunidades | Canales organizados, roles, eventos y herramientas de participación |
| Creadores y administradores | Moderar contenido, gestionar miembros y mantener una identidad reconocible |
| Empresas locales | Presentar novedades y catálogos, atender a su comunidad y facilitar el contacto |
| Personal técnico | Desplegar, actualizar, respaldar y diagnosticar el servicio |

El público previsto para la propuesta académica es de 16 a 35 años. Hikarune también puede emplearse como plataforma comunitaria para asociaciones, proyectos u organizaciones pequeñas. Esta orientación no implica que el sistema sustituya a una tienda electrónica, CRM o herramienta profesional de soporte.

## 2.2. Organización funcional

- **Operador de la plataforma:** mantiene el servidor, dominios, copias y configuración general.
- **Personal de Staff:** atiende moderación, soporte, cuentas, seguridad y tareas administrativas según sus permisos.
- **Administración de comunidad:** configura canales, roles e invitaciones de su espacio.
- **Moderación de comunidad:** aplica las normas y utiliza las herramientas disponibles para su comunidad.
- **Desarrolladores de bots:** integran automatizaciones autorizadas mediante las funciones que ofrece la plataforma.
- **Usuarios:** participan en comunidades, conversaciones, eventos y funciones sociales.

Los roles de una comunidad y los permisos del panel Staff son ámbitos diferentes. El panel de Staff está diseñado para las responsabilidades de la plataforma, no como una pantalla adicional de administración del chat para todos los usuarios.

## 2.3. Oportunidad y propuesta de valor

Hikarune reúne en un mismo proyecto comunicación, identidad visual y gestión comunitaria. Su carácter autoalojable permite al operador decidir dónde se ejecuta el servicio y cómo se realizan las copias. Para una empresa local, una comunidad puede convertirse en un canal directo para publicar novedades, mostrar productos y responder preguntas.

La propuesta de valor se apoya en:

- personalización visual de perfiles y comunidades;
- organización de conversaciones por canales, hilos y grupos;
- controles administrativos y de moderación en un panel separado;
- acceso desde web, PWA y escritorio;
- posibilidad de adaptar y ampliar el servicio desde el código fuente.

Frente a plataformas sociales consolidadas, el proyecto requiere más responsabilidad técnica: mantenimiento del servidor, supervisión, gestión de datos, atención a incidentes y configuración de proveedores. La propiedad de la infraestructura no elimina esas obligaciones.

## 2.4. Consideraciones legales y de privacidad

El operador debe revisar, con asesoramiento apropiado, las obligaciones que puedan aplicar a su caso, entre ellas:

- Reglamento General de Protección de Datos (RGPD) y LOPDGDD: base jurídica, transparencia, minimización, conservación, seguridad y atención de derechos.
- Normas de servicios digitales, comercio electrónico y comunicaciones aplicables en España y la Unión Europea.
- Protección de menores y aplicación de la edad mínima definida para el servicio.
- Derechos de autor y licencias del contenido publicado por usuarios, empresas y administradores.
- Información clara sobre moderación, reportes, pagos, cookies, proveedores externos y tratamiento de datos.

Esta memoria es documentación académica y técnica; no constituye asesoramiento jurídico. Los textos legales, edades, flujos de consentimiento y procesos de respuesta deben revisarse antes de la explotación pública.

## 2.5. Análisis DAFO

| Tipo de factor | Aspectos positivos | Aspectos negativos |
|---|---|---|
| **Interno** | **Fortalezas:** control de la infraestructura; funciones comunitarias y administrativas integradas; pruebas, documentación y herramientas de copia. | **Debilidades:** un proceso y SQLite limitan la expansión horizontal; muchas funciones aumentan la complejidad; algunas requieren proveedores externos. |
| **Externo** | **Oportunidades:** demanda de espacios comunitarios propios; posibilidad de adaptar el servicio a asociaciones, creadores y empresas locales. | **Amenazas:** competencia consolidada; incidentes de seguridad o abuso; cambios legales, costes variables y crecimiento que supere la capacidad del diseño actual. |

<div style="page-break-after: always;"></div>

# 3. Estudio de viabilidad técnica y arquitectura del sistema

## 3.1. Arquitectura general

La aplicación está organizada como un servicio web de servidor único con varias interfaces cliente. El servidor Python expone la API y sirve la aplicación web; la base de datos y los archivos persistentes se guardan en un directorio de datos.

```text
Navegador / PWA ───────────────┐
Cliente de escritorio Electron ├── HTTPS / proxy ── Servidor Hikarune
Panel Staff / panel de bots ───┘                       ├── API y tiempo real
                                                       ├── SQLite
                                                       └── Archivos y copias
```

En un despliegue con Docker, el proxy inverso recibe las conexiones públicas y las dirige a los servicios correspondientes. La configuración de ejemplo incluye también páginas estáticas separadas, monitorización y servicios opcionales. Un proxy inverso y los servicios concretos presentes pueden variar entre instalaciones.

## 3.2. Tecnologías y componentes

| Capa | Tecnología y responsabilidad |
|---|---|
| Servidor | Python, Starlette y Uvicorn para la API, páginas y ciclo de vida de la aplicación |
| Base de datos | SQLite en modo WAL, con migraciones y persistencia en disco |
| Cliente web | HTML, CSS y JavaScript modular; incluye modos adaptable e instalable como PWA |
| Tiempo real | Eventos del servidor mediante conexiones persistentes; presencia y parte del estado residen en memoria |
| Cliente de escritorio | Electron; carga la aplicación web del servidor y añade funciones de ventana y bandeja |
| Panel Staff | Interfaz web independiente y rutas protegidas con controles de acceso y permisos |
| Panel de bots | Interfaz para desarrolladores, activable mediante configuración |
| Despliegue | Docker y Docker Compose como vía principal documentada; existen también archivos de instalación con systemd/nginx |
| Páginas auxiliares | Página de estado estática; otros sitios informativos pueden alojarse fuera de este repositorio |

## 3.3. Estructura del repositorio

| Ruta | Contenido y función |
|---|---|
| `server/` | Aplicación Python, comandos de administración, dependencias, datos locales de desarrollo y pruebas |
| `server/hikarune/` | Módulos de API, cuentas, comunidades, mensajes, voz, moderación, Staff, pagos, copias y otras funciones del servidor |
| `server/tests/` | Pruebas automatizadas de API, seguridad, moderación, pagos simulados, migraciones y funciones auxiliares |
| `web/` | Interfaz principal, hojas de estilo, módulos JavaScript, recursos, sonidos, manifiesto PWA y service worker |
| `staffweb/` | Interfaz independiente del panel de administración y moderación |
| `botsweb/` | Interfaz del panel de desarrolladores de bots |
| `desktop/` | Aplicación Electron, ventana de conexión, integración con el escritorio y configuración de empaquetado |
| `deploy/` | Archivos de despliegue, proxy, Docker, mantenimiento, diagnóstico y recuperación |
| `docs/` | Guías de usuario técnico, seguridad, correo, Staff, voz, copias, pruebas y despliegue |
| `statuspage/` | Página estática de estado del servicio |
| `tools/` | Herramientas de traducción, comprobaciones CSS, publicación y recursos de interfaz |
| `data/` | Directorio de datos y archivos locales; no forma parte del código que se sirve al usuario |
| `Dockerfile` | Construcción del contenedor del servidor y las interfaces que sirven sus rutas |
| `automatizar_subida_hikarune.ps1` | Ayudante de automatización de publicación desde Windows |
| `README.md` | Descripción general y guías de instalación y uso |

La lista es orientativa; los archivos de datos locales, cachés y salidas generadas no deben confundirse con componentes necesarios para compilar o desplegar el servicio.

## 3.4. Flujo de funcionamiento

1. El usuario abre la web o el cliente Electron, que muestra el sitio servido por Hikarune.
2. El cliente se comunica con la API mediante HTTPS. Las acciones se validan en el servidor; la interfaz no se considera autoridad para conceder permisos.
3. El servidor comprueba identidad, sesión, permisos, límites y datos de la operación.
4. Los cambios persistentes se guardan en SQLite y, cuando corresponde, en el almacenamiento de archivos.
5. Las novedades de chat y presencia se envían a clientes conectados mediante eventos SSE (Server-Sent Events). Si no hay conexión, algunas notificaciones pueden llegar por Web Push si está activado.
6. Los procesos periódicos del servidor realizan tareas como limpieza, notificaciones, actualizaciones de estado, copias u otras funciones que estén habilitadas.
7. El panel Staff y el panel de bots ofrecen interfaces separadas. Sus rutas y permisos dependen de la configuración de cada instalación.

## 3.5. Persistencia, copias y recuperación

SQLite almacena cuentas, comunidades, permisos, mensajes, configuración y otros datos estructurados. Los archivos subidos se conservan en almacenamiento persistente aparte de los recursos estáticos. Las migraciones acompañan a las versiones del servidor para evolucionar el esquema de datos.

El proyecto incluye utilidades de copia, comprobación y recuperación. Puede configurarse una copia cifrada externa compatible con almacenamiento de objetos, además de conservar copias locales. La protección real depende de configurar el destino, guardar las claves fuera del servidor y ensayar la restauración. Tener una copia creada no demuestra que sea recuperable.

Las actualizaciones del servidor sustituyen el código y pueden ejecutar migraciones. Volver a una versión anterior no revierte automáticamente los cambios de la base de datos; por ello, el procedimiento debe conservar copias y comprobar la compatibilidad antes de una actualización.

## 3.6. Seguridad y privacidad: resumen de diseño

La implementación contiene controles en distintas capas, entre ellos:

- almacenamiento de contraseñas mediante derivación segura y sesiones representadas por credenciales no almacenadas en claro;
- cookies con atributos de protección, controles de origen/CSRF, cabeceras de seguridad y limitación de intentos;
- comprobación de permisos en el servidor y separación entre administración de comunidad y administración de plataforma;
- validación de archivos y tipos admitidos, controles de almacenamiento y análisis antivirus configurable;
- auditoría de acciones administrativas, controles de acceso al panel y opciones de autenticación en dos pasos;
- copias de seguridad y opción de cifrado para copias externas;
- cifrado de medios de voz/vídeo entre participantes y cifrado de las notificaciones Web Push según sus protocolos.

Estos controles reducen riesgos, pero no garantizan seguridad absoluta. Requieren configuración correcta, actualizaciones, supervisión y pruebas. Los mensajes de texto no están cifrados de extremo a extremo en el modelo actual; el operador debe explicarlo a los usuarios.

## 3.7. Despliegue y dominios

El flujo de producción documentado usa un servidor Linux, Docker Compose y un proxy inverso con HTTPS. El mismo repositorio también contiene una vía de instalación directa con systemd y nginx, que es una alternativa de despliegue, no un segundo requisito para ejecutar la aplicación.

En las instalaciones pueden separarse los dominios públicos del chat, Staff, desarrolladores, archivos y estado. La configuración por nombres de host permite servir paneles específicos; su uso y su protección externa dependen del despliegue. No se incluyen aquí direcciones IP, nombres de host internos, claves, tokens ni credenciales.

## 3.8. Viabilidad y límites de escalado

El stack puede desplegarse en un servidor Linux de recursos modestos para una comunidad piloto o de tamaño limitado. SQLite y el estado en memoria reducen la complejidad operativa inicial, pero también limitan la concurrencia y la expansión horizontal.

Para aumentar el número de usuarios primero se deben medir carga, latencia, almacenamiento, conexiones simultáneas y consumo de recursos. Si el servicio necesitara varias réplicas, habría que diseñar y probar el estado compartido, el enrutamiento del tiempo real, los límites distribuidos y una estrategia de base de datos. No basta con aumentar el número de procesos.

<div style="page-break-after: always;"></div>

# 4. Estimación de recursos y presupuesto económico inicial

Las cifras siguientes son una estimación académica. Los precios cambian según proveedor, ubicación, capacidad, tráfico y nivel de servicio. No representan contratos ni costes verificados de una instalación concreta.

## 4.1. Recursos materiales

| Recurso | Necesidad | Estimación orientativa |
|---|---|---|
| Servidor VPS o equipo propio | Servir la aplicación, base de datos y archivos | Desde coste bajo mensual; depende de CPU, RAM y disco |
| Dominio y DNS | Publicar el servicio y, si conviene, separar paneles | Coste anual variable según extensión |
| Almacenamiento de copias | Mantener una copia fuera del servidor | Puede tener cuota gratuita limitada y coste por uso |
| Certificado HTTPS | Proteger el tráfico | Puede obtenerse sin coste mediante una autoridad gratuita |
| Equipo de desarrollo y administración | Programación, pruebas y mantenimiento | Recurso propio; no se ha valorado como salario |
| Conectividad y almacenamiento adicional | Transferencias y crecimiento de archivos | Variable según uso y proveedor |

## 4.2. Recursos software

| Componente | Situación económica general |
|---|---|
| Python, SQLite, Starlette y Uvicorn | Software de código abierto; revisar licencias y versiones |
| Docker, nginx y Linux | Herramientas disponibles sin coste de licencia en sus ediciones comunitarias |
| Electron y Node.js | Herramientas disponibles sin coste de licencia |
| Correo, pagos, traducción, antivirus y almacenamiento externo | Pueden requerir cuenta, límites gratuitos, suscripción o pago por uso |
| Monitorización y dominio | Dependen de los servicios elegidos para el despliegue |

Las comisiones de Stripe y los costes de correo, almacenamiento o infraestructura dependen del proveedor y del país. Deben consultarse en sus tarifas vigentes antes de presupuestar una explotación.

## 4.3. Recursos humanos y planificación

| Fase | Trabajo | Esfuerzo orientativo |
|---|---|---:|
| Análisis | Requisitos, público, alcance y riesgos | 15 h |
| Diseño | Arquitectura, datos, permisos e interfaces | 20 h |
| Servidor | API, persistencia, autenticación y migraciones | 50 h |
| Interfaces | Cliente web, Staff y experiencia adaptable | 50 h |
| Funciones sociales | Comunidades, mensajería y personalización | 35 h |
| Despliegue y operación | Contenedores, proxy, copias y actualización | 20 h |
| Pruebas | Pruebas automatizadas y comprobaciones manuales | 20 h |
| Documentación | Guías técnicas y memoria académica | 15 h |
| **Total orientativo** | La dedicación real depende del alcance de cada versión | **225 h** |

## 4.4. Modelo de sostenibilidad

La plataforma puede mantenerse mediante financiación propia y, si se configura, planes opcionales y ventajas de pago. La suscripción, la tienda y los pagos solo son sostenibles si se habilitan correctamente las pasarelas, se informa a los usuarios y se atienden las obligaciones fiscales y de consumo.

<div style="page-break-after: always;"></div>

# 5. Guion de trabajo y calidad del diseño

## 5.1. Metodología

El proyecto se desarrolla de forma iterativa: se define una función, se implementa en servidor e interfaz, se prueba, se integra y se documenta. Las versiones incrementales permiten corregir comportamiento sin tener que esperar a completar toda la plataforma.

| Fase | Actividades | Resultado esperado |
|---|---|---|
| 1. Requisitos | Identificar perfiles, necesidades, datos y límites | Alcance y prioridades |
| 2. Diseño | Separar cliente, servidor, persistencia y despliegue | Arquitectura comprensible |
| 3. Base funcional | Cuentas, API, comunidades y almacenamiento | Servicio utilizable en entorno de prueba |
| 4. Interfaz y tiempo real | Chat, presencia, navegación y accesibilidad | Experiencia interactiva |
| 5. Administración | Permisos, Staff, moderación, auditoría y soporte | Operación diferenciada |
| 6. Funciones complementarias | Bots, pagos, voz, PWA, escritorio y notificaciones | Capacidades sujetas a configuración |
| 7. Validación | Pruebas, revisión de errores y documentación | Versión revisada |
| 8. Despliegue | Copias, publicación, monitorización y actualización | Instalación mantenible |

## 5.2. Pruebas y control de calidad

El repositorio incluye pruebas automatizadas en `server/tests/` para áreas como la API, contraseñas, controles de seguridad, personal de Staff, pagos simulados, copias, moderación y nombres. El conjunto de pruebas ayuda a detectar regresiones; no sustituye pruebas de aceptación, auditorías externas ni validación del servidor real.

| Área | Comprobación propuesta |
|---|---|
| Cuentas | Registro, inicio, sesiones, recuperación y 2FA según configuración |
| Permisos | Probar las acciones con cuentas de distintos roles y comunidades |
| Mensajes | Envío, respuesta, reacción, archivos, búsqueda y eventos en vivo |
| Moderación | Revisar denuncias, filtros, colas y trazabilidad administrativa |
| Persistencia | Reiniciar y comprobar datos; ensayar copia y restauración en entorno aislado |
| Archivos | Validar límites, formatos y comportamiento del análisis configurado |
| Cliente adaptable | Revisar anchos móviles, teclado y estados de carga/error |
| Despliegue | Verificar HTTPS, healthcheck, volúmenes y acceso a los paneles |
| Pagos e integraciones | Usar entornos de prueba y webhooks simulados antes de activar servicios reales |
| Rendimiento | Medir carga y latencia con escenarios definidos y datos de prueba |

## 5.3. Riesgos y mitigaciones

| Riesgo | Medida prevista |
|---|---|
| Pérdida o corrupción de datos | Copias independientes y simulacros periódicos de restauración |
| Error durante una actualización | Copia previa, healthcheck y procedimiento documentado de recuperación |
| Uso indebido de cuentas o permisos | Autorización en servidor, roles, 2FA y auditoría |
| Archivos dañinos o inapropiados | Validación, límites y análisis configurable con revisión humana |
| Caída del único servidor | Monitorización, alertas y recuperación; una copia no proporciona alta disponibilidad |
| Escalado más allá del diseño inicial | Medir antes de aumentar concurrencia o añadir réplicas |
| Dependencia de proveedores | Documentar configuración, costes, límites y alternativas |
| Moderación incorrecta | Revisión humana, políticas claras y mecanismos de apelación |

## 5.4. Mejoras futuras

Las mejoras se priorizarán según pruebas y necesidades reales. Algunas posibles líneas son mejorar las métricas de capacidad, simplificar la configuración de despliegue, ampliar accesibilidad y traducciones, automatizar pruebas de recuperación y estudiar una arquitectura distribuida solo si el crecimiento lo justifica.

## 5.5. Conclusiones

Hikarune integra en un mismo proyecto una aplicación de comunicación, herramientas de administración y una infraestructura autoalojable. La arquitectura actual permite describir con claridad cómo se conectan sus clientes, cómo se autorizan las acciones y dónde se conservan los datos. La separación del panel Staff y los mecanismos de copia y recuperación responden a necesidades de operación que van más allá de la interfaz del chat.

El proyecto también tiene límites que condicionan su uso: la mensajería no está cifrada de extremo a extremo, el servicio se ejecuta con un único proceso y la base de datos SQLite no está planteada para escalar horizontalmente sin cambios. Además, las integraciones externas y los controles legales requieren configuración y validación por parte del operador.

Por tanto, el resultado es una base funcional y ampliable para comunidades pequeñas o pilotos, no una garantía de disponibilidad, capacidad o cumplimiento para cualquier entorno. La siguiente etapa debe priorizar pruebas documentadas, restauraciones ensayadas, evaluación de carga y una revisión legal y operativa antes de ampliar el acceso público.

<div style="page-break-after: always;"></div>

# 6. Fuentes y documentación consultada

## 6.1. Documentación del proyecto

- `README.md`: resumen del producto, instalación y uso.
- `docs/GUIA-EDICION-Y-PRUEBAS-LOCALES.md`: estructura, desarrollo local y pruebas.
- `docs/GUIA-CLIENTE-ESCRITORIO.md`: funcionamiento y publicación del cliente Electron.
- `docs/GUIA-CORREO.md`: correo, verificación y recuperación de cuenta.
- `docs/STAFF-DESPLIEGUE.md`: arquitectura y puesta en marcha del panel Staff.
- `docs/MODERACION-ANTIBOTS-Y-SEGURIDAD.md`: moderación, detección automatizada y controles.
- `docs/SEGURIDAD-SERVIDOR.md`: consideraciones de seguridad de despliegue.
- `docs/COPIAS-Y-RECUPERACION.md`: copias, recuperación y límites de disponibilidad.
- `docs/NOVEDADES-VOZ-TAREAS-EFECTOS.md`: voz, tareas y funciones relacionadas.
- `docs/ESTADO-ANUNCIOS-Y-NOMBRES.md`: página de estado y otras funciones públicas.
- `deploy/docker/docker-compose.yml` y `Dockerfile`: composición de ejemplo y construcción del servicio.
- `server/tests/`: pruebas automatizadas del servidor.

## 6.2. Referencias técnicas generales

- Python Software Foundation, documentación de Python: https://docs.python.org/3/
- SQLite, documentación oficial: https://www.sqlite.org/docs.html
- Starlette y Uvicorn, documentación oficial: https://www.starlette.io/ y https://www.uvicorn.org/
- Docker, documentación oficial: https://docs.docker.com/
- Electron y WebRTC, documentación oficial: https://www.electronjs.org/docs/latest/ y https://developer.mozilla.org/docs/Web/API/WebRTC_API
- Reglamento General de Protección de Datos (Reglamento UE 2016/679): https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales: https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673
- Documentación del proveedor de pagos y de los servicios externos que se activen; sus condiciones y tarifas deben verificarse antes del despliegue.
- Referencias durante el desarrollo:
    - Matrix: https://matrix.org/docs/chat_basics/matrix-for-im/
    - Cinny: https://cinny.in/
- Apuntes personales: https://github.com/nisamov/linuxcore

## Oportunidad para empresas locales

Hikarune puede ofrecer a una empresa local un espacio identificable para publicar novedades, presentar un catálogo visual y conversar con una comunidad interesada. La empresa puede organizar canales, eventos y roles con una identidad propia. Esta propuesta es una posibilidad de uso del proyecto, no una garantía de captación de clientes ni de ingresos.
