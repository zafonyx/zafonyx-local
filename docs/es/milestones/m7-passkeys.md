# M7 — Claves de acceso

| | |
|---|---|
| **Lanzamiento** | 2.4.0 |
| **Status** | Shipped |
| **Depende de** | M2 (presencia de hardware), M3 (almacén relacional cifrado), M4 (copia de seguridad sellada y fusión) |
| **Desbloquea** | — |
| **Tema** | Almacenar credenciales WebAuthn y actuar como autenticador de plataforma |

---

## 1. Objetivo

Almacenar claves de acceso en la bóveda y exponer Zafonyx Local como un autenticador de plataforma, de modo que un navegador o una app nativa pueda crear y usar una clave de acceso sin una extensión del navegador.

Shipped en 2.4.0. En una plataforma con un proveedor de sistema, el sistema operativo enruta una solicitud WebAuthn a Zafonyx Local, se crea la credencial o se firma una aserción desde la bóveda cifrada y el resultado regresa a la parte confiada. Una plataforma sin proveedor sigue almacenando y sincronizando claves de acceso; no crea ni inicia sesión por un sitio.

---

## 2. Problema

Antes de 2.4.0 la bóveda almacenaba contraseñas, códigos de autenticación y tipos de entrada, pero no credenciales WebAuthn. A medida que los servicios pasan a claves de acceso, un gestor de contraseñas que no puede contener una se convierte en un registro parcial de las cuentas de un usuario.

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

Una clave de acceso es su propio tipo de registro en su propio almacén dentro del almacén relacional cifrado. Un enlace opcional no secreto adjunta una clave de acceso a una entrada de cuenta, de modo que una clave de acceso guardada aparece en la entrada de bóveda correspondiente.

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

### 3.3 Autenticador de plataforma

| Plataforma | Proveedor |
|----------|----------|
| Windows | Proveedor de claves de acceso de Windows en Windows 11 22H2 o posterior: active el proveedor de claves de acceso de Windows en la app en Ajustes → Privacidad, luego active Zafonyx Local en Configuración de Windows → Cuentas → Claves de acceso → Opciones avanzadas y confirme con Windows Hello. Chrome y Edge pueden crear y usar claves de acceso; cada creación o inicio de sesión pide desbloquear con Windows Hello o el PIN. Windows 10 almacena y sincroniza claves de acceso sin actuar como proveedor |
| macOS | Proveedor de credenciales del sistema en macOS 14 o posterior, activado en Ajustes del Sistema → General → Autollenado y contraseñas. Safari puede crear claves de acceso nuevas; Chrome puede usar claves de acceso ya guardadas. Touch ID o el código del dispositivo desbloquea una solicitud |
| iOS / iPadOS | Proveedor de credenciales del sistema en iOS/iPadOS 17 o posterior, activado en Ajustes → General → Autollenado y contraseñas. Los navegadores usan la hoja del sistema, así que Zafonyx Local se puede elegir allí. Face ID, Touch ID o el código del dispositivo desbloquea una solicitud |
| Android | Proveedor de credenciales en Android 14 o posterior; Zafonyx Local se puede elegir como proveedor de credenciales para apps y Chrome. Las versiones anteriores de Android almacenan y sincronizan claves de acceso sin actuar como proveedor |

No se afirma integración como autenticador de plataforma para Linux (planned) ni visionOS. En Linux, las claves de acceso solo se almacenan y sincronizan.

**Funciona con estándares:** WebAuthn Nivel 2 o posterior, codificación de claves COSE, CBOR y ES256 sobre claves P-256, usando bibliotecas mantenidas en lugar de primitivas escritas a mano. El registro usa atestación `none`; la atestación packed no está implementada.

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

Las claves de acceso viajan en el mismo contenedor de respaldo sellado que las cuentas y los elementos de autenticador — la sincronización local, la compartición unidireccional y la exportación de archivo las llevan — recifradas con la clave de destino. Una clave de acceso restaurada se empareja con su entrada de cuenta en el dispositivo receptor.

Un dispositivo en 2.4.0 o posterior recibe claves de acceso; una build anterior sigue sincronizando contraseñas y elementos de autenticador.

### 3.6 Importación y re-registro guiado

- **Importación del sistema:** en Apple, iOS 26 o macOS 26 permite exportar desde la app Contraseñas a Zafonyx Local, con contraseñas, códigos de verificación y claves de acceso pasando juntos. En Android 14 o posterior, importe desde Google Password Manager.
- **Importación de archivo:** Apple Passwords (solo dispositivos Apple), 1Password, Bitwarden, Chrome / Edge y LastPass. Las contraseñas y los códigos de verificación aterrizan en una categoría con el nombre del vendedor. Un archivo de exportación no está cifrado y debe borrarse tras importarlo.
- El re-registro guiado pone sitios en cola para que se pueda crear una clave de acceso nueva con Zafonyx Local seleccionado. No lleva material de clave privada; el usuario crea la clave de acceso nueva en cada sitio y elimina la copia antigua solo después de guardar la nueva.

