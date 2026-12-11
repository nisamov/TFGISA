# TFG ISA: despliegue, seguridad y funcionamiento de Hikarune

**Ciclo:** Administración de Sistemas Informáticos en Red (ASIR/ISA)  
**Módulo:** Proyecto de Administración de Sistemas Informáticos en Red  
**Autores:** Andrés Ruslan Abadías Otal (`@nisamov`) y Vladyslav Ostroushko (`@vuladisulavu-dot`)  
**Centro:** IES Sierra de Guara  
**Fecha:** diciembre de 2026

> **Público objetivo:** jóvenes de 16 a 35 años y empresas locales que buscan acercarse directamente a sus usuarios, mostrar catálogos y destacar su identidad. La edad mínima del servicio será 16 años.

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

Hikarune es una red social de comunicación que combina mensajes directos, comunidades, canales públicos y privados, foros, perfiles, personalización, moderación automática, roles jerárquicos y herramientas de administración. Está diseñada para jóvenes de 16 a 35 años y contempla canales de voz y llamadas como fase técnica posterior.

El problema que aborda el proyecto no es solo la comunicación, sino también el control de la infraestructura: la plataforma debe admitir cuentas reales, mantener los datos disponibles, separar las tareas administrativas del chat, proteger archivos y mensajes, y permitir actualizaciones sin perder la base de datos.

El proyecto se propone como una solución propia y desplegable, frente a servicios externos que no permiten decidir por completo dónde se guardan los datos ni cómo se administra la moderación. La aplicación se estructura en cuatro elementos principales:

- servidor Python con API, SQLite y funciones en tiempo real;
- cliente web adaptado a escritorio y móvil;
- aplicación de escritorio mediante Electron;
- despliegue con Docker, nginx o servicios del sistema.

El servicio debe resultar sencillo para usuarios entre 16 y 35 años, pero su administración debe ser profesional. Por ello, la moderación ordinaria dentro del chat se separa del resto de cuentas y se centraliza en un panel de Staff protegido.

## 1.2. Objetivos del proyecto

**Objetivo general:** diseñar, desplegar, asegurar, actualizar y documentar Hikarune como una red social para jóvenes de 16 a 35 años y empresas locales, con perfiles personalizados, roles jerárquicos, puntos internos, moderación automática, conexión entre plataformas, comunicación por texto y voz, catálogos comerciales, herramientas avanzadas de administración y decoración de comunidades, aplicaciones para móvil, Windows y Linux, y una estructura capaz de funcionar en servidores reales.

**Objetivos específicos medibles:**

| Nº | Objetivo | Indicador de logro |
|---|---|---|
| OE1 | Desplegar Hikarune accesible por HTTPS | Registro DNS activo, certificado válido y respuesta HTTP 200 en el dominio público |
| OE2 | Diferenciar los dominios de aplicación y administración | `chat.hikarune.online` o `hikarune.online` sirve la web y `mod.hikarune.online` sirve el panel Staff |
| OE3 | Mantener los datos y los archivos | Copias de la base de datos y de `hikarune-data` antes y después de la actualización |
| OE4 | Permitir comunidades reales | Al menos dos usuarios pueden crear o entrar en espacios, canales y mensajes con permisos distintos |
| OE5 | Proteger las cuentas | Contraseñas con scrypt, sesiones con hash, cookies seguras y protección CSRF |
| OE6 | Integrar moderación profesional | Auditoría, altas y bajas, sanciones, roles y permisos accesibles desde Staff |
| OE7 | Validar archivos multimedia | Rechazo inmediato de archivos ejecutables o peligrosos y análisis posterior configurable |
| OE8 | Automatizar la actualización | Actualización Docker con copia previa y restauración si el contenedor no inicia |
| OE9 | Mantener una aplicación mantenible | Documentación de instalación, variables, copias, migraciones y resolución de incidencias |
| OE10 | Aplicar la edad mínima de 16 años | Bloquear registro a menores de 16 años y mantener políticas y formularios actualizados |

## 1.3. Alcance y delimitación

**Incluye:**

