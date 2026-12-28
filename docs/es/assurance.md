# Assurance

Qué está verificado para Zafonyx Local, cómo y qué no lo está. Este documento
permite a un revisor separar una garantía probada de una intención de diseño — y dejar las lagunas registradas en lugar de en un cuestionario.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.4.1 (shipped); elementos planned marcados |
| **Identificadores de afirmación** | `ASR-nn` |
| **Léase con** | [preguntas abiertas](open-questions.md) para los límites de cada afirmación |

---

## 1. Lo que está verificado

Cada propiedad de seguridad Shipped se comprueba con una prueba que falla si la propiedad se rompe.
Las propiedades se listan por hito; esta tabla indica cómo se comprueban.

| Propiedad | Comprobación | Hito |
|----------|-------|-----------|
| Secretos en texto cifrado en reposo, descifrados solo al revelar | Ida y vuelta e inspección en reposo | M0, M1 |
| Copiar la carpeta de datos de la app no da la clave en plataforma con hardware | Intento de copiar-abrir en dispositivos reales | M2 |
| Liberar la clave exige presencia; cancelar deja la bóveda bloqueada | Prueba negativa por nivel | M2 |
| Corregir un envoltorio fallido no recifra ni deja una bóveda inutilizable | Inyección de fallo durante la actualización del envoltorio | M2 |
| La migración lleva cada registro y borra el formato antiguo tras verificación | Comparación completa y rollback ante fallo inyectado | M3 |
| Títulos duplicados y enlaces huérfanos rechazados por el almacén | Intento desde cada ruta de escritura | M3 |
| El contenedor solo se abre con la frase de contraseña correcta y rechaza cualquier alteración | Ida y vuelta, corrupción de un bit en cuerpo y cabecera | M4 |
| La transferencia exige token de emparejamiento y PIN de sesión | Pruebas negativas por pares | M4 |
| Token incorrecto y PIN incorrecto fallan de forma idéntica | Comparación de comportamiento observable | M4 |
| Versión antigua de protocolo rechazada antes de conectar | Intento de degradación | M4 |
| El receptor no puede escribir en la bóveda del emisor | Intento de escritura durante la compartición | M4 |
| Los códigos importados coinciden con la app origen | Verificación cruzada con generadores de referencia | M1 |
| Una clave privada de clave de acceso es texto cifrado en reposo y se libera solo para firmar tras la presencia del usuario | Inspección en reposo y una prueba negativa cancelando el aviso de presencia | M7 |
| Una aserción requiere un gesto de presencia del usuario; no existe una ruta de firma silenciosa | Intento de aserción sin gesto y con la bóveda bloqueada | M7 |
| Las claves de acceso recorren la copia de seguridad y la transferencia ida y vuelta, recifradas; un par anterior recibe solo contraseñas y códigos | Pruebas de ida y vuelta y con pares de versión cruzada | M7 |
| Los tipos de entrada de la bóveda mantienen sus campos y secretos separados; el Autollenado y la búsqueda rápida solo ofrecen entradas de inicio de sesión | Pruebas de ida y vuelta por tipo y de visibilidad negativa | 2.3.8 |
| Las claves privadas SSH son texto cifrado en reposo y se liberan solo para firmar tras aprobación por solicitud; una solicitud rechazada, cancelada o bloqueada no firma nada | Inspección en reposo, pruebas negativas de aprobación y bloqueo, y pruebas de alcance por host | 2.3.8 |
| El Autollenado de contraseñas ofrece solo entradas de inicio de sesión coincidentes, requiere una bóveda desbloqueada y borra la copia de Autollenado de Apple al bloquear | Fixtures de coincidencia, pruebas negativas de la puerta de bloqueo e inspección en reposo de la copia | 2.3.4 |

**`ASR-01`** Una propiedad de seguridad solo es Shipped si una prueba puede fallar sobre ella. Sin prueba ejecutable, está **diseñada**, no garantizada.

**`ASR-02`** La custodia de clave se prueba en hardware real para cada nivel soportado, incluido sin chip, para ejercitar la ruta degradada.

---

## 2. Cómo se hace la comprobación

Al nivel útil para un revisor, sin publicar un plan de pruebas que cartografiaría la implementación:

- **Ida y vuelta e inspección en reposo** para cada tipo de registro cifrado.
- **Pruebas negativas** para cada barrera: credencial incorrecta, aviso cancelado, entrada alterada,
  par degradado, mensaje rejugado, solicitud de firma SSH rechazada y solicitud de Autollenado con la bóveda bloqueada.
- **Inyección de fallos** en los dos puntos que pueden perder datos: actualización del envoltorio y migración del almacén.
- **Matriz de dispositivos** para niveles de custodia, hardware y emuladores, incluido sin chip.
- **Comparación conductual** para indistinguibilidad — un token malo debe parecer un PIN malo ante el par.
- **Comprobaciones de plataforma y navegador** para la creación y aserción de claves de acceso a través de los proveedores de sistema operativo admitidos, en lugar de solo un RP simulado.

**`ASR-03`** Las pruebas cubren el fallo, no solo el éxito.

---

## 3. Lo que no está verificado

Expresado claramente: un revisor descubrirá estas lagunas; la sorpresa cuesta más confianza que un vacío declarado.

