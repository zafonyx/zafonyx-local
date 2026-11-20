# M7 - Claves de acceso

| | |
|---|---|
| **Lanzamiento** | 2.6.0 |
| **Status** | Planned — solo hoja de ruta, sin implementación |
| **Depende de** | M2 (presencia de hardware), M4 (copia de seguridad sellada y fusión), M5 (patrón de almacenamiento por registro) |
| **Desbloquea** | — |
| **Tema** | Almacene las credenciales de WebAuthn y actúe como autenticador de plataforma |

---

## 1. Objetivo

Almacene las claves de acceso en la bóveda y exponga Zafonyx Local como un autenticador de plataforma, de modo que un navegador o una aplicación nativa pueda crear y usar una clave de acceso sin una extensión del navegador.

Éxito significa: un usuario registra una clave de acceso en un sitio web, el sistema operativo enruta la solicitud a Zafonyx Local, se crea la credencial o se firma una aserción desde la bóveda cifrada y el resultado regresa a la parte que confía.

---

## 2. Problema

La bóveda almacena contraseñas y códigos de autenticación, pero no credenciales de WebAuthn. A medida que los servicios pasan a claves de acceso, un administrador de contraseñas que no puede contener una se convierte en un registro parcial de las cuentas de un usuario.

Una clave de acceso no es una contraseña ni una semilla de autenticación:

| Propiedad | Contraseña/código de un solo uso | Clave de acceso |
|----------|--------------------------|---------|
| Secreto | Secreto o semilla simétrica | Clave privada asimétrica |
| Verificación | El servidor compara o deriva un código | La parte que confía verifica una firma en una impugnación |
| Identidad | Servicio más nombre de usuario | Identificador de usuario de confianza más credencial y identificador de usuario |
| Mostrador | Ninguno | Contador de firmas opcional |
| Presencia de usuarios | Desbloqueo de aplicaciones | Gesto de plataforma en el momento de la afirmación |

Las claves de acceso también necesitan una integración con el sistema operativo. Una implementación exclusiva de Flutter no puede ser un autenticador de plataforma por sí sola.

---

## 3. Diseño

### 3.1 Fundación (realizado en hitos anteriores)

- Aplicación Flutter multiplataforma con una bóveda cifrada local.
- Clave de bóveda envuelta en hardware, liberada mediante un gesto del usuario (M2).
- Almacén relacional cifrado (M3).
- Contenedor de respaldo sellado y transferencia local autenticada (M4).

### 3.2 Almacenamiento de credenciales

Registro conceptual:

Un registro de credenciales contiene un identificador de credencial público, el identificador de la parte confiada, un usuario
manejar, la clave pública, la clave privada, un contador de firma opcional, el transporta el
soportes de credenciales, una etiqueta de visualización y marcas de tiempo creadas y actualizadas.

Sólo la **clave privada es texto cifrado**, se descifra durante la firma y se borra inmediatamente después. el
la clave pública y el identificador de la credencial no son secretos; el identificador de la parte de confianza, usuario
handle y counter son metadatos confidenciales.

Reglas clave:

- La clave privada nunca se almacena en texto plano y se borra inmediatamente después de la firma.
- La clave pública y el identificador de credencial no son secretos.
- Se requiere el identificador de la parte de confianza y el identificador de usuario para hacer coincidir una afirmación con el servicio y la cuenta correctos.
- El contador de firmas se conserva mediante copia de seguridad y fusión.

**La ubicación del almacenamiento es una decisión abierta.** Una de las primeras propuestas adjuntaba una clave de acceso a una entrada de cuenta. Esto entra en conflicto con la invariante de un tipo de registro por tienda que siguen los elementos de autenticación, las tarjetas y los registros criptográficos. La forma recomendada es un almacén de claves de acceso separado y una lista de claves de acceso en la carga útil de respaldo, con un enlace no secreto opcional a una entrada de cuenta. Cualquiera de las dos opciones debe decidirse antes de su implementación; consulte [open-questions.md](../open-questions.md).

### 3.3 Autenticador de plataforma

| Plataforma | Enfoque |
|----------|----------|
| Ventanas | Regístrese con el proveedor de claves de acceso del sistema operativo para que las indicaciones del sistema y del navegador puedan dirigirse a la aplicación |
| MacOS | Proporcionar la integración del proveedor de credenciales del sistema |
| Linux (planificado) | Hoy en día no existe un proveedor uniforme de claves de acceso para el sistema operativo; no está dentro del alcance de 2.6.0 |
| iOS/Android | Decisión de alcance pendiente: consulte [open-questions.md](../open-questions.md) |

**Funcionan con estándares:** WebAuthn Nivel 2 o posterior, codificación de claves COSE, CBOR y conjuntos de firmas ES256/EdDSA, utilizando bibliotecas mantenidas en lugar de primitivas escritas a mano.