- registro e inicio de sesión;
- cuentas, perfiles, avatares, banners y preferencias personales;
- comunidades, canales, categorías, foros, hilos y mensajes privados;
- roles, permisos, invitaciones, sanciones y registro de auditoría;
- mensajes, reacciones, respuestas, encuestas, archivos, imágenes y GIF;
- amigos, solicitudes, grupos personales, favoritos y mensajes guardados;
- sistema de Bits, misiones, niveles, insignias, tienda de perfil y suscripción PRO;
- panel independiente de Staff;
- soporte, correo opcional, doble factor TOTP y seguridad;
- despliegue con Docker o instalación sin Docker;
- actualizador y preparación del cliente de escritorio;
- copias de seguridad y migraciones automáticas.
- sistema de roles, jerarquías y permisos por comunidad;
- sistema de puntos internos para compras y recompensas;
- perfiles de usuario y personalización de temas, avatares y tarjetas;
- moderación automática mediante reglas, filtros y acciones configurables;
- canales de voz y llamadas como objetivo técnico pendiente de una infraestructura dedicada;
- conexión e interoperabilidad con otras plataformas mediante APIs y webhooks;
- acceso mediante web adaptable y instalables para móvil, Windows y Linux;
- modelo de precios accesibles, con funciones básicas gratuitas y ventajas opcionales.

**No incluye inicialmente:**

- cifrado de extremo a extremo;
- notificaciones móviles Web Push con la aplicación cerrada;
- una infraestructura de varios procesos o una base de datos distribuida;
- pruebas reales de Electron en todos los sistemas operativos;
- aceptación legal, fiscal o contable como asesoramiento jurídico;
- publicidad comercial real y cobros reales hasta configurar pasarela y documentación legal.

**Limitación arquitectónica:** el servidor está diseñado inicialmente con un proceso de Python y almacenamiento en memoria para tiempo real y límites. Esto es adecuado para cientos de usuarios, pero podría requerir rediseño si se pretende usar con miles o millones.

<div style="page-break-after: always;"></div>

# 2. Análisis del sector productivo y entorno empresarial

## 2.1. Caracterización de la entidad y usuarios

Hikarune puede utilizarse como red comunitaria general, como plataforma de comunicación para proyectos y grupos pequeños y como espacio de contacto directo para empresas locales. Estas empresas pueden acercarse a usuarios potenciales, mostrar catálogos, presentar novedades y abrir conversaciones sin intermediarios ni pasos innecesarios. Los usuarios pueden llegar directamente a la comunidad de la empresa desde enlaces, invitaciones o búsquedas, acceder a sus productos y contactar con ella.

La plataforma ofrece a las empresas múltiples herramientas de administración y decoración: perfiles públicos, insignias, roles, canales, banners, colores, eventos, catálogo visual, respuestas automatizadas y moderación. Así pueden diferenciarse de la competencia, crear una identidad reconocible y organizar la relación con su comunidad.

| Perfil | Edad aproximada | Necesidad principal |
|---|---:|---|
| Estudiantes y jóvenes | 16–18 años | Participar con seguridad, descubrir comunidades y comunicarse desde el móvil |
| Usuarios jóvenes | 18–25 años | Personalizar perfiles, compartir contenido y crear grupos de interés |
| Creadores y administradores | 16–35 años | Gestionar comunidades, moderar y programar actividades |
| Profesionales | 25–35 años | Comunicación rápida, privacidad, organización y automatización |
| Personal técnico | Todos los rangos indicados | Despliegue, mantenimiento, copias, seguridad y soporte |
| Empresas locales | 16–35 años de sus clientes | Mostrar catálogos, atender usuarios, publicar novedades y diferenciar su comunidad |

El rango comienza en 16 años. El registro debe impedir que menores de esa edad creen una cuenta y debe comprobar edad mínima, términos, política de privacidad y límites de comunidad.

## 2.2. Organigrama funcional

- **Propietario o operador:** administra la plataforma y los dominios.
- **Personal de Staff:** mantiene usuarios, comunidades, seguridad, pagos y auditoría.
- **Administrador de comunidad:** configura canales, roles y permisos dentro de su espacio.
- **Moderador:** atiende sanciones, contenido y registro de auditoría.
- **Desarrollador de bots:** crea o gestiona bots autorizados para su comunidad.
- **Usuario:** participa en chats, perfiles y comunidades.

## 2.3. Necesidades y oportunidades

- comunicación rápida desde navegador o aplicación de escritorio;
- comunidades temáticas y canales organizados;
- identidad visual personal mediante perfiles, insignias y roles;
- moderación comprensible sin convertir a todos los usuarios en administradores;
- privacidad y control sobre archivos, solicitudes y bloqueos;
- disponibilidad y actualización sencilla;
- monetización opcional mediante suscripciones, Bits y ventajas;
- posibilidad de crecer a nuevas funciones sin cambiar el núcleo desde cero.

La oportunidad técnica consiste en reunir las funciones básicas de una plataforma social, pero conservando la propiedad del servidor y reduciendo la dependencia de terceros para el almacenamiento y la administración.

## 2.4. Marco legal y normativa

