# 00 - Descripción general de los hitos

**Producto:** Zafonyx Local
**Línea de versión actual:** 2.3.0
**Plataformas:** Windows, macOS, iOS, Android (Linux planificado; web no compatible)
**Modelo:** Local primero. La bóveda y su clave permanecen en el dispositivo; ningún servidor retiene tampoco.

Relacionado: [criptografía](../cryptography.md) para la jerarquía de claves completa,
[modelo de amenaza](../threat-model.md) para cobertura del adversario y riesgo residual,
[protección de datos](../data-protection.md) para lo que puede salir del dispositivo, y
[seguro](../assurance.md) por lo verificado.

---

## 1. Arquitectura de un vistazo```
┌───────────────────────────────────────────────────────────────┐
│ User interface                                                │
│  lock screen · accounts · authenticator · securities          │
│  wallet (planned) · transfer · settings                       │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Application services                                          │
│  account records · authenticator records                     │
│  card / crypto records (planned) · encrypted store            │
│  backup container · transfer session · clipboard              │
│  security scoring · purchase entitlement                      │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Vault key layer — one interface, per-platform backends        │
│  device security chip · OS keystore · application PIN wrap    │
│                                                               │
│  wrap record · presence-gated release · protected session      │
└───────────────┬───────────────────────────────────────────────┘
                │
        vault key (32 bytes)
        ├── authenticated encryption per secret
        └── key derivation per purpose (e.g. database key)
```**Jerarquía de claves**```
user presence (biometric / device gesture)   or   app PIN
        │
        ▼
hardware or OS wrapping key  →  wrapped vault key (wrap record)
        │
        ▼
32-byte vault key
        ├── authenticated encryption: passwords, authenticator secrets, backups
        └── purpose-derived key: encrypted database
```La clave de la bóveda es siempre de 32 bytes y su formato de texto cifrado no cambia. Cada hito cambia solo **dónde descansa la clave** y **qué protege**.

---

## 2. Dependencias de hitos```mermaid
graph LR
  M0[M0 Foundation] --> M1[M1 Secret-safe vault]
  M1 --> M2[M2 Hardware root of trust]
  M1 --> M3[M3 Encrypted data store]
  M2 --> M4[M4 Zero-trust transfer]
  M3 --> M4
  M4 --> M5[M5 Wallet: bank cards]
  M5 --> M6[M6 Crypto wallet]
  M5 --> M7[M7 Passkeys]
  M2 --> M7
