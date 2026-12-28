# Zafonyx Local — conjunto de documentación

Documentación técnica pública de **Zafonyx Local**, una bóveda local para datos de seguridad. Inicios de sesión,
claves de acceso, claves SSH, claves de API y pares de claves permanecen en los dispositivos del usuario; la sincronización y la compartición unidireccional
funcionan por la red local, y la exportación e importación de copias de seguridad mueven un contenedor sellado. Este conjunto
describe la arquitectura de seguridad alcanzada, las garantías previstas
y los hitos que quedan.

| | |
|---|---|
| **Document status** | Public |
| **Cubre** | Versiones 2.0 a 2.4.1 (shipped) y 2.5.0 (planned) |
| **Audiencia** | Usuarios, revisores de seguridad, integradores, clientes potenciales |
| **No** | Guía de implementación, informe de auditoría ni sustituto de su propia evaluación de amenazas |

¿Nuevo en el conjunto? Empiece por la [portada del locale](README.md) para la ruta de evaluación de
30 minutos, o por [00-overview](milestones/00-overview.md) para toda la arquitectura en una página.

---

## El conjunto de documentos

| Documento | Qué cubre |
|----------|----------------|
| [cryptography](cryptography.md) | Primitivas, jerarquía de claves, niveles de custodia, política de parámetros, qué no se afirma |
| [threat-model](threat-model.md) | Activos, adversarios, límites de confianza, resumen STRIDE, riesgo residual |
| [data-protection](data-protection.md) | Inventario de datos, rutas de salida, terceros, retención, borrado |
| [assurance](assurance.md) | Qué está verificado, cómo, qué no está certificado, evidencia bajo NDA |
| [data-monitor](data-monitor.md) | Receta práctica para macOS y Windows para observar el tráfico de red propio de la app y compararlo con la afirmación |
| [enterprise-faq](enterprise-faq.md) | Respuestas en formato compras, lista no aplicable, límite NDA |
| [glossary](glossary.md) | Cada término definido una vez |
| [open-questions](open-questions.md) | Decisiones de alcance abiertas, limitaciones, lectura de afirmaciones |
| [milestones/00-overview](milestones/00-overview.md) | Arquitectura, dependencias, invariantes transversales |
| [milestones/](milestones/) m0–m7 | Un documento por hito |

Tres documentos responden primero a preguntas comerciales: **cryptography** (¿es sólido el diseño?), **data-protection** (qué sale del dispositivo),
y **assurance** (quién verificó y qué ocurre al informar).

---

## Modelo de divulgación

Nivel de divulgación habitual de productos de seguridad comerciales para material público: bastante para juzgar el diseño,
no bastante para escribir el software ni apuntar a una build concreta.

**Publicado**

- Objetivos del producto y propiedad de seguridad que establece cada hito.
- Modelo de amenazas, diseño elegido, alternativas rechazadas.
- Primitivas y parámetros que afectan garantías al usuario.
- Clase de capacidad de hardware o SO por plataforma, a nivel de capacidad.
- Garantías verificables desde fuera de la implementación.
- Limitaciones conocidas y riesgo residual.
- Calendario de versiones y dependencias entre hitos.

**Retenido**

- Detalle de implementación por plataforma: elección de API, secuencias de llamadas, módulos, puentes nativos.
- Disposición del repositorio, rutas, nombres de funciones, rutas de tests.
- Esquemas de base de datos, tablas, columnas, índices.
- Nombres de claves persistidas, elementos del llavero del SO, claves de configuración.
- Formatos de cable: campos, disposiciones de bytes, datos asociados, rutas, códigos de estado.
- Identificadores de bundle, productos de tienda, firma, endpoints de entorno.
- Valores de ajuste exactos: costes, plazos, presupuestos de reintento, tamaños.
- Cualquier valor de identificación, secreto o por dispositivo.

**La línea entre ambos**

- **Las constantes estándar se publican exactamente.** Periodo por defecto de un código de un solo uso, tamaño de clave,
  longitud de etiqueta — fijados por un estándar publicado; ocultarlos solo oscurecería algo ya público.
- **Los ajustes del producto se publican como rangos o de forma cualitativa.** «Un número acotado de fallos activa una pausa» se publica; el número no.
- **Capacidad, no configuración.** «Se apoya en un chip, liberado tras un gesto» se publica; API, nombre del elemento y secuencia de llamadas no.
- **Prueba para cada frase**: ¿garantiza *qué* o *cómo está construido*? ¿Ayuda a apuntar a una build? ¿Nombra un artefacto interno? Si sí, reescribir o suprimir.

