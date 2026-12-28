# Política de seguridad

Cómo informar de una vulnerabilidad en Zafonyx Local, qué está en alcance y qué ocurre después de
su informe.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | Versiones 2.0 a 2.4.1 |
| **Alternativa** | Si el canal privado no está disponible, abra un issue mínimo pidiendo contacto privado, sin detalle técnico |

---

## Informar de una vulnerabilidad

Infórmelo en privado mediante **GitHub Private Vulnerability Reporting** en este repositorio:

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Ese canal solo es visible para usted y los mantenedores. No abra un issue público, un pull
request público ni una publicación en redes sociales describiendo una vulnerabilidad sospechada.

### Qué incluir

- La plataforma y la versión de la aplicación donde observó el problema.
- Una descripción de la propiedad de seguridad afectada, no una cadena de explotación completa.
- Pasos de reproducción suficientes para que confirmemos el comportamiento.
- Si ha compartido el hallazgo con alguien más.

### Qué no incluir

- Contenido real de bóveda, contraseñas, semillas de códigos de un solo uso, claves privadas o palabras de recuperación.
- Sus credenciales de dispositivo ni una copia de su bóveda.
- Datos personales de cualquier persona que no sea usted.

Reproduzca contra una bóveda creada para pruebas. Si una prueba de concepto necesita un secreto, use un
valor desechable.

---

## Alcance

**Dentro del alcance**

- Diseño criptográfico: custodia de la clave de bóveda, cifrado por secreto, derivación de claves,
  contenedor de copia de seguridad sellado.
- Datos locales en reposo: el almacén de la bóveda, el registro de envoltura y todo lo que
  quede en disco tras bloqueo, restablecimiento o desinstalación.
- Copia de seguridad, restauración, intercambio unidireccional y transferencia LAN, incluida degradación de
  protocolo y rejugado.
- Manejo de secretos en la app en ejecución: búferes, portapapeles, registros, informes de fallo, captura de pantalla.
- Tipos de entrada de la bóveda y el agente SSH: aislamiento de campos, almacenamiento de claves privadas, alcance por host,
  aprobación por solicitud y borrado de la memoria de trabajo.
- Autollenado de contraseñas: coincidencia de sitios y apps, la copia sellada de Autollenado de Apple y el comportamiento
  de la puerta de bloqueo.
- La ruta del autenticador de plataforma de claves de acceso: almacenamiento de credenciales, creación,
  aserción y la puerta de presencia del usuario.
- Cualquier cosa que permita a un proceso del mismo usuario obtener contenido de bóveda sin
  presencia del usuario, en una plataforma donde se afirma el nivel respaldado por hardware.

**Fuera del alcance**

- Un sistema operativo comprometido, un dispositivo rooteado o con jailbreak con la app en ejecución, o código
  inyectado en la app durante una operación criptográfica. Es un riesgo residual declarado, no un
  defecto — véase [el modelo de amenazas](threat-model.md).
- Ataques físicos contra un dispositivo desbloqueado o cuyas credenciales se conocen.
- Molestia de disponibilidad en una LAN con una ventana de emparejamiento abierta, sin impacto en
  confidencialidad. Riesgo aceptado — véase [preguntas abiertas](open-questions.md).
- Vulnerabilidades en bibliotecas de terceros o SDK de plataforma. Infórmenlas upstream;
  indíquenoslo solo si nuestro uso de la biblioteca crea un impacto distinto.
- Funciones ausentes, incluida la ausencia de sincronización en la nube, recuperación de cuenta por el vendedor,
  Autollenado de formularios web en Windows o aplicación de licencia en servidor. Son elecciones deliberadas o
  lagunas documentadas, no defectos.
- Hallazgos que exigen modificar el paquete de la app, volver a firmarlo o
  desactivar protecciones del SO.

---

## Safe harbour

No emprenderemos acciones legales ni le denunciaremos a una plataforma por investigación de seguridad
que:

- permanezca en el alcance anterior,
- use cuentas, dispositivos y bóvedas que posea o esté autorizado a probar,
- evite violaciones de privacidad, destrucción de datos y degradación del servicio,
- nos dé tiempo razonable para corregir antes de divulgación pública, y
- no exfiltre datos más allá del mínimo necesario para demostrar el hallazgo.

Si no está seguro de si su investigación cae en esta declaración, pregunte primero por el
canal privado.

---

## Qué esperar

Objetivos, no compromisos contractuales. Ratificado el 2026-10-28; revisado anualmente.

| Etapa | Objetivo |
|-------|----------|
| Acuse del informe | 5 días hábiles |
| Evaluación inicial y gravedad | 10 días hábiles |
| Corrección o plan de mitigación para un problema confirmado | 30 días para gravedad alta |
| Divulgación pública coordinada | De común acuerdo, normalmente 90 días tras el informe |

Le diremos si no se cumplirá un objetivo y por qué. Le acreditaremos en el aviso salvo que
nos pida que no lo hagamos.

Los avisos se publican mediante GitHub Security Advisories en este repositorio, con CVE
solicitado cuando el hallazgo lo justifique.

## Sin bug bounty

No hay programa de recompensas pagadas por ahora. No queremos dar a entender que existe uno. Los informes siguen siendo
bienvenidos, los leen los mantenedores y se acreditan.

---

## Versiones compatibles

| Línea de versión | Status | Parches de seguridad |
|------------------|--------|---------------------|
| 2.4.x | Current | Sí |
| 2.3.x | Superseded | Solo críticos, a nuestra discreción |
| 2.2.x y anteriores | End of life | No |

Actualice mediante la tienda de la plataforma. Un cambio de custodia de clave reescribe
el registro de envoltura y nunca el contenido de la bóveda: actualizar no recifra ni
pone en riesgo entradas existentes — véase
[M2](milestones/m2-hardware-root-of-trust.md#36-ruta-de-actualización).