- **RGPD y LOPDGDD:** mensajes, IP, imágenes, correos y perfiles son datos personales. Deben aplicarse minimización, finalidad documentada, derechos ARCO, conservación limitada y medidas de seguridad.
- **Protección de menores:** se debe fijar y comprobar la edad mínima, aplicando controles de acceso y revisión si cambia la normativa correspondiente.
- **Ley de Servicios Digitales:** se debe valorar si el tamaño y las funciones del servicio requieren procedimientos de notificación, moderación y resolución de conflictos.
- **LSSI-CE:** el acceso público requiere identificación del prestador, aviso legal, política de privacidad y cookies donde proceda.
- **Derecho de propiedad intelectual:** los GIF, imágenes, música y archivos deben contar con autorización o licencia apropiada.
- **Seguridad de menores:** moderación, bloqueo, denuncia, no difusión pública innecesaria de datos y educación en privacidad.
- **Cifrado y responsabilidad:** el operador puede leer mensajes porque no existe cifrado de extremo a extremo; esta limitación debe declararse de forma clara.

El proyecto no sustituye asesoramiento jurídico. Antes del lanzamiento público deben revisarse el aviso legal, los términos, la política de privacidad, el tratamiento de menores y los servicios opcionales de pago.

<div style="page-break-after: always;"></div>

# 3. Estudio de viabilidad técnica y arquitectura del sistema

## 3.1. Recopilación de información

### Sistema operativo y servidor

| Opción | Ventajas | Desventajas | Decisión |
|---|---|---|---|
| Ubuntu/Debian | Paquetes, documentación y soporte extendido | Administración Linux necesaria | Seleccionada |
| Windows Server | Integración con servicios Microsoft | Coste y menor adaptación al despliegue | No seleccionada |

### Contenedor frente a instalación directa

| Criterio | Docker Compose | Instalación sin Docker |
|---|---|---|
| Portabilidad | Alta | Media |
| Actualización | Reproducible y reversible | Se deben copiar archivos y reiniciar el servicio |
| Complejidad | Media | Baja o media |
| Persistencia | Volúmenes `hikarune-data` | Directorio `/var/lib/hikarune` |
| Adecuación | Alta para producción modular | Alta como alternativa existente |

### Base de datos

Se utiliza SQLite por su simplicidad, ausencia de servidor externo y capacidad para el alcance inicial del proyecto. Las migraciones se ejecutan al arrancar y permiten conservar datos entre actualizaciones.

**Riesgo:** SQLite no es adecuado por sí solo para escribir simultáneamente desde miles de usuarios. Antes de superar el alcance inicial se debe medir carga y decidir entre optimización, caché, replicas o migración a otro motor.

## 3.2. Infraestructura recomendada

Se propone una instalación Docker en un servidor Linux detrás de nginx o Nginx Proxy Manager. La aplicación expone internamente el puerto 8750 y nginx publica únicamente los puertos 80 y 443.

```mermaid
flowchart LR
    U[Usuarios web y móvil] -->|HTTPS 443| P[Nginx / Nginx Proxy Manager]
    D[App de escritorio] -->|HTTPS 443| P
    P -->|Puerto interno 8750| H[Contenedor Hikarune]
    H --> DB[(Base de datos SQLite)]
    H --> F[(Archivos y multimedia)]
    H --> M[Correo / LibreTranslate / Giphy opcionales]
    P --> S[Staff mod.hikarune.online]
    A[Script de actualización] -->|Copia y despliega| H
```

## 3.3. Arquitectura funcional

- **Servidor:** API Python, autenticación, sesiones, permisos y tareas periódicas.
- **Cliente web:** HTML, CSS y JavaScript modular servido desde `web/`.
- **App de escritorio:** Electron con actualizaciones mediante repositorio público de releases.
- **Landing:** sitio público `hikarune.online` con enlaces de descarga e invitación.
- **Panel Staff:** interfaz separada en `staffweb/`, protegida por Cloudflare Access y JWT.
- **Proxy:** terminación TLS, redirección, cabeceras y límites de subida.
- **Persistencia:** base de datos, avatares, archivos, GIF, configuraciones y copias.

## 3.4. Topología de dominios y puertos

| Elemento | Dominio o puerto | Uso |
|---|---|---|
| Aplicación | `hikarune.online` / `chat.hikarune.online` | Cliente web y API |
| Staff | `mod.hikarune.online` | Administración separada |
| Desarrolladores | `dev.hikarune.online` opcional | Panel de bots |
| Público interno | Puerto 8750 solo en loopback o red Docker | Aplicación Python |
| HTTPS | 443/TCP | Acceso público cifrado |
| HTTP | 80/TCP | Certificado y redirección a HTTPS |

