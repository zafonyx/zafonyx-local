# Criptografía

El diseño criptográfico de Zafonyx Local: qué primitivas protegen qué, dónde descansan las claves, qué
se necesita para publicarlas y qué partes del diseño no están probadas.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.4.1 (shipped); los registros de cartera reutilizan las mismas primitivas |
| **Identificadores de afirmación** | `CRY-nn`, referenciados en la [FAQ empresarial](enterprise-faq.md) y [assurance](assurance.md) |
| **Revisado contra** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Nivel 2 |

Las afirmaciones aquí se refieren a **datos en reposo y datos en tránsito entre dispositivos**. No son
afirmaciones de sandbox en tiempo de ejecución. Cuando una afirmación tiene un límite, el límite se indica en la misma sección.

---

## 1. Jerarquía de claves

Una clave de bóveda de 32 bytes protege la bóveda. Todo lo demás es una envoltura o una clave
derivada de ella para un propósito específico.

```
presencia del usuario (biométrico / gesto del dispositivo)   o   PIN de aplicación
        │
        ▼
clave de envoltura dentro del límite de seguridad de la plataforma (no exportable)
        │
        ▼
clave de bóveda envuelta  ──►  clave de bóveda (32 bytes, solo en memoria, solo tras presencia)
                              ├── cifrado autenticado por secreto
                              │     contraseñas · secretos de autenticador
                              │     claves privadas de claves de acceso · claves privadas SSH
                              │     secretos de claves de API · claves privadas de pares de claves
                              │     secretos de tarjeta · material de recuperación cripto
                              └── claves derivadas por propósito
                                      ├── clave de base de datos
                                      └── clave de la copia local de Autollenado (Apple)
```

| Clave | Tamaño | Dónde descansa | Vida útil | Protege |
|-----|------|----------------|----------|----------|
| Clave de bóveda | 32 bytes | Nunca en reposo desenvuelta | Vida del proceso tras la presencia | Cada registro secreto |
| Clave de envoltura | Definido por plataforma | Dentro del chip de seguridad o llavero del SO, no exportable | Vida del dispositivo | La clave de bóveda |
| Registro de envoltura | Contiene la clave de bóveda envuelta | En disco | Vida del dispositivo | Nada por sí solo; inútil sin la clave de envoltura |
| Clave de base de datos | Derivada de la clave de bóveda | Nunca en reposo | Por almacén abierto | El almacén relacional |
| Clave de contenido de copia de seguridad | Aleatoria por copia de seguridad | Nunca en reposo | Un contenedor, luego se borra | El documento de respaldo |
| Clave de ajuste de frase de contraseña | Derivada por KDF | Nunca escrita | Un contenedor abierto | La clave de contenido de la copia de seguridad |
| Claves de dirección de sesión | Derivadas por transferencia | Nunca en reposo | Una sesión de transferencia | Una dirección de una transferencia |
| Nonce por secreto | Aleatorio por cifrado | Almacenado junto al texto cifrado | Por texto cifrado | Solo unicidad del nonce |

**`CRY-01`** La clave de bóveda nunca sale del dispositivo y nunca se almacena desenvuelta. Solo el registro
de envoltura reposa en disco.

**`CRY-02`** El formato de texto cifrado de la bóveda es estable en todas las versiones. Un cambio de custodia reescribe el
registro de envoltura, no el contenido de la bóveda, por lo que cambiar el PIN o el nivel de custodia nunca recifra
las entradas.

