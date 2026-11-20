# M7 — Claves de acceso

| | |
|---|---|
| **Lanzamiento** | 2.6.0 |
| **Status** | Planned — solo hoja de ruta, sin implementación |
| **Depende de** | M2 (presencia de hardware), M4 (copia de seguridad sellada y fusión), M5 (patrón de almacenamiento por registro) |
| **Desbloquea** | — |
| **Tema** | Almacenar credenciales WebAuthn y actuar como autenticador de plataforma |

---

## 1. Objetivo

Almacenar claves de acceso en la bóveda y exponer Zafonyx Local como un autenticador de plataforma, de modo que un navegador o una app nativa pueda crear y usar una clave de acceso sin una extensión del navegador.

Éxito significa: un usuario registra una clave de acceso en un sitio web, el SO enruta la solicitud a Zafonyx Local, se crea la credencial o se firma una aserción desde la bóveda cifrada y el resultado regresa a la parte confiada.

---

## 2. Problema

La bóveda almacena contraseñas y códigos de autenticación, pero no credenciales WebAuthn. A medida que los servicios pasan a claves de acceso, un gestor de contraseñas que no puede contener una se convierte en un registro parcial de las cuentas de un usuario.

Una clave de acceso no es una contraseña ni una semilla de autenticación:

| Propiedad | Contraseña/código de un solo uso | Clave de acceso |
|----------|--------------------------|---------|
| Secreto | Secreto o semilla simétrica | Clave privada asimétrica |
| Verificación | El servidor compara o deriva un código | La parte confiada verifica una firma sobre un desafío |
| Identidad | Servicio más nombre de usuario | Identificador de la parte confiada más identificador de credencial y de usuario |
| Contador | Ninguno | Contador de firmas opcional |
| Presencia del usuario | Desbloqueo de la app | Gesto de plataforma en el momento de la aserción |

Las claves de acceso también necesitan una integración con el SO. Una implementación exclusiva de Flutter no puede ser un autenticador de plataforma por sí sola.

---

## 3. Diseño

### 3.1 Fundación (realizada en hitos anteriores)

- App Flutter multiplataforma con una bóveda cifrada local.
- Clave de bóveda envuelta por hardware, liberada mediante un gesto del usuario (M2).
- Almacén relacional cifrado (M3).
- Contenedor de respaldo sellado y transferencia local autenticada (M4).

### 3.2 Almacenamiento de credenciales

Registro conceptual:

Un registro de credencial contiene un identificador de credencial público, el identificador de la parte confiada, un
identificador de usuario, la clave pública, la clave privada, un contador de firmas opcional, los transportes que
soporta la credencial, una etiqueta de visualización y las marcas de tiempo de creación y actualización.

Solo la **clave privada es texto cifrado**, se descifra durante la firma y se borra inmediatamente después. La
clave pública y el identificador de credencial no son secretos; el identificador de la parte confiada, el
identificador de usuario y el contador son metadatos confidenciales.

Reglas clave:

- La clave privada nunca se almacena en texto plano y se borra inmediatamente después de la firma.
- La clave pública y el identificador de credencial no son secretos.
- El identificador de la parte confiada y el identificador de usuario son necesarios para emparejar una aserción con el servicio y la cuenta correctos.
- El contador de firmas se conserva mediante copia de seguridad y fusión.

**La ubicación del almacenamiento es una decisión abierta.** Una de las primeras propuestas adjuntaba una clave de acceso a una entrada de cuenta. Esto entra en conflicto con el invariante de un tipo de registro por tienda que siguen los elementos de autenticador, las tarjetas y los registros cripto. La forma recomendada es un almacén de claves de acceso separado y una lista de claves de acceso en la carga útil de respaldo, con un enlace no secreto opcional a una entrada de cuenta. Cualquiera de las dos opciones debe decidirse antes de su implementación; consulte [open-questions.md](../open-questions.md).

### 3.3 Autenticador de plataforma

| Plataforma | Enfoque |
|----------|----------|
| Windows | Registrarse con el proveedor de claves de acceso del SO para que los avisos del sistema y del navegador puedan dirigirse a la app |
| macOS | Proporcionar la integración del proveedor de credenciales del sistema |
| Linux (planned) | Hoy no existe un proveedor uniforme de claves de acceso del SO; no está dentro del alcance de 2.6.0 |
| iOS/Android | Decisión de alcance pendiente: consulte [open-questions.md](../open-questions.md) |

**Funciona con estándares:** WebAuthn Nivel 2 o posterior, codificación de claves COSE, CBOR y conjuntos de firmas ES256/EdDSA, usando bibliotecas mantenidas en lugar de primitivas escritas a mano.

**Flujo:**

```
navegador / app → interfaz WebAuthn del SO → proveedor de credenciales de Zafonyx Local
  create: validar identificador de la parte confiada → generar un par de claves
          → almacenar la clave privada cifrada → devolver la atestación
  get:    coincidir credencial e identificador de la parte confiada
          → exigir presencia del usuario → firmar el desafío → devolver la aserción
```