`chat.hikarune.online` puede redirigir a `hikarune.online` conservando una sesión válida mediante un código temporal.

## 3.5. Seguridad técnica

- contraseñas con scrypt;
- sesión aleatoria guardada solo como hash;
- cookies `HttpOnly`, `Secure` y `SameSite`;
- comprobación CSRF por origen;
- cabeceras CSP, `nosniff` y protección contra incrustación;
- límites de intentos de inicio de sesión;
- registro, recuperación y confirmación de correo opcionales;
- TOTP y códigos de recuperación;
- validación de archivos por contenido y nombre;
- sandbox para mostrar archivos;
- escaneado opcional con ClamAV o servicio externo;
- autorización de roles por servidor, comunidad y canal;
- registro de auditoría y panel Staff separado;
- límites de subida ajustados al plan o ventaja PRO.

**Riesgos conocidos:** Cloudflare puede limitar subidas; un solo proceso mantiene datos en memoria; el servidor puede leer mensajes; no existe cifrado de extremo a extremo; no hay voz o vídeo; y las reglas antiabuso dependen de que el proxy proporcione información fiable.

<div style="page-break-after: always;"></div>

# 4. Estimación de recursos y presupuesto económico inicial

> Las cifras siguientes son estimaciones orientativas. Antes de entregar el proyecto deben sustituirse por presupuestos reales sin IVA de proveedores consultados y por cuotas vigentes.

## 4.1. Recursos materiales

| Recurso | Cantidad | Necesidad | Coste estimado |
|---|---:|---|---:|
| Servidor VPS o de montaje propio | 1 | Docker, Python, nginx y almacenamiento persistente | A presupuestar |
| Dominio principal y dominio Staff | 2–3 | DNS y certificados | Anual, a presupuestar |
| Copias de seguridad externas | 1 servicio | Base de datos y archivos fuera del servidor | Mensual, a presupuestar |
| Certificado TLS | 1 | Let's Encrypt o proveedor incluido | 0 € |
| Equipo de administración | 1 | Configuración y mantenimiento | Incluido en horas técnicas |
| Disco adicional o almacenamiento remoto | Según uso | Datos, archivos y copias | A presupuestar |

## 4.2. Recursos software

| Componente | Licencia o coste |
|---|---:|
| Ubuntu/Debian, Python, nginx, Docker, SQLite | Open Source o gratuito |
| Let's Encrypt/certbot | 0 € |
| GitHub Actions y releases públicos | 0 € o según plan |
| Electron y Node.js | Open Source o gratuito |
| LibreTranslate opcional | Open Source; coste de alojamiento propio |
| Giphy opcional | Requiere clave gratuita o de pago según plan |
| Stripe o PayPal opcional | Comisión por operación y configuración |
| Cloudflare opcional | Según plan |

## 4.3. Recursos humanos

| Fase | Tarea | Horas orientativas |
|---|---|---:|
| Análisis y requisitos | Definir alcance, usuarios y riesgos | 15 |
| Diseño técnico | Arquitectura, dominios y seguridad | 20 |
| Servidor | API, base de datos y migraciones | 50 |
| Cliente web | Interfaces, chat y responsive | 50 |
| Staff y moderación | Panel, permisos y auditoría | 25 |
| Despliegue | Docker, nginx, DNS y certificado | 15 |
| Copias y actualizaciones | Scripts y recuperación | 12 |
| Pruebas | Funcionales, seguridad y carga | 20 |
| Documentación | Manual técnico y guía de usuario | 15 |
| **Total orientativo** | | **222 h** |

El coste de mano de obra se calcula según el convenio, perfil profesional y horas dedicadas. Debe quedar identificado como trabajo propio o como coste técnico razonado.

## 4.4. Costes recurrentes

Los costes recurrentes pueden incluir:

- VPS o servidor;
- dominio;
- almacenamiento externo;
- correo electrónico;
- traducción opcional;
- monitorización;
- certificado, si no es Let's Encrypt;
- pasarela de pagos, comisiones y eventos legales;
- soporte y mantenimiento.

## 4.5. Financiación

Las opciones pueden ser financiación propia, un VPS de coste reducido en producción inicial, Kit Digital si es aplicable a la entidad operadora y subvenciones públicas vigentes. Antes de contratar debe verificarse la convocatoria, el CNAE, el agente digitalizador y si el hardware o la consultoría son elegibles.

<div style="page-break-after: always;"></div>

# 5. Guion de trabajo y calidad del diseño

## 5.1. Metodología