```- M2 y M3 son independientes entre sí pero ambos alimentan a M4.
- M4 necesita la capa de clave envuelta para la clave de la base de datos y la base de datos cifrada como objetivo de fusión transaccional.
- M5 / M6 / M7 son aditivos: no deben reabrir el almacenamiento ni las decisiones criptográficas tomadas en M1–M4.

---

## 3. Invariantes transversales

| # | Invariante | Consecuencia |
|---|-----------|-------------|
| 1 | La clave de la bóveda nunca sale del dispositivo y nunca se almacena sin envolver | Sólo un registro ajustado reposa en el disco; la clave activa es una sesión nativa protegida, no un búfer de larga duración a nivel de aplicación |
| 2 | Los secretos son bytes, no cadenas | Tampones limpiables con un solo propietario; el texto cifrado puede ser texto porque no necesita borrarse |
| 3 | Cada búfer secreto tiene exactamente un propietario | Los ayudantes piden prestado, los propietarios aclaran |
| 4 | Ningún secreto en registros, informes de fallos o resultados de diagnóstico | Se excluyen tokens, PIN, contraseñas, semillas de autenticación y códigos de emparejamiento sin procesar |
| 5 | La confidencialidad cubre el contenido y los metadatos | Los nombres de categorías, títulos, notas y recuentos no deben filtrarse en un cuerpo de copia de seguridad o transferencia |
| 6 | Sin degradación silenciosa | A los antiguos compañeros se les rechaza en lugar de aplicar un protocolo más débil |
| 7 | Un esquema por tipo de registro | Las cuentas, los elementos de autenticación, las tarjetas y las copias de seguridad criptográficas tienen cada uno su propio almacén y clave de copia de seguridad.
| 8 | Primero local | Sin retransmisión en la nube, sin clave del lado del servidor, no se requiere cuenta para la función de bóveda |
| 9 | El PIN de bloqueo del dispositivo es una credencial del dispositivo | Nunca transmitido, nunca utilizado como clave de transferencia, nunca almacenado en texto plano donde el hardware pueda sellarlo |
| 10 | Se requiere la presencia del usuario para liberar la clave | Un proceso en segundo plano no puede desencapsular la bóveda leyendo un archivo |

---

## 4. Modelo de amenaza

La columna de protección describe la versión actual. Cuando una amenaza se cubrió sólo parcialmente en versiones anteriores, se nombra el hito que la cerró; deliberadamente no se describe la naturaleza de la brecha anterior.

| Amenaza | Protección |
|--------|------------|
| Disco robado o carpeta de datos de aplicaciones copiada | Envoltura de hardware; una carpeta copiada no se puede descomprimir en ninguna plataforma respaldada por hardware (M2) |
| Malware ejecutándose como usuario conectado | Unwrap necesita un gesto del usuario o el PIN del hardware, no la lectura de un archivo (M2) |
| Volcado de memoria o instantánea del proceso | Sesión nativa protegida y buffers borrables en lugar de una clave de texto sin formato de larga duración (M1, M2) |
| Observador de LAN durante el emparejamiento o la transferencia | Apretón de manos poscuántico; todo cuerpo sellado; el token nunca se transmite (M4) |
| Archivo de copia de seguridad robado | Documento completo sellado bajo una clave derivada de una frase de contraseña; no hay metadatos claros (M4) |
| Viejo par obligando a un intercambio más débil | Versión de protocolo explícita; los viejos compañeros se negaron; sin respaldo (M4) |
| Fuerza bruta sin conexión del PIN de la aplicación | Contador de hardware o envoltura de memoria dura (M2); riesgo residual sólo en dispositivos sin hardware de seguridad |
| Un tipo de registro opcional que se filtra a los datos de la cuenta | Una tienda por tipo de registro; el almacén de cuentas nunca contiene una tarjeta, semilla o clave de acceso (M5–M7) |
| Uso silencioso de una clave de acceso | Se requiere un gesto de plataforma para cada afirmación (M7) |

**Riesgo residual aceptado:** un proceso que ya es el mismo usuario y puede observar la aplicación durante una operación criptográfica. El ajuste de hardware refuerza las copias fuera de línea y la memoria en reposo; no anula la inyección de código. Consulte [open-questions.md](../open-questions.md) §4 para conocer hasta dónde llega cada reclamo.

---

## 5. Pila de tecnología

| Capa | Elección | Notas |
|-------|--------|-------|
| interfaz de usuario | Aleteo / Dardo | 13 locales |
| Cifrado de bóveda | AES-256-GCM | Cifrado autenticado por secreto |
| Base de datos | Cifrado SQL | Almacén relacional cifrado |
| Frase de contraseña KDF | Argón2id | Duro como la memoria; parámetros viajan con el contenedor |
| KEM poscuántico | ML-KEM-768 | Efímero por sesión de transferencia |
| Custodia de llaves | Almacén de claves del sistema operativo o chip de seguridad del dispositivo | Publicado sólo después de la presencia del usuario; ver M2 |
| Códigos únicos | RFC 6238 | Múltiples algoritmos, recuentos de dígitos y períodos |
| Escaneo de código | QR | Importación de emparejamiento y autenticador |
| Desbloqueo de tienda | Compra desde la aplicación de la plataforma | Desbloqueo único |
| Informes de fallos | Servicio opcional de terceros, exclusión voluntaria | Sin contenido de bóveda, secretos ni portapapeles |

---

## 6. Cronograma de lanzamiento

| Lanzamiento | Hito | Estado | Titular |
|---------|-----------|--------|----------|
| 2,0 – 2,1 | M0 | Shipped | Shell de la aplicación, bóveda local, desbloqueo de la tienda |
| 2.2.0 | M1 | Shipped | Autenticador incorporado |
| 2.2.2 | M1 | Shipped | Secretos de solo bytes, borrado del portapapeles, correcciones de estabilidad |
| 2.2.6 | M1 | Shipped | Cambio de nombre del producto || 2.2.7 | M2 | Shipped | Custodia de claves controlada por presencia desde un chip de seguridad del dispositivo |
| 2.2.8 | M3 | Shipped | Base de datos relacional cifrada |
| 2.3.0 | M4 | Shipped | Contenedor de respaldo de frase de contraseña, uso compartido unidireccional, emparejamiento poscuántico |
| 2.4.0 | M5 | Planned | Cuenta / Billetera / Valores, tarjetas bancarias |
| 2.5.0 | M6 | Planned | Registros de respaldo de criptomonedas |
| 2.6.0 | M7 | Planned | Claves de acceso |

---

## 7. Qué desbloquea cada hito

| Hito | Resultado visible para el usuario | Resultado arquitectónico |
|-----------|----------------------|----------------------|
| M0 | Un administrador de contraseñas local en cuatro plataformas | Modelo de categoría/entrada, cifrado por secreto, pantalla de bloqueo |
| M1 | Códigos de autenticación dentro de la aplicación; copia e introducción más seguras | Almacén de autenticadores independiente; manejo de secretos a nivel de bytes |
| M2 | Desbloquear con un gesto del dispositivo; llave sellada en un chip de seguridad | Capa de custodia de claves; cerrar registro; sesión protegida |
| M3 | Bóveda transaccional más rápida; reinicio explícito en lugar de corrupción | Tienda relacional; migración verificada del formato antiguo |
| M4 | Copia de seguridad protegida con frase de contraseña; intercambio unidireccional; transferencia LAN segura | Un contenedor sellado; sesión de transferencia autenticada |
| M5 | Tarjetas bancarias en una sección Wallet separada | Almacenes por tipo de registro; claves de respaldo aditivas |
| M6 | Registros de respaldo criptográficos en Wallet | Esquema criptográfico de solo almacenamiento |
| M7 | Claves de acceso sin extensión del navegador | Integración del autenticador de plataforma |

---

## 8. No objetivos en todos los hitos

- Sincronización en la nube, una bóveda del lado del servidor o recuperación de cuentas asistida por el servidor.
- Cambiar el formato de cifrado de la bóveda o rotar la clave de la bóveda como parte de una función.
- Almacenamiento de tarjetas, copias de seguridad criptográficas o claves de acceso dentro del almacén de cuentas.
- Derrotar un proceso activo y totalmente comprometido (inyección, enganche durante una operación criptográfica).
- Transferencia por Bluetooth, retransmisión en la nube o uso compartido de múltiples receptores.
- Recuperar una frase de contraseña de respaldo olvidada.
- Publicar identificadores de implementación, esquemas o diseños de cables en estos documentos.

---

## 9. Cómo agregar o cambiar un documento de hito

1. **Instantánea**: versión, estado, dependencias, qué desbloquea.
2. **Objetivo**: la propiedad que establece el hito.
3. **Problema**: lo que el estado anterior no podía garantizar, descrito sin detalles explotables.
4. **Diseño**: el modelo y las garantías, a nivel de capacidad en lugar de a nivel de implementación.
5. **Decisiones y alternativas rechazadas**: por qué este diseño y qué no se construyó deliberadamente.
6. **Componentes**: responsabilidades, no estructura de código.
7. **Propiedades de seguridad**: declaraciones que se pueden verificar desde fuera de la implementación, incluidos los casos negativos.
8. **Riesgos**: exposición residual y partidas abiertas.
9. **Procedencia**: una línea que dice que el resumen se deriva del comportamiento del envío, sin citar artefactos internos.

Antes de agregar detalles, aplique el [modelo de divulgación](../documentation-set.md). La prueba para cualquier oración:

- ¿Describe *lo que está garantizado* o *cómo se construye*? Aquí sólo pertenece el primero.
- ¿Permitiría al lector apuntar a una plataforma específica? Si es así, generalice al nivel de capacidad.
- ¿Identifica un proyecto, documento o persona interna? Retírelo.
- ¿Es un valor de parámetro, esquema, nombre de clave o campo de conexión? Retírelo.