| No hecho | Consecuencia para usted |
|----------|----------------------|
| **Sin auditoría de seguridad de terceros** | Ninguna empresa independiente ha revisado diseño o implementación. Toda la assurance aquí es de primera parte |
| **Sin informe de prueba de intrusión** | Ninguno que compartir, público o bajo NDA |
| **Sin certificación** | Sin SOC 2, ISO/IEC 27001, FIPS 140-3 ni Common Criteria |
| **Sin verificación formal** | Diseño revisado y probado, no demostrado |
| **Sin bug bounty** | Informes bienvenidos y acreditados; no remunerados |
| **Sin SBOM publicado** | No producido; bajo solicitud; publicación Planned |
| **Sin afirmación de build reproducible** | Las builds de tienda se distribuyen a través de las tiendas de plataforma; no afirmamos una build verificable |
| **Sin sandbox de ejecución** | Proceso inyectado en vivo fuera de alcance — [modelo de amenazas](threat-model.md#5-riesgo-residual) |

**`ASR-04`** La ausencia de auditoría se divulga. Cuando una garantía reposa solo en pruebas de primera parte, este documento lo dice.

---

## 4. Distribución y actualizaciones

**`ASR-05`** Las builds de tienda se distribuyen a través de las tiendas de plataforma, que firman y entregan las actualizaciones. No hay canal de actualización side-load para una build de tienda. La compilación de máquina única se distribuye directamente y además lee una definición de actualización desde `app.passwordsafevault.com`; esa definición describe la pantalla de actualización y no lleva datos de la bóveda — su nombre de servidor se lista en [data-monitor §8](data-monitor.md#8-los-nombres-de-servidor-esperados-lista-de-permitidos).

**`ASR-06`** Una actualización preserva la bóveda: identidad de paquete estable, el cambio de custodia reescribe el envoltorio y no el contenido; ni recifrado ni invalidación de compra.

**`ASR-07`** Versiones soportadas y política de parches en [SECURITY.md](SECURITY.md). Línea superseded: solo parches críticos, a nuestra discreción; fin de vida: ninguno.

---

## 5. Gestión de vulnerabilidades

Resumen de [SECURITY.md](SECURITY.md), documento que hace fe:

- Informe privado vía GitHub Private Vulnerability Reporting en este repositorio.
- Objetivos: acuse en 5 días hábiles, evaluación en 10, corrección de gravedad alta en 30,
  divulgación coordinada normalmente 90 días tras el informe. Objetivos, no compromisos contractuales.
- Avisos vía GitHub Security Advisories, CVE solicitado si procede.
- Safe harbour para investigación de buena fe dentro del alcance.

**`ASR-08`** Una vulnerabilidad que contradiga una afirmación pública se trata como defecto de documentación y de código; ambos se corrigen.

---

## 6. Evidencia bajo NDA

Cuando un compromiso necesita más que este repositorio — detalle por plataforma, esquemas, formatos de cable, pruebas — se comparte bajo acuerdo escrito, nunca en repositorio público. Contenido y límites:

**Disponible bajo acuerdo escrito**

- Detalle de implementación de custodia por plataforma y nivel por clase de dispositivo.
- Pruebas para las propiedades del §1 y la matriz de dispositivos usada.
- Documentación de esquema y formato de cable para un integrador que deba interoperar.
- Revisión de arquitectura con los mantenedores.
- Lista de problemas conocidos y estado de remediación.

**No disponible bajo ningún acuerdo**

- Clave de bóveda, datos de cliente, cualquier valor por dispositivo.
- Informes de auditoría inexistentes. Un NDA no crea evidencia.
- Declaración de conformidad no evaluada.

**`ASR-09`** Nada retenido protege la reputación del producto. Se retiene para evitar un mapa de ataque. Todo elemento material para una decisión de confianza ya está en este repositorio.

---

## 7. Trazabilidad

Las afirmaciones llevan identificadores para citación y verificación automática:

| Prefijo | Documento |
|--------|----------|
| `CRY-nn` | [criptografía](cryptography.md) |
| `THR-nn` | [modelo de amenazas](threat-model.md) |
| `DAT-nn` | [protección de datos](data-protection.md) |
| `ASR-nn` | este documento |

**`ASR-10`** Cada identificador se define una vez y cada referencia resuelve. La comprobación es automática en CI en cada push y pull request: fallo por identificador colgante o duplicado, enlace o ancla rota, tabla de versiones incoherente, documento fuera del modelo de divulgación, conjunto reducido que vacía el control, o commit que acredita a una herramienta automatizada como co-autor.

---

## 8. Provenance

Construido a partir de las listas de propiedades y secciones de riesgo de
[M0](milestones/m0-foundation.md#7-security-properties) a
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), las propiedades de claves de acceso en
[M7 §6](milestones/m7-passkeys.md#6-security-properties), las comprobaciones shipped de 2.3.4–2.3.8 para
Autollenado de contraseñas, tipos de entrada de la bóveda y el agente SSH, las reglas de compatibilidad en
[preguntas abiertas §3](open-questions.md#3-reglas-de-compatibilidad-y-actualización), y
[SECURITY.md](SECURITY.md). Ningún plan de pruebas interno, seguimiento de defectos ni expediente de compromiso se reproduce aquí.
