# Criptografía

El diseño criptográfico de Zafonyx Local: qué primitivas protegen qué, dónde descansan las claves, qué
se necesita para publicarlos y qué partes del diseño no están probadas.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 a 2.3.0 (enviado); primitivas de clave de acceso están previstas para 2.6.0 |
| **Identificadores de reclamo** | `CRY-nn`, referenciado en las [preguntas frecuentes de la empresa](enterprise-faq.md) y [assurance](assurance.md) |
| **Revisado contra** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Nivel 2 |

Las afirmaciones aquí se refieren a **datos en reposo y datos en tránsito entre dispositivos**. No son tiempo de ejecución
reclamaciones de zona de pruebas. Cuando una reclamación tiene un límite, el límite se establece en la misma sección.

---

## 1. Jerarquía de claves

Una clave de bóveda de 32 bytes protege la bóveda. Todo lo demás es una envoltura o una clave.
derivados de él para un propósito específico.

```
user presence (biometric / device gesture)   or   application PIN
        │
        ▼
wrapping key inside the platform security boundary (non-exportable)
        │
        ▼
wrapped vault key  ──►  vault key (32 bytes, only in memory, only after presence)
                              ├── per-secret authenticated encryption
                              │     passwords · authenticator secrets · card secrets
                              │     crypto recovery material · passkey private keys
                              └── purpose-derived keys ──► database key
```| Clave | Tamaño | Donde descansa | Toda la vida | Protege |
|-----|------|----------------|----------|----------|
| Clave de bóveda | 32 bytes | Nunca en reposo desenvuelto | Vida útil del proceso después de la presencia | Cada registro secreto |
| Clave de embalaje | Definido por plataforma | Dentro del chip de seguridad o almacén de claves del sistema operativo, no exportable | Vida útil del dispositivo | La clave de la bóveda |
| Envolver registro | Contiene la clave de la bóveda envuelta | En disco | Vida útil del dispositivo | Nada por sí solo; inútil sin la clave de envoltura |
| Clave de base de datos | Derivado de la clave de la bóveda | Nunca en reposo | Por tienda abierta | La tienda relacional |
| Clave de contenido de copia de seguridad | Aleatorio por copia de seguridad | Nunca en reposo | Un contenedor, luego se limpia | El documento de respaldo |
| Clave de ajuste de frase de contraseña | Derivado de KDF | Nunca escrito | Un contenedor abierto | La clave del contenido de la copia de seguridad |
| Teclas de dirección de sesión | Derivado por transferencia | Nunca en reposo | Una sesión de transferencia | Una dirección de una transferencia |
| Nonce por secreto | Aleatorio por cifrado | Almacenado al lado del texto cifrado | Por texto cifrado | Solo unicidad Nonce |

**`CRY-01`** La clave de la bóveda nunca sale del dispositivo y nunca se almacena sin envolver. Sólo una envoltura
el registro reposa en el disco.

**`CRY-02`** El formato de texto cifrado de la bóveda es estable en todas las versiones. Un cambio de custodia reescribe la
ajustar el registro, no el contenido de la bóveda, por lo que cambiar el PIN o el nivel de custodia nunca vuelve a cifrar
entradas.

