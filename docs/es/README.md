# Zafonyx Local — documentación de seguridad pública

[Zafonyx Local](https://www.zafonyx.com) es una bóveda local para datos de seguridad en Windows, macOS,
iOS/iPadOS y Android. Inicios de sesión, claves de acceso, claves SSH, claves de API y pares de claves permanecen en sus dispositivos.
Compártalos entre dispositivos, exporte una copia de seguridad sellada e impórtela de nuevo. No hay bóveda en la nube ni
sincronización en la nube. Este repositorio es su documentación de seguridad pública: qué protege el producto, cómo
está diseñado para protegerlo y qué no afirma.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | Versiones 2.0 a 2.4.1 (shipped) y 2.5.0 (planned) |
| **Audiencia** | Revisores de seguridad, equipos de compras, integradores, usuarios |
| **Licencia** | [CC BY-ND 4.0](../../LICENSE) |

---

## Evaluar este producto en 30 minutos

No necesita un NDA, una llamada comercial ni un cuestionario para obtener una primera opinión. Lea en
este orden y deténgase donde su estándar de revisión quede satisfecho.

| Tiempo | Leer | La pregunta que responde |
|------|------|-------------------------|
| 5 min | Esta página | ¿Qué es, y qué no es en realidad? |
| 10 min | [Criptografía](cryptography.md) | Qué primitivas, qué claves, dónde descansan, qué no está probado |
| 5 min | [Modelo de amenazas](threat-model.md) | Contra quién defendemos, y contra quién explícitamente no |
| 5 min | [Protección de datos](data-protection.md) | Qué puede salir del dispositivo (muy poco) y bajo el control de quién |
| 5 min | [Assurance](assurance.md) y [preguntas abiertas](open-questions.md) | Qué está verificado, qué es solo diseño, qué no está probado |

Después use la [FAQ empresarial](enterprise-faq.md) para encajar lo anterior en un cuestionario de
compras, y [SECURITY.md](SECURITY.md) si está informando de una vulnerabilidad.

---

## Qué es el producto

- **Local-first.** La bóveda, su clave y sus datos permanecen en sus dispositivos. No hay servidor que retenga
  ni la bóveda ni su clave, no hay sistema de cuentas ni sincronización en la nube. La sincronización en red local y
  la compartición unidireccional mueven datos solo entre sus propios dispositivos; una copia de seguridad sellada puede exportarla e
  importarla el usuario.
- **Cuatro plataformas** desde una interfaz compartida: Windows, macOS, iOS/iPadOS y Android. Linux está
  Planned; no hay bóveda web, y no está Planned a corto plazo.
- **Gratis con límites, desbloqueada una vez.** El plan gratuito incluye todas las funciones con límites de elementos y transferencias;
  una compra única a través de las tiendas de plataforma — o directamente para la compilación de máquina
  única — elimina los límites. No hay suscripción.
- **Shipped** hasta 2.4.1: clave de bóveda envuelta por hardware liberada solo tras presencia del usuario,
  almacén relacional cifrado con migración verificada, contenedor de copia de seguridad sellado, sincronización local
  post-cuántica autenticada y compartición unidireccional, autenticador integrado, tipos de entrada de la bóveda (inicios de sesión,
  claves SSH, claves de API y pares de claves pública/privada), agente SSH en macOS y Windows, Autollenado de contraseñas
  en Apple (Safari y apps del sistema) y Android (Chrome probado), y claves de acceso como
  autenticador de plataforma. Windows usa autoescritura integrada en la app hoy; el Autollenado de formularios web espera una
  extensión del navegador que aún no se ha enviado.
- **Planned**: una sección Cartera para tarjetas bancarias y registros de copia de seguridad cripto (2.5.0).
  El material Planned es diseño, no comportamiento Shipped, y se etiqueta como tal donde aparece.

---

## Mapa de documentos

| Documento | Responde | Léalo si usted es |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | Primitivas, parámetros, jerarquía de claves, niveles de custodia, identificadores de afirmación | Criptógrafo o arquitecto de seguridad |
| [threat-model.md](threat-model.md) | Activos, adversarios, límites de confianza, riesgo residual | Evaluación de riesgos o revisión de diseño |
| [data-protection.md](data-protection.md) | Inventario de datos, rutas de salida, terceros, retención | DPO, responsable de privacidad, revisor legal |
| [data-monitor.md](data-monitor.md) | Receta práctica de captura de red para comparar el tráfico observado con la afirmación | Quien quiere verificar las salidas por sí mismo |
| [assurance.md](assurance.md) | Qué está verificado, cómo, y qué no está certificado | Auditando nuestras afirmaciones, no solo leyéndolas |
| [enterprise-faq.md](enterprise-faq.md) | Respuestas en formato compras, lista N/A, límite NDA | Completando un cuestionario de proveedor |
| [glossary.md](glossary.md) | Cada término usado en estos documentos | Nuevo en el producto o en el dominio |
| [milestones/00-overview.md](milestones/00-overview.md) | Arquitectura, dependencias, invariantes transversales | Quiere el sistema completo en una página |
| [milestones/](milestones/) m0–m7 | Un documento por hito: objetivo, problema, diseño, alternativas rechazadas, propiedades, riesgos | Revisando una garantía concreta |
| [open-questions.md](open-questions.md) | Decisiones de alcance abiertas, limitaciones conocidas, cómo leer una afirmación | Decidiendo hasta dónde llega cada afirmación |
| [SECURITY.md](SECURITY.md) | Cómo informar de una vulnerabilidad | Investigador o clasificando un hallazgo |
| [documentation-set.md](documentation-set.md) | Modelo de divulgación: qué publicamos, qué retenemos y por qué | Comprobando si somos consistentes |

---

## Qué publicamos y qué retenemos

Estos documentos se redactan al nivel que los productos de seguridad comerciales publican normalmente: lo
suficiente para juzgar el diseño y decidir si confiar en él, y no lo suficiente para reimplementar
el producto ni apuntar un ataque a una build concreta.

**Publicado**: objetivos del producto, la propiedad de seguridad que establece cada hito, modelo de amenazas,
elecciones de diseño y alternativas rechazadas, primitivas criptográficas y clases de parámetros que
afectan garantías al usuario, el nivel de capacidad en el que se apoya una plataforma, garantías
comprobables desde fuera de la implementación, limitaciones conocidas y calendario de versiones.

**Retenido**: detalle de implementación por plataforma, disposición del repositorio, nombres de funciones y módulos,
formatos de esquema y de cable, identificadores de paquete y tienda, umbrales de ajuste exactos y parámetros de coste,
y cualquier credencial o valor por dispositivo.

El modelo completo, incluido lo disponible bajo acuerdo escrito, está en
[documentation-set.md](documentation-set.md). Los valores de ajuste del producto se publican como rangos o
enunciados cualitativos. Las constantes fijadas por un estándar publicado — periodo por defecto de código de un solo uso,
tamaño de clave de cifrado — se publican exactamente, porque ocultarlas solo oscurecería
un estándar ya de dominio público.

---

## Qué no afirmamos

Los revisores deben descartar cualquier lectura más fuerte que esta lista:

- **Aún no hay auditoría ni certificación de seguridad de terceros.** No se posee ni se implica SOC 2, ISO/IEC 27001, FIPS 140-3
  ni validación Common Criteria. [Assurance](assurance.md) indica qué
  está y qué no está verificado.
- **Sin protección frente a un sistema operativo comprometido**, ni frente a código inyectado en el
  proceso en ejecución durante una operación criptográfica. El envoltorio por hardware endurece copias offline
  y memoria en reposo; no es un sandbox en tiempo de ejecución.
- **Sin bóveda en la nube, sin sincronización en la nube, sin recuperación.** No hay bóveda en servidor, ni escrow de claves,
  ni recuperación por el vendedor, ni forma de recuperar una frase de copia de seguridad olvidada. La sincronización en red local y
  la compartición son dispositivo a dispositivo y requieren acción del usuario. Es una propiedad de diseño, no una función ausente.
- **Sin bóveda en servidor, sin licencia impuesta por servidor.** Ningún servidor retiene datos de la
  bóveda, una clave de escrow ni una copia de su bóveda. La tienda de plataforma — o, para la compilación
  de máquina única, el endpoint de titularidad del vendedor — se consulta para confirmar una compra;
  ninguno recibe datos de la bóveda.
- **Los hitos Planned son diseños.** M5–M6 describen alcance previsto; no son comportamiento
  Shipped y no conllevan garantía hasta su publicación.

---

## Disposición del repositorio

```
README.md                 conmutador del repositorio (todos los locales)
SECURITY.md               conmutador de seguridad del repositorio (todos los locales)
LICENSE                   CC BY-ND 4.0
Makefile                  punto de entrada único para la comprobación de documentación
docs/en/                  conjunto de documentos en inglés (árbol canónico)
docs/en/README.md         esta página en inglés
docs/en/SECURITY.md       política de divulgación de vulnerabilidades en inglés
docs/en/documentation-set.md  modelo de divulgación e índice de hitos
docs/en/milestones/       un documento por hito, de m0 a m7
docs/{locale}/            réplicas traducidas de este árbol
tools/docs_check.py       puerta de divulgación y coherencia
tools/hooks/              hook commit-msg que rechaza un trailer co-autor automatizado
.github/workflows/        ejecuta la puerta en cada push y pull request
```

La puerta se ejecuta en CI en cada push y pull request: un documento que se sale del modelo de divulgación
o dos documentos que no coinciden hacen fallar la build en lugar de detectarse en revisión. También
escanea el historial de commits y rechaza un trailer co-autor de la herramienta que escribe
commits, para que un agente nunca figure como contribuidor. Localmente, `make check`
ejecuta lo mismo. `make self-test` demuestra que las reglas siguen activándose.

El mismo trailer se rechaza antes de que exista el commit mediante el hook `commit-msg`. Actívelo una vez por
clone:

```bash
git config core.hooksPath tools/hooks
```

Un mensaje que lleve el trailer se rechaza de plano, así que no puede entrar en el historial ni
necesitar reescritura posterior.

## Informar de una vulnerabilidad

No abra un issue público. Vea [SECURITY.md](SECURITY.md) para el canal privado, el alcance y
qué incluir. Nunca envíe contenido real de bóveda, contraseñas, semillas ni claves privadas.

## Licencia

Estos documentos están bajo [CC BY-ND 4.0](../../LICENSE): puede redistribuirlos
sin modificar, con atribución. El producto en sí es propietario.