**`CRY-03`** La clave de base de datos no es la clave del almacén. Se deriva de la clave de bóveda para ese
propósito únicamente, de modo que la exposición de una clave derivada no expone la clave del almacén. Véase
[M3 §3.1](milestones/m3-encrypted-data-store.md#31-base-de-datos-y-claves).

---

## 2. Primitivas

| Propósito | Primitiva | Clase de parámetro | Estándar | Afirmación |
|---------|-----------|-----------------|----------|-------|
| Cifrado de secretos en reposo | AES-256-GCM | Clave de 256 bits, nonce de 96 bits, etiqueta de 128 bits | FIPS 197, SP 800-38D | `CRY-04` |
| Estiramiento de la frase de contraseña de respaldo | Argon2id | Con memoria dura; los parámetros viajan con el contenedor y se verifican antes de su uso | RFC 9106 | `CRY-05` |
| Acuerdo de clave de transferencia | ML-KEM-768 | KEM post-cuántico, efímero por sesión | FIPS 203 | `CRY-06` |
| Sellado de transporte de sesiones | Cifrado autenticado con claves por dirección | Una clave por dirección por sesión | — | `CRY-07` |
| Códigos de un solo uso | TOTP | SHA-1, SHA-256, SHA-512; recuentos de dígitos y periodos estándar | RFC 6238 | `CRY-08` |
| Hash de integridad | Familia SHA-2 | 256 bits y superiores | FIPS 180-4 | `CRY-09` |
| Firmas de claves de acceso | ES256 sobre claves COSE P-256 | Claves de credenciales WebAuthn | WebAuthn L2, RFC 9052 | `CRY-10` |
| Almacén relacional cifrado | SQLCipher sobre SQLite, cifrado con la clave de base de datos | La build se niega a abrir un almacén no cifrado | — | `CRY-11` |
| Aleatoriedad | CSPRNG del SO | Cada clave, nonce, token y PIN de sesión | — | `CRY-12` |

**`CRY-04`** Cada registro secreto — incluidas las contraseñas de inicio de sesión, los secretos de autenticador,
las claves privadas de claves de acceso, las claves privadas SSH, los secretos de claves de API y las claves privadas
de los pares de claves — se autentica individualmente y se cifra bajo la clave de bóveda con un nonce aleatorio
nuevo. Un nonce nunca se reutiliza bajo la misma clave.

**`CRY-05`** Una frase de contraseña de respaldo se estira con un KDF con memoria dura cuyos parámetros declarados se
leen del contenedor y se verifican en sus límites *antes* de ejecutar el KDF, de modo que un archivo manipulado no puede
agotar la memoria del dispositivo.

**`CRY-06`** Las sesiones de transferencia usan un KEM post-cuántico efímero, de modo que una sesión grabada no puede ser
abierta más tarde por un adversario cuántico, y ninguna clave de larga duración queda expuesta en una sola sesión.

**`CRY-07`** Cada dirección de una sesión de transferencia tiene su propia clave. Ambas partes rechazan una repetición
o un mensaje fuera de sesión.

**`CRY-08`** Los códigos de un solo uso siguen RFC 6238. Los parámetros por registro se conservan al importar, de modo que
el código generado coincide con la aplicación de la que procede.

**`CRY-09`** El hashing de integridad usa SHA-2 a 256 bits y superiores. Ni MD5 ni SHA-1 se usan para
ninguna decisión de integridad.

**`CRY-10`** Las firmas de claves de acceso usan ES256 sobre claves COSE P-256 con bibliotecas mantenidas,
no primitivas escritas a mano. El registro no usa atestación. Una parte confiada que exige atestación no está
soportada. Shipped en 2.4.0.

**`CRY-11`** El almacén relacional está cifrado con la clave de base de datos derivada por propósito. Una build que
no puede confirmar que la capa de cifrado esté activa se niega a abrir el almacén en lugar de escribir una
bóveda sin cifrar.

**`CRY-12`** Todo el material de claves, nonces, tokens de emparejamiento y PIN de sesión provienen del
CSPRNG del sistema operativo. No se usa ningún PRNG a nivel de aplicación para nada relevante para la seguridad.

Los parámetros fijados por una norma publicada se citan exactamente arriba, porque retenerlos solo oscurecería una norma que ya es de dominio público. Los valores de ajuste del producto —recuentos de reintento,
tiempos de reutilización, costes de KDF, tiempos de espera— se publican como rangos o enunciados cualitativos; la
política y su fundamento están en [documentation-set.md](documentation-set.md#modelo-de-divulgación).

---

## 3. Niveles de custodia de clave

El producto apunta a un **nivel de capacidad** y usa el más alto que el dispositivo puede satisfacer.
La detección ocurre en tiempo de ejecución y nunca se toma de un indicador configurable por el usuario. Un dispositivo que informa
un chip de seguridad pero no puede completar la operación se considera como si no lo tuviera.

| Nivel | Custodia | Qué libera la clave | Carpeta de datos de la app copiada |
|------|---------|-----------------------|---------------|
| A | Chip de seguridad del dispositivo | Credencial biométrica o de dispositivo del SO | No se puede desenvolver |
| B | Chip de seguridad del dispositivo | Solicitud de credencial del dispositivo | No se puede desenvolver |
| C | Chip de seguridad del dispositivo | PIN de aplicación, verificado dentro del chip | No se puede desenvolver; límite de reintentos aplicado por el chip |
| D | Llavero del SO, sin chip | Gesto del SO | No se puede desenvolver en silencio; más débil si se copia todo el perfil de usuario |
| E | Ajuste con memoria dura desde el PIN de aplicación | Solicitud de PIN | Puede ser atacado sin conexión; se usa solo cuando nada de lo anterior está disponible |

**Cobertura de plataforma**

| Plataforma | Mejor nivel disponible |
|----------|---------------------|
| Windows | TPM 2.0 con Windows Hello donde esté presente (A/B/C), llavero del SO en caso contrario (D), ajuste de PIN como base (E) |
| macOS, iOS | Secure Enclave, liberado tras una solicitud de credencial del dispositivo (A/B) |
| Android | Android Keystore / StrongBox donde esté presente (A/B/C), ajuste de PIN en emuladores y dispositivos sin él (E) |
| Linux (planned) | Llavero del SO (D) con ajuste de PIN como base (E); está planned un nivel respaldado por chip |

**`CRY-13`** En cada plataforma donde se usan los niveles A, B o C, un proceso que se ejecuta como el usuario que inició
sesión no puede obtener la clave de bóveda del disco sin que apruebe una liberación.

**`CRY-14`** La afirmación «sellado por hardware» se aplica únicamente a Windows, macOS, iOS y Android. En
Linux, una vez que se envíe, la clave de bóveda está protegida por el almacenamiento seguro del SO y la carpeta de datos
de la app copiada no es inútil para el mismo usuario allí. Este límite se repite allí donde aparece la afirmación.

Comportamiento completo por nivel, duración de la sesión y manejo de PIN: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Manejo de secretos en memoria

**`CRY-15`** Un secreto descifrado se guarda en un búfer de bytes borrable con exactamente un propietario y se
borra cuando ya no se muestra. Un secreto nunca se convierte en un tipo cadena inmutable
dentro del flujo de la bóveda, de modo que no puede sobrevivir hasta la recolección de basura ni en un volcado de memoria.

**`CRY-16`** El material secreto descifrado nunca se escribe en un registro, informe de fallo, archivo
de diagnóstico ni cuerpo de red. Solo se registran los metadatos del ciclo de vida y los errores.

**`CRY-18`** La firma del agente SSH libera una clave privada SSH solo para la operación de firma, tras
aprobación por solicitud. La clave se usa solo para firmar y se borra de la memoria de trabajo
inmediatamente después; nunca sale de la bóveda como texto plano. Los hosts opcionales de la entrada SSH
limitan qué hosts pueden recibir esa clave.

**`CRY-19`** Cuando la extensión de Autollenado de Apple conserva una copia local de registros de inicio de sesión, esa copia está
sellada bajo una clave derivada por propósito, contiene solo los campos necesarios para ofrecer y rellenar un inicio de sesión y
se borra cuando la bóveda se bloquea o el Autollenado se desactiva.

Las lagunas residuales en esta área —texto del método de entrada, rutas de pegado, gestores del portapapeles y la ausencia
de aislamiento fuera del heap— se enumeran en [preguntas abiertas](open-questions.md#2-limitaciones-conocidas)
en lugar de en una nota a pie de página.

---

## 5. Cifrado de sobre para copias de seguridad y transferencias

Una copia de seguridad es una cabecera versionada más un texto cifrado autenticado sobre todo el documento.

```
frase de contraseña ──KDF con memoria dura──► clave de envoltura ──► desenvolver clave de contenido ──► descifrar documento
```

- La clave de contenido es aleatoria, se usa una vez y se borra después de su uso.
- Cada secreto dentro del documento mantiene su propio texto cifrado, resellado bajo la clave de contenido, de modo que
  ningún secreto aparece nunca como texto plano en un documento que sale del dispositivo.
- La cabecera contiene solo lo que el lector necesita para abrir el cuerpo: versión del formato, parámetros del KDF
  y la clave de contenido envuelta. Los campos de la cabecera están autenticados; cambiar cualquiera de ellos invalida
  el cuerpo.
- Para la transferencia LAN, el material de la frase de contraseña es un token de emparejamiento más un PIN por sesión. El token
  es de alta entropía y nunca se transmite; el PIN es de baja entropía y nunca contribuye a las claves
  de sesión, de modo que no hay nada que un atacante sin conexión pueda probar.

**`CRY-17`** Un archivo de copia de seguridad robado no proporciona contraseñas, ni nombres de categoría, ni títulos de entrada ni
la clave de bóveda.

Diseño completo y alternativas rechazadas: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Mapeo de estándares

Se proporciona para que un revisor pueda comparar nuestro vocabulario con fuentes reconocidas.

| Área | Estándar | Cómo se relaciona este diseño |
|------|----------|----------------|
| Cifrado simétrico | FIPS 197, NIST SP 800-38D | AES-256-GCM en su construcción estándar |
| Vocabulario de gestión de claves | NIST SP 800-57 Parte 1 | «Wrap», «clave derivada» y «vida útil de clave» usados en el sentido estándar |
| KEM post-cuántico | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Hashing de contraseñas / KDF | RFC 9106 (Argon2) | Argon2id, con memoria dura |
| Contraseñas de un solo uso | RFC 6238 (TOTP) | Parámetros por registro conservados al importar |
| Autenticación de transporte | Vocabulario RFC 8446 | No TLS; el patrón de sellado sigue el mismo modelo de registro autenticado |
| Credenciales WebAuthn | WebAuthn Nivel 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Shipped, M7 |
| Manejo de vulnerabilidades | ISO/IEC 29147, ISO/IEC 30111 | Referenciado en [SECURITY.md](SECURITY.md) |

Nombrar un estándar describe la construcción que implementamos. **No** significa que el producto esté
validado, certificado ni aprobado bajo esa norma. Consulte [assurance](assurance.md).

---

## 7. Lo que no se afirma

- **Sin validación FIPS 140-3.** No se usan ni se afirman módulos validados. AES-256-GCM y los
  KEM post-cuánticos siguen los estándares nombrados; eso no es una certificación.
- **Sin verificación formal.** El diseño ha sido revisado, no verificado ni probado a máquina.
- **Aún no hay auditoría criptográfica de terceros.** Consulte [assurance](assurance.md).
- **Sin protección contra un sistema operativo comprometido** y ninguna contra código inyectado en
  el proceso durante una operación criptográfica. En el nivel E, no hay protección contra ataques sin conexión
  al PIN.
- **Sin secreto directo para el contenido de la bóveda.** La clave de bóveda es de larga duración por diseño; lo efímero
  por sesión se aplica únicamente a las sesiones de transferencia.
- **Sin cifrado negable ni volumen oculto.** Hay una bóveda y es lo que dice.
- **Sin Autollenado de códigos de verificación.** El Autollenado de contraseñas rellena solo nombres de usuario y contraseñas de inicio de sesión;
  los códigos de un solo uso permanecen en el autenticador integrado.
- **Sin agente SSH en iOS ni Android.** Esas plataformas almacenan entradas de clave SSH pero no ejecutan el
  agente; el agente SSH se envía solo en macOS y Windows.

---

## 8. Provenance

Derivado del comportamiento criptográfico shipped de 2.0 a 2.4.1 tal como se describe en
[M0](milestones/m0-foundation.md#33-criptografía-y-almacenamiento-de-claves),
[M1](milestones/m1-secret-safe-vault.md#32-manejo-de-secretos-de-solo-bytes),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), y
[M4](milestones/m4-zero-trust-transfer.md), con
[M7](milestones/m7-passkeys.md) para la suite de firmas de claves de acceso, y las funciones shipped de 2.3.4 y
2.3.8 (Autollenado de contraseñas, tipos de entrada de la bóveda y firma del agente SSH). Las opciones
de API por plataforma, los nombres de los elementos del llavero, las disposiciones de cable y los parámetros de coste exactos se retienen según el
[modelo de divulgación](documentation-set.md#modelo-de-divulgación).