El gesto del SO es la verificación de la presencia del usuario. Un autenticador de plataforma no debe firmar en silencio.

### 3.4 Autenticación local (casi realizada)

| Método | Estado |
|--------|--------|
| PIN de aplicación | Hecho |
| Biometría del dispositivo | Hecho |
| Clave de seguridad de hardware como método de desbloqueo | Opcional, no requerida |

### 3.5 Transferencia

Las claves de acceso deben viajar en el mismo contenedor de respaldo sellado que las cuentas y los elementos de autenticador, recifradas con la clave de destino. El patrón de fusión es el que estableció M4: mismo identificador, gana la hora más actualizada.

### 3.6 Demonio local y extensión del navegador (opcional, último recurso)

Solo si el autenticador del sistema resulta insuficiente para un navegador o sistema operativo soportado se
consideraría un puente local, combinado con una extensión de navegador complementaria. Añadiría
una superficie de ataque de red local y mantenimiento por navegador, por lo que se difiere hasta que el
autenticador de plataforma esté Shipped y la brecha sea real. No se ha diseñado ni programado ningún puente.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Autenticador de plataforma del sistema, no extensión primero | Experiencia nativa, sin instalación por navegador, presencia del usuario mediada por el SO |
| Clave privada cifrada bajo la clave de bóveda | Mismo modelo en reposo que las contraseñas y las semillas de autenticador |
| Firmar solo después de un gesto del SO | Un autenticador de plataforma no debe afirmar sin presencia del usuario |
| Extensión del navegador diferida | El demonio es un recurso alternativo, no la arquitectura |
| Las claves pasan por el contenedor sellado existente | Sin transporte nuevo; recifrar por identificador |

Rechazado: un producto de solo extensión, una clave privada en texto plano, la firma sin presencia del usuario y un servicio de sincronización de claves de acceso en la nube independiente.

**Abierto:** si las claves de acceso viven en una tienda separada o se integran en una entrada de cuenta, y qué plataformas están dentro del alcance de 2.6.0.

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros de claves de acceso | Campos, emparejamiento de claves, fusión, lista de respaldo |
| Integración con la tienda cifrada | Nuevo conjunto de registros y actualización del esquema |
| Motor WebAuthn | Manejo de desafíos, codificación, construcción de aserciones |
| Proveedores de plataforma | Registro del SO y puente hacia la app, por plataforma |
| Copia de seguridad y transferencia | Lista de claves de acceso opcional, recifrado al restaurar |
| Interfaz de usuario | Lista de claves de acceso, detalle, posibilidades de vinculación de cuentas |

---

## 6. Security properties

- [ ] Se puede crear una clave de acceso desde un navegador o una app nativa a través del aviso del SO, con la app como proveedor.
- [ ] La clave privada es texto cifrado en reposo y texto plano solo al firmar.
- [ ] Una aserción requiere un gesto de presencia del usuario; no existe una ruta de firma silenciosa.
- [ ] El emparejamiento entre la parte confiada y el identificador de usuario impide que una credencial se use para otro servicio.
- [ ] El contador de firmas se actualiza tras una aserción y sobrevive a la copia de seguridad y la fusión.
- [ ] Una clave de acceso recorre el contenedor de respaldo sellado y la transferencia local con recifrado.
- [ ] Cada plataforma soportada documenta su ruta de proveedor; una plataforma sin soporte muestra un estado claro en lugar de fallar de forma opaca.
- [ ] No se requiere ninguna extensión del navegador para la ruta principal.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Las API de autenticador del SO difieren y pueden requerir registro o firma con privilegios | Prototipar las rutas de Windows y macOS con antelación; mantener estrecha la interfaz orientada a la app |
| Linux no tiene una API de autenticador de plataforma uniforme | Mantener 2.6.0 para Windows y macOS; revisar Linux cuando se lance la plataforma |
| Es fácil equivocarse en la atestación y la validación de la parte confiada | Preferir las API de plataforma; probar con servicios reales |
| Las claves de acceso son de gran valor y difíciles de respaldar | Incluirlas en la copia de seguridad sellada y la transferencia desde el primer día |
| Almacén separado versus registro integrado | Decidir antes del trabajo de esquema; el resto de la arquitectura favorece una tienda independiente |
| La firma requiere una bóveda desbloqueada | Definir el flujo de desbloqueo y presencia; nunca guardar la clave de bóveda en un búfer de texto plano de larga duración |
| Brechas en la cobertura del navegador | El demonio y la extensión son el recurso alternativo, no el plan |

---

## 8. Provenance

Resume el alcance de 2.6.0 según lo planeado; ninguna parte está implementada. Las superficies de API de la plataforma, los identificadores de paquete y las ubicaciones de origen se retienen según el modelo de divulgación del [índice](../documentation-set.md).