**Bajo solicitud**

El material de implementación más profundo no se publica. Cuando un compromiso lo necesita, se
comparte solo bajo acuerdo escrito, nunca en un repositorio público — véase
[assurance §6](assurance.md#6-evidencia-bajo-nda).

**Informes de seguridad**

Si cree haber encontrado una vulnerabilidad, infórmela en privado por el canal de
[SECURITY.md](SECURITY.md). No abra un ticket público. Indique plataforma y
versión, sin incluir nunca contenido real de bóveda.

---

## Hitos

| # | Hito | Release | Status | Tema |
|---|-----------|---------|--------|-------|
| M0 | [Fundación y envoltorio del producto](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | App multiplataforma, bóveda local, desbloqueo único de tienda |
| M1 | [Bóveda segura para secretos](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | Códigos autenticador, secretos borrables, higiene del portapapeles |
| M2 | [Raíz de confianza de hardware](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped on four platforms | Clave de bóveda envuelta por hardware, presencia requerida |
| M3 | [Almacén de datos cifrado](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | Almacén relacional cifrado con migración verificada |
| M4 | [Transferencia de confianza cero](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | Contenedor de copia de seguridad sellado, intercambio unidireccional, emparejamiento post-cuántico |
| M5 | [Cartera: tarjetas bancarias](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | Separación Cuenta / Cartera / Valores, registros de tarjetas |
| M6 | [Cartera: criptomonedas](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | Copias de seguridad cripto solo almacenamiento |
| M7 | [Claves de acceso](milestones/m7-passkeys.md) | 2.4.0 | Shipped | Almacenamiento de claves de acceso y autenticador de plataforma |

Véase [open-questions.md](open-questions.md) para decisiones de alcance abiertas y límites de cada afirmación.

## Leyenda de estados

| Status | Meaning |
|--------|---------|
| Shipped | Disponible en una build publicada |
| In progress | Parcialmente disponible; no completo en cada plataforma soportada |
| Planned | Diseño existente; implementación no iniciada |

## Reglas fundamentales

1. **Las propiedades de seguridad son invariantes, no funcionalidades.** Las reglas en
   [00-overview](milestones/00-overview.md#3-invariantes-transversales) aplican a cada hito.
   Debilitarlas exige una decisión registrada.
2. **Los secretos son bytes, no texto.** Un secreto descifrado nunca se guarda en un tipo cadena inmutable;
   vive en un búfer borrable con un único propietario.
3. **Sin degradación silenciosa.** Las barreras de versión y protocolo rechazan un par antiguo en lugar de una ruta más débil.
4. **Los metadatos son datos.** Nombres de categoría, títulos y notas son tan confidenciales como los secretos.
5. **Los tipos de registro están aislados.** Los tipos de entrada de la bóveda (inicio de sesión, clave SSH, clave de API, par de claves
   pública/privada) comparten el almacén de entradas de la bóveda pero mantienen sus propios conjuntos de campos; los elementos de autenticador, las claves de acceso,
   las tarjetas y las copias cripto no comparten lista ni esquema con ellos.
6. **Las afirmaciones tienen límites.** Una garantía aquí cubre datos en reposo y transporte en red. No sobrevive a un SO comprometido ni a un proceso inyectado en vivo.

## Convenciones

- «Vault key»: clave simétrica de 32 bytes que protege el contenido de la bóveda.
- «Sealed»: cifrado autenticado bajo una clave que solo la parte destinataria puede derivar.
- «Hardware-sealed»: clave de bóveda envuelta por una clave no exportable de chip o llavero del SO, liberación tras presencia del usuario.
- «Tipo de entrada de la bóveda»: inicio de sesión, clave SSH, clave de API o par de claves pública/privada. Cada tipo muestra
  solo los campos que necesita; solo las entradas de inicio de sesión las ofrecen el Autollenado de contraseñas y la búsqueda rápida.
- Los números de versión remiten a versiones públicas de la app.
- Los identificadores de afirmación (`CRY-nn`, `THR-nn`, `DAT-nn`, `ASR-nn`) se definen una vez y son citables.
  La CI comprueba que ninguno quede pendiente.