Se propone una metodología iterativa: instalar el mínimo funcional, probarlo, corregir fallos, añadir funciones y volver a probar antes de publicar.

| Fase | Trabajo | Resultado |
|---|---|---|
| 1. Requisitos | Usuarios, funciones, edad, datos y legislación | Alcance aprobado |
| 2. Diseño | Arquitectura, dominios, base de datos y permisos | Plano técnico |
| 3. Despliegue base | Docker, nginx, HTTPS y persistencia | Sistema accesible |
| 4. Backend | API, cuentas, mensajes y migraciones | Funciones principales |
| 5. Cliente web | Chat, perfiles, comunidades y móvil | Interfaz operativa |
| 6. Administración | Staff, auditoría, sanciones y seguridad | Administración separada |
| 7. Pruebas | Funcionales, regresión, carga y recuperación | Errores corregidos |
| 8. Producción | Copia, actualización y seguimiento | Servicio publicado |

## 5.2. Indicadores de calidad

| Área | Indicador objetivo | Comprobación |
|---|---|---|
| Disponibilidad | Al menos 99 % en fase piloto; meta final 99,9 % | Monitorización y registros |
| HTTPS | 100 % de respuestas públicas por 443 | Prueba de DNS y certificado |
| Actualización | 100 % conserva base de datos y archivos | Restaurar una copia en una maqueta |
| Acceso no autorizado | Ningún puerto distinto de 80/443 expuesto directamente | Escaneo externo |
| Archivos | 100 % rechazados según reglas configuradas | Pruebas con ejecutable y archivo cambiado de extensión |
| Permisos | Una prueba por operación crítica | Pruebas de dueño, administrador, moderador y usuario |
| Auditoría | Cada acción Staff aparece una vez | Comparar acción y registro |
| Migración | Una actualización de prueba no pierde datos | Copiar datos, migrar y restaurar |
| Rendimiento | Respuesta adecuada con al menos el volumen acordado | Prueba local y medición P95 |
| Seguridad móvil | Sin desbordamientos horizontales a 390 px | Prueba visual en Inicio, chat y ajustes |
| Edad mínima | Usuarios menores de 16 bloqueados | Prueba de registro y revisión de formularios y políticas |

## 5.3. Pruebas propuestas

- registro y inicio de sesión;
- cambio de contraseña y doble factor;
- creación de comunidad y canal;
- permisos de propietario, administrador y usuario;
- subir y eliminar archivos;
- subir GIF, avatar o imagen;
- enviar mensajes privados y solicitudes;
- bloquear y desbloquear usuarios;
- ejecutar moderación y revisar auditoría;
- probar mensajes lentos, encuestas y programaciones;
- actualizar el contenedor y restaurar una copia;
- comprobar que el puerto 8750 no queda expuesto;
- comprobar HTTPS, certificados y cabeceras;
- comprobar el responsive a 390 px;
- probar que no se heredan preferencias entre cuentas;
- revisar que el cambio de edad mínima se aplica antes del registro.

## 5.4. Entrega

La entrega debe incluir:

- código fuente actualizado;
- este documento;
- guía de instalación de Docker y sin Docker;
- guía de dominio, HTTPS y Staff;
- guía de copias y actualizaciones;
- inventario de variables de entorno;
- resultados de pruebas;
- presupuesto real;
- lista de riesgos conocidos;
- política de privacidad, aviso legal y normas de menores antes del lanzamiento.

<div style="page-break-after: always;"></div>

# 6. Fuentes y documentación consultada

- Documentación interna: `CONTEXTO.md`.
- RGPD y política europea de protección de datos.
- LOPDGDD y normas españolas aplicables.
- Reglamento de Servicios Digitales y LSSI-CE.
- Documentación de Docker, Docker Compose, nginx y Ubuntu/Debian.
- Documentación de SQLite.
- Documentación de Let's Encrypt y certbot.
- Documentación de Cloudflare Access, si se utiliza Staff.
- Documentación de Electron y electron-updater.
- Documentación de Stripe o PayPal, solo para la configuración final de pagos.

La normativa y los precios deben verificarse al entregar el proyecto, porque pueden haber cambiado respecto a la fecha de redacción.

## Oportunidades comerciales locales

Además de las funciones básicas de una red social, Hikarune ofrece oportunidades comerciales para empresas locales:

- contacto directo entre empresas locales y usuarios sin intermediarios innecesarios;
- publicación y organización de catálogos, ofertas y novedades dentro de comunidades;
- acceso abreviado a la empresa desde enlaces, invitaciones y perfiles públicos;
- herramientas de diseño y administración para diferenciar cada comunidad y reforzar su identidad.