### 3.7 Demonio local y extensión del navegador (no construidos)

Un demonio WebAuthn local y una extensión de navegador complementaria se rechazaron como arquitectura. El proveedor de credenciales del sistema operativo es la única ruta de claves de acceso; no se envía ni se planea ningún servicio WebAuthn en bucle local ni extensión de navegador.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Autenticador de plataforma del sistema, no extensión primero | Experiencia nativa, sin instalación por navegador, presencia del usuario mediada por el SO |
| Clave privada cifrada bajo la clave de bóveda | Mismo modelo en reposo que las contraseñas y las semillas de autenticador |
| Firmar solo después de un gesto del SO | Un autenticador de plataforma no debe afirmar sin presencia del usuario |
| Almacén de claves de acceso separado con enlace opcional a una entrada de cuenta | Cumple el invariante de un tipo de registro por almacén y mantiene visible la clave de acceso en su entrada de bóveda |
| Las claves pasan por el contenedor sellado existente | Sin transporte nuevo; recifrar por identificador |
| Solo proveedores de plataforma, sin puente local | Sin servicio en bucle local ni mantenimiento por navegador; el proveedor del SO es el límite de seguridad |
| Atestación `none` | No se emite ninguna clave ni certificado de atestación; una parte confiada que exige atestación queda fuera de alcance |

Rechazado: un producto de solo extensión, una clave privada en texto plano, la firma sin presencia del usuario, un servicio de sincronización de claves de acceso en la nube independiente y un demonio WebAuthn local.

---

## 5. Componentes

| Responsabilidad | Rol |
|----------------|------|
| Registros de claves de acceso | Campos, emparejamiento de claves, fusión, lista de respaldo |
| Integración con la tienda cifrada | Nuevo conjunto de registros, actualización del esquema, recifrado al restaurar, fusión por identificador |
| Motor WebAuthn | Manejo de desafíos, codificación COSE y CBOR, generación de claves ES256, firma de aserciones |
| Proveedores de plataforma | Integración del proveedor de credenciales del SO para Windows, macOS, iOS/iPadOS y Android |
| Importación y migración | Importación del sistema y de archivos de vendedores, cola de re-registro guiado |
| Copia de seguridad y transferencia | Lista de claves de acceso en sincronización, compartición y exportación; recifrado al restaurar |
| Interfaz de usuario | Visualización de claves de acceso en la entrada de bóveda correspondiente, pantallas de importación y re-registro |

---

## 6. Security properties

- [x] Se puede crear una clave de acceso desde un navegador o una app nativa a través del aviso del SO, con la app como proveedor, en Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ y Android 14+.
- [x] La clave privada es texto cifrado en reposo y texto plano solo al firmar.
- [x] Una aserción requiere un gesto de presencia del usuario; no existe una ruta de firma silenciosa.
- [x] El emparejamiento entre la parte confiada y el identificador de usuario impide que una credencial se use para otro servicio.
- [x] El contador de firmas se actualiza tras una aserción y sobrevive a la copia de seguridad y la fusión.
- [x] Una clave de acceso recorre el contenedor de respaldo sellado y la transferencia local con recifrado.
- [x] Una plataforma sin proveedor almacena y sincroniza claves de acceso sin ofrecer creación ni inicio de sesión.
- [x] No se requiere ninguna extensión del navegador para la ruta principal.

---

## 7. Riesgos y brechas residuales

| Riesgo | Estado |
|------|--------|
| Las API de autenticador del SO difieren por plataforma y requieren registro del proveedor | Shipped por plataforma; la interfaz orientada a la app sigue estrecha |
| Sin integración como autenticador de plataforma en Linux (planned) ni visionOS | Brecha conocida; la integración como autenticador de plataforma no se afirma en ninguno, y Linux solo almacena y sincroniza claves de acceso |
| La atestación es `none` | Aceptado; una parte confiada que exige atestación no está soportada |
| Las claves de acceso son de gran valor y difíciles de respaldar | Incluidas en la copia de seguridad sellada y la transferencia desde el primer día |
| La firma requiere una bóveda desbloqueada | Puerta de presencia antes de firmar; la clave de bóveda nunca se guarda en un búfer de texto plano de larga duración |
| Las builds anteriores no reciben claves de acceso en una transferencia | Un dispositivo en 2.4.0 o posterior recibe claves de acceso; una build anterior sigue sincronizando contraseñas y elementos de autenticador |
| La cobertura del navegador difiere por plataforma | Documentada por plataforma en §3.3; Chrome en macOS usa claves de acceso guardadas, Safari las crea |

---

## 8. Provenance

Derivado del comportamiento shipped de la versión 2.4.0 y del historial de versiones públicas. Las superficies de API de la plataforma, los identificadores de paquete y las ubicaciones de origen se retienen según el modelo de divulgación del [índice](../documentation-set.md).