**`CRY-03`** La clave de la base de datos no es la clave del almacén. Se deriva de la clave de la bóveda para eso.
propósito únicamente, por lo que la exposición de una clave derivada no expone la clave del almacén. Ver
[M3 §3.1](milestones/m3-encrypted-data-store.md#31-base-de-datos-y-claves).

---

## 2. Primitivos

| Propósito | Primitivo | Clase de parámetro | Estándar | Reclamo |
|---------|-----------|-----------------|----------|-------|
| Cifrado secreto en reposo | AES-256-GCM | Clave de 256 bits, nonce de 96 bits, etiqueta de 128 bits | FIPS 197, SP 800-38D | `CRY-04` |
| Ampliación de la frase de contraseña de respaldo | Argón2id | Duro como la memoria; los parámetros viajan con el contenedor y se controlan antes de su uso | RFC 9106 | `CRY-05` |
| Acuerdo de transferencia de clave | ML-KEM-768 | KEM poscuántico, efímero por sesión | FIPS 203 | `CRY-06` |
| Sellado de transporte de sesiones | Cifrado autenticado con claves por dirección | Una clave por dirección por sesión | — | `CRY-07` |
| Códigos únicos | TOTP | SHA-1, SHA-256, SHA-512; recuentos de dígitos y períodos estándar | RFC 6238 | `CRY-08` |
| Hash de integridad | Familia SHA-2 | 256 bits y superiores | FIPS 180-4 | `CRY-09` |
| Firmas de curvas elípticas (previstas) | ES256 y EdDSA sobre claves COSE | Claves de credenciales WebAuthn | WebAuthn L2, RFC 9052 | `CRY-10` |
| Almacén relacional cifrado | SQLCipher sobre SQLite, codificado por la clave de la base de datos | Build se niega a abrir una tienda no cifrada | — | `CRY-11` |
| Aleatoriedad | SO CSPRNG | Cada clave, nonce, token y PIN de sesión | — | `CRY-12` |

**`CRY-04`** Cada registro secreto se autentica individualmente y se cifra bajo la clave de la bóveda con una
nuevo nonce aleatorio. Un nonce nunca se reutiliza bajo la misma clave.

**`CRY-05`** Una frase de contraseña de respaldo se extiende con un KDF con memoria dura cuyos parámetros declarados son
leer desde el contenedor y verificar los límites *antes* de ejecutar KDF, por lo que un archivo manipulado no puede
memoria del dispositivo de escape.

**`CRY-06`** Las sesiones de transferencia utilizan un KEM post-cuántico efímero, por lo que una sesión grabada no puede ser
abierto más tarde por un adversario cuántico, y ninguna clave a largo plazo queda expuesta en una sola sesión.

**`CRY-07`** Cada dirección de una sesión de transferencia tiene su propia clave. Ambas partes rechazan una repetición
o mensaje fuera de sesión.

**`CRY-08`** Los códigos únicos siguen RFC 6238. Los parámetros por registro se conservan al importar, por lo que
El código generado coincide con la aplicación de la que procede.

**`CRY-09`** El hashing de integridad utiliza SHA-2 a 256 bits y más. Ni MD5 ni SHA-1 se utilizan para
una decisión de integridad.

**`CRY-10`** Las firmas de claves de acceso utilizarán ES256 y EdDSA sobre claves COSE con bibliotecas mantenidas.
no primitivos escritos a mano. Previsto para M7; no se envía ninguna pieza.

**`CRY-11`** El almacén relacional está cifrado con la clave de base de datos derivada de un propósito. Una construcción que
no puede confirmar que la capa de cifrado esté activa y se niega a abrir la tienda en lugar de escribir un
bóveda sin cifrar.

**`CRY-12`** Todo el material clave, nonces, tokens de emparejamiento y PIN de sesión provienen del sistema operativo
sistema CSPRNG. No se utiliza ningún PRNG a nivel de aplicación para nada relevante para la seguridad.

Los parámetros fijados por una norma publicada se citan exactamente arriba, porque la retenciónellos sólo oscurecerían una norma que ya es de dominio público. Valores de ajuste del producto: reintentar
recuentos, tiempos de reutilización, costos de KDF, tiempos de espera: se publican como rangos o declaraciones cualitativas; el
La política y su fundamento se encuentran en [documentation-set.md](documentation-set.md#modelo-de-divulgación).

---

## 3. Niveles de custodia clave

El producto apunta a un **nivel de capacidad** y utiliza el más alto que el dispositivo puede satisfacer.
La detección ocurre en tiempo de ejecución y nunca se toma de un indicador configurable por el usuario. Un dispositivo que informa
un chip de seguridad pero no puede completar la operación se considera que no lo tiene.

| Nivel | Custodia | Qué libera la llave | Carpeta de datos de la aplicación copiada |
|------|---------|-----------------------|---------------|
| Un | Chip de seguridad del dispositivo | Credencial biométrica o de dispositivo del sistema operativo | No se puede desenvolver |
| B | Chip de seguridad del dispositivo | Solicitud de credenciales del dispositivo | No se puede desenvolver |
| C | Chip de seguridad del dispositivo | PIN de aplicación, verificado dentro del chip | No se puede desenvolver; límite de reintentos aplicado por chip |
| D | Almacén de claves del sistema operativo, sin chip | Gesto del sistema operativo | No se puede desenvolver en silencio; más débil si se copia todo el perfil de usuario |
| mi | Ajuste de memoria dura desde el PIN de la aplicación | PIN de solicitud | Puede ser atacado sin conexión; se utiliza sólo cuando no hay nada de lo anterior disponible |

**Cobertura de plataforma**

| Plataforma | Mejor nivel disponible |
|----------|---------------------|
| Ventanas | Respaldado por chip cuando esté presente (A/B/C), almacén de claves del sistema operativo en caso contrario (D), ajuste de PIN como base (E) |
| macOS, iOS | Respaldado por chip, lanzado después de una solicitud de credencial del dispositivo (A/B) |
| Androide | Almacenamiento respaldado por hardware cuando esté presente (A/B/C), ajuste de PIN en emuladores y dispositivos sin él (E) |
| Linux (planificado) | Almacén de claves del sistema operativo (D) con ajuste de PIN como base (E); está previsto un nivel respaldado por chips |

**`CRY-13`** En cada plataforma donde se utilizan los niveles A, B o C, se ejecuta un proceso como el que ha iniciado sesión
El usuario no puede obtener la clave de la bóveda del disco sin que apruebe una liberación.

**`CRY-14`** La afirmación "hardware sellado" se aplica únicamente a Windows, macOS, iOS y Android. encendido
Linux, una vez que se envía, la clave de la bóveda está protegida por el almacenamiento seguro del sistema operativo y los datos de la aplicación copiados.
La carpeta no es inútil para el mismo usuario allí. Este límite se repite allí donde aparece el reclamo.

Comportamiento de nivel completo, duración de la sesión y manejo de PIN: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Manejo secreto en la memoria.

**`CRY-15`** Un secreto descifrado se guarda en un búfer de bytes que se puede borrar con exactamente un propietario y se
se borra cuando ya no se muestra. Un secreto nunca se convierte en un tipo de cadena inmutable
dentro del flujo de la bóveda, por lo que no puede sobrevivir hasta la recolección de basura o en un volcado de emergencia.

**`CRY-16`** El material secreto descifrado nunca se escribe en un registro, informe de fallo o diagnóstico.
archivo o un cuerpo de red. Solo se registran los metadatos del ciclo de vida y los errores.

Lagunas residuales en esta área: texto del método de entrada, rutas de pegado, administradores del portapapeles y la ausencia
de aislamiento fuera del montón: se enumeran en [preguntas abiertas](open-questions.md#2-limitaciones-conocidas)
en lugar de una nota a pie de página.

---

## 5. Cifrado de sobres para copias de seguridad y transferencias

Una copia de seguridad es un encabezado versionado más un texto cifrado autenticado en todo el documento.```
passphrase ──memory-hard KDF──► wrapping key ──► unwrap content key ──► decrypt document
```- La clave de contenido es aleatoria, se usa una vez y se borra después de su uso.
- Cada secreto dentro del documento mantiene su propio texto cifrado, re-sellado bajo la clave de contenido, por lo que
  ningún secreto aparece nunca como texto sin formato en un documento que sale del dispositivo.
- El encabezado contiene sólo lo que el lector necesita para abrir el cuerpo: versión del formato, parámetros KDF,
  y la clave de contenido empaquetado. Los campos de encabezado están autenticados; cambiar cualquiera de ellos invalida
  el cuerpo.
- Para la transferencia LAN, el material de la frase de contraseña es un token de emparejamiento más un PIN por sesión. la ficha
  es de alta entropía y nunca se transmite; el PIN es de baja entropía y nunca contribuye a la sesión
  claves, por lo que no hay nada que un atacante fuera de línea pueda probar.

**`CRY-17`** Un archivo de copia de seguridad robado no proporciona contraseñas, ni nombres de categorías, ni títulos de entradas ni
llave de la bóveda.

Diseño completo y alternativas rechazadas: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Mapeo de estándares

Proporcionado para que un revisor pueda comparar nuestro vocabulario con fuentes reconocidas.

| Área | Estándar | Cómo se relaciona este diseño |
|------|----------|----------------|
| Cifrado simétrico | FIPS 197, NIST SP 800-38D | AES-256-GCM en su construcción estándar |
| Vocabulario clave de gestión | NIST SP 800-57 Parte 1 | "Ajuste", "clave derivada" y "vida útil de la clave" utilizados en el sentido estándar |
| KEM poscuántico | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Hashing de contraseñas / KDF | RFC 9106 (Argón2) | Argon2id, con memoria dura |
| Contraseñas de un solo uso | RFC 6238 (TOTP) | Parámetros por registro conservados al importar |
| Autenticación de transporte | Vocabulario RFC 8446 | No TLS; el patrón de sellado sigue el mismo modelo de registro autenticado |
| Credenciales de WebAuthn | WebAuthn Nivel 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Planificado, M7 |
| Manejo de vulnerabilidades | ISO/IEC 29147, ISO/IEC 30111 | Referenciado en [milestones/m4-zero-trust-transfer.md](SECURITY.md) |

Nombrar un estándar describe la construcción que implementamos. **No** significa que el producto sea
validado, certificado o aprobado bajo esa norma. Consulte [garantía](assurance.md).

---

## 7. Lo que no se reclama

- **Sin validación FIPS 140-3.** Los módulos validados no se utilizan ni se reclaman. AES-256-GCM y el
  los KEM poscuánticos siguen los estándares nombrados; eso no es una certificación.
- **Sin verificación formal.** El diseño ha sido revisado, no verificado ni probado a máquina.
- **Aún no hay auditoría criptográfica de terceros.** Consulte [assurance](assurance.md).
- **Sin protección contra un sistema operativo comprometido** y ninguna contra el código inyectado en
  el proceso durante una operación criptográfica. En el nivel E, no hay protección contra ataques fuera de línea
  en el PIN.
- **Sin secreto directo para el contenido de la bóveda.** La clave de la bóveda tiene una larga duración por diseño; por sesión
  lo efímero se aplica únicamente a las sesiones de transferencia.
- **Sin cifrado negable ni volumen oculto.** Hay una bóveda y es lo que dice.

---

## 8. Provenance

Derivado del comportamiento criptográfico enviado de 2.0 a 2.3.0 como se describe en
[M0](milestones/m0-foundation.md#33-criptografía-y-almacenamiento-de-claves),
[M1](milestones/m1-secret-safe-vault.md#32-manejo-de-secretos-de-solo-bytes),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), y
[M4](milestones/m4-zero-trust-transfer.md), con M7 para las suites exclusivas planificadas. Por plataforma
Las opciones de API, los nombres de los elementos del almacén de claves, los diseños de los cables y los parámetros de costos exactos se retienen según la
[modelo de divulgación](documentation-set.md#modelo-de-divulgación).