**Fluir:**```
browser / app → OS WebAuthn UI → Zafonyx Local credential provider
  create: validate relying-party identifier → generate a key pair
          → store the encrypted private key → return attestation
  get:    match credential and relying-party identifier
          → require user presence → sign the challenge → return assertion
```El gesto del sistema operativo es la verificación de la presencia del usuario. Un autenticador de plataforma no debe firmar en silencio.

### 3.4 Autenticación local (casi realizada)

| Método | Estado |
|--------|--------|
| PIN de aplicación | Hecho |
| Biometría de dispositivos | Hecho |
| Clave de seguridad de hardware como método de desbloqueo | Opcional, no requerido |

### 3.5 Transferencia

Las claves de acceso deben viajar en el mismo contenedor de respaldo sellado que las cuentas y los elementos de autenticación, reencriptados con la clave de destino. El patrón de fusión es el que estableció M4: el mismo identificador, la hora más actualizada gana.

### 3.6 Demonio local y extensión del navegador (opcional, último)

Sólo si el autenticador del sistema resulta insuficiente para un navegador o sistema operativo compatible.
sistema se consideraría un puente local, combinado con una extensión de navegador complementaria. agregaría
una superficie de ataque de red local y mantenimiento por navegador, por lo que se difiere hasta que la plataforma
Se envía autenticador y la brecha es real. No se ha diseñado ni programado ningún puente.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Autenticador de plataforma del sistema, no extensión primero | Experiencia nativa, sin instalación por navegador, presencia de usuario mediada por el sistema operativo |
| Clave privada cifrada bajo la clave de la bóveda | Mismo modelo en reposo que las contraseñas y las semillas de autenticación |
| Firmar sólo después de un gesto del sistema operativo | Un autenticador de plataforma no debe afirmar sin la presencia del usuario |
| Extensión del navegador diferida | El demonio es un recurso alternativo, no la arquitectura |
| Las claves pasan a través del contenedor sellado existente | No hay transporte nuevo; volver a cifrar por identificador |

Rechazado: un producto de solo extensión, una clave privada en texto sin formato, firma sin presencia del usuario y un servicio de sincronización de claves de acceso en la nube independiente.

**Abierto:** si las claves de acceso se encuentran en una tienda separada o están integradas en una entrada de cuenta, y qué plataformas están dentro del alcance de 2.6.0.

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros de clave de acceso | Campos, claves coincidentes, combinación, lista de respaldo |
| Integración de tienda cifrada | Nuevo conjunto de registros y actualización del esquema |
| Motor WebAuthn | Manejo de desafíos, codificación, construcción de afirmaciones |
| Proveedores de plataformas | Registro del SO y puente hacia la aplicación, por plataforma |
| Copia de seguridad y transferencia | Lista de claves de acceso opcionales, recifrado al restaurar |
| interfaz de usuario | Lista de claves de acceso, detalles, posibilidades de vinculación de cuentas |

---

## 6. Security properties

- [] Se puede crear una clave de acceso desde un navegador o una aplicación nativa a través del indicador del sistema operativo, con la aplicación como proveedor.
- [] La clave privada es texto cifrado en reposo y texto sin formato solo al firmar.
- [ ] Una afirmación requiere un gesto de presencia del usuario; no existe una ruta de firma silenciosa.
- [] La coincidencia entre la parte de confianza y el identificador de usuario impide que una credencial se utilice para otro servicio.
- [] El contador de firmas se actualiza después de una afirmación y sobrevive a la copia de seguridad y la fusión.
- [] Una clave de acceso recorre el contenedor de copia de seguridad sellado y la transferencia local con nuevo cifrado.
- [ ] Cada plataforma compatible documenta su ruta de proveedor; una plataforma sin soporte muestra un estado claro en lugar de fallar de manera opaca.
- [] No se requiere ninguna extensión del navegador para la ruta principal.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Las API de autenticación del sistema operativo difieren y pueden requerir registro o firma con privilegios | Cree prototipos de las rutas de Windows y macOS con anticipación; mantenga estrecha la interfaz orientada a la aplicación |
| Linux no tiene una API de autenticación de plataforma uniforme | Mantenga 2.6.0 para Windows y macOS; volver a visitar Linux cuando se lance la plataforma |
| Es fácil equivocarse en la atestación y la validación de la parte confiada | Prefiere las API de plataforma; prueba con servicios reales |
| Las claves de acceso son de gran valor y difíciles de respaldar | Incluirlos en la copia de seguridad sellada y transferir desde el primer día |
| Almacén separado versus registro incrustado | Decidir antes del trabajo del esquema; el resto de la arquitectura favorece una tienda independiente |
| La firma requiere una bóveda desbloqueada | Definir el flujo de desbloqueo y presencia; nunca guarde la clave de la bóveda en un búfer de texto sin formato de larga duración |
| Brechas en la cobertura del navegador | El demonio y la extensión son el recurso alternativo, no el plan |

---

## 8. Provenance

Resume el alcance de 2.6.0 según lo planeado; ninguna parte del mismo está implementada. Las superficies de API de la plataforma, los identificadores de paquetes y las ubicaciones de origen se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
