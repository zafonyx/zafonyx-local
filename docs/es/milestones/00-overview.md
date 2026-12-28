# 00 — Descripción general de los hitos

**Producto:** Zafonyx Local
**Línea de versión actual:** 2.4.1
**Plataformas:** Windows, macOS, iOS/iPadOS y Android (Linux planned; sin bóveda web)
**Modelo:** Local-first. La bóveda y su clave permanecen en el dispositivo; ningún servidor retiene ninguna de las dos.

Relacionado: [criptografía](../cryptography.md) para la jerarquía de claves completa,
[modelo de amenazas](../threat-model.md) para la cobertura del adversario y el riesgo residual,
[protección de datos](../data-protection.md) para lo que puede salir del dispositivo, y
[assurance](../assurance.md) para lo verificado.

---

## 1. Arquitectura de un vistazo

```
┌───────────────────────────────────────────────────────────────┐
│ Interfaz de usuario                                          │
│  pantalla de bloqueo · entradas de bóveda · autenticador · valores│
│  cartera (planned) · transferencia · ajustes                 │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Servicios de aplicación                                      │
│  tipos de entrada de bóveda · agente SSH · Autollenado de contraseñas│
│  registros de autenticador · registros de clave de acceso    │
│  registros de tarjeta / cripto (planned) · almacén cifrado   │
│  contenedor de respaldo · sesión de transferencia · portapapeles│
│  puntuación de seguridad · titularidad de compra             │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Capa de clave de bóveda — una interfaz, backends por plataforma│
│  chip de seguridad del dispositivo · llavero del SO · envoltura por PIN de aplicación│
│                                                               │
│  registro de envoltura · liberación con presencia · sesión protegida│
└───────────────┬───────────────────────────────────────────────┘
                │
        clave de bóveda (32 bytes)
        ├── cifrado autenticado por secreto
        └── derivación de clave por propósito (p. ej., clave de base de datos)
```

**Jerarquía de claves**

```
presencia del usuario (biométrico / gesto del dispositivo)   o   PIN de app
        │
        ▼
clave de envoltura de hardware o del SO  →  clave de bóveda envuelta (registro de envoltura)
        │
        ▼
clave de bóveda de 32 bytes
        ├── cifrado autenticado: contraseñas, secretos de autenticador, claves privadas de claves de acceso y SSH,
        │   secretos de claves de API, claves privadas de pares de claves, copias de seguridad
        └── claves derivadas por propósito: base de datos cifrada, copia local de Autollenado (Apple)
```

La clave de bóveda es siempre de 32 bytes y su formato de texto cifrado no cambia. Cada hito cambia solo **dónde descansa la clave** y **qué protege**.

---

## 2. Dependencias de hitos

```mermaid
graph LR
  M0[M0 Fundación] --> M1[M1 Bóveda segura para secretos]
  M1 --> M2[M2 Raíz de confianza de hardware]
  M1 --> M3[M3 Almacén de datos cifrado]
  M2 --> M4[M4 Transferencia de confianza cero]
  M3 --> M4
  M4 --> M5[M5 Cartera: tarjetas bancarias]
  M5 --> M6[M6 Cartera: criptomonedas]
  M2 --> M7[M7 Claves de acceso]
  M3 --> M7
  M4 --> M7
```

- M2 y M3 son independientes entre sí pero ambos alimentan a M4.
- M4 necesita la capa de clave envuelta para la clave de base de datos y la base de datos cifrada como objetivo de fusión transaccional.
- M7 se envió en 2.4.0 y se apoya en el almacén cifrado y el contenedor sellado, no en M5.
- M5 / M6 siguen siendo aditivos: no deben reabrir el almacenamiento ni las decisiones criptográficas tomadas en M1–M4.

---

## 3. Invariantes transversales

| # | Invariante | Consecuencia |
|---|-----------|-------------|
| 1 | La clave de bóveda nunca sale del dispositivo y nunca se almacena desenvuelta | Solo un registro de envoltura reposa en disco; la clave activa es una sesión nativa protegida, no un búfer de larga duración a nivel de aplicación |
| 2 | Los secretos son bytes, no cadenas | Búferes borrables con un solo propietario; el texto cifrado puede ser texto porque no necesita borrarse |
| 3 | Cada búfer secreto tiene exactamente un propietario | Los ayudantes piden prestado, los propietarios lo liberan |
| 4 | Ningún secreto en registros, informes de fallos ni resultados de diagnóstico | Se excluyen tokens, PIN, contraseñas, semillas de autenticación, claves privadas, secretos de API y códigos de emparejamiento sin procesar |
| 5 | La confidencialidad cubre el contenido y los metadatos | Los nombres de categoría, títulos, notas, hosts, endpoints, claves públicas y recuentos no deben filtrarse en un cuerpo de copia de seguridad o transferencia |
| 6 | Sin degradación silenciosa | A los pares antiguos se les rechaza en lugar de aplicarles un protocolo más débil |
| 7 | Los tipos de registro están aislados | Los tipos de entrada de la bóveda (inicio de sesión, clave SSH, clave de API, par de claves) comparten el almacén de entradas de la bóveda pero mantienen sus propios conjuntos de campos; los elementos de autenticador, las claves de acceso, las tarjetas y las copias de seguridad cripto tienen cada uno su propio almacén y clave de respaldo |
| 8 | Primero local | Sin retransmisión en la nube, sin clave del lado del servidor, sin sistema de cuentas; la sincronización y la compartición en red local son dispositivo a dispositivo |
| 9 | El PIN de bloqueo del dispositivo es una credencial del dispositivo | Nunca transmitido, nunca usado como clave de transferencia, nunca almacenado en texto plano donde el hardware pueda sellarlo |
| 10 | Se requiere la presencia del usuario para liberar la clave | Un proceso en segundo plano no puede desencapsular la bóveda leyendo un archivo |

---

## 4. Modelo de amenazas

La columna de protección describe la versión actual. Cuando una amenaza se cubrió solo parcialmente en versiones anteriores, se nombra el hito que la cerró; deliberadamente no se describe la naturaleza de la brecha anterior.

| Amenaza | Protección |
|--------|------------|
| Disco robado o carpeta de datos de la app copiada | Envoltura por hardware; una carpeta copiada no se puede desenvolver en ninguna plataforma respaldada por hardware (M2) |
| Malware ejecutándose como usuario conectado | Desenvolver necesita un gesto del usuario o el PIN del hardware, no la lectura de un archivo (M2) |
| Volcado de memoria o instantánea del proceso | Sesión nativa protegida y búferes borrables en lugar de una clave en texto plano de larga duración (M1, M2) |
| Observador de LAN durante el emparejamiento o la transferencia | Handshake post-cuántico; todo el cuerpo sellado; el token nunca se transmite (M4) |
| Archivo de copia de seguridad robado | Documento completo sellado bajo una clave derivada de una frase de contraseña; sin metadatos claros (M4) |
| Par antiguo que fuerza un intercambio más débil | Versión de protocolo explícita; los pares antiguos se rechazan; sin respaldo (M4) |
| Fuerza bruta sin conexión del PIN de aplicación | Contador de hardware o envoltura con memoria dura (M2); riesgo residual solo en dispositivos sin hardware de seguridad |
| Una entrada o registro que no es de inicio de sesión filtrándose a los datos de inicio de sesión | Los tipos de entrada de la bóveda mantienen conjuntos de campos separados y solo las entradas de inicio de sesión las ofrecen el Autollenado y la búsqueda rápida; los registros de autenticador, claves de acceso, tarjetas y cripto tienen sus propios almacenes (M7 shipped; M5–M6 planned) |
| Uso silencioso de una clave de acceso o una clave SSH | Se requiere un gesto de plataforma para cada aserción de clave de acceso; la firma SSH pide aprobación por solicitud (M7; 2.3.8) |
| Copia de Autollenado de contraseñas que permanece en disco | La copia de Autollenado de Apple está sellada y se borra al bloquear o cuando el Autollenado se desactiva (2.3.4) |

**Riesgo residual aceptado:** un proceso que ya es el mismo usuario y puede observar la app durante una operación criptográfica. La envoltura por hardware refuerza las copias sin conexión y la memoria en reposo; no anula la inyección de código. Consulte [open-questions.md](../open-questions.md) §4 para conocer hasta dónde llega cada afirmación.

---

## 5. Pila de tecnología

| Capa | Elección | Notas |
|-------|--------|-------|
| Interfaz de usuario | Flutter / Dart | 13 locales |
| Cifrado de bóveda | AES-256-GCM | Cifrado autenticado por secreto |
| Base de datos | SQL cifrado | Almacén relacional cifrado |
| KDF de frase de contraseña | Argon2id | Con memoria dura; los parámetros viajan con el contenedor |
| KEM post-cuántico | ML-KEM-768 | Efímero por sesión de transferencia |
| Custodia de claves | Llavero del SO o chip de seguridad del dispositivo | Publicada solo tras presencia del usuario; véase M2 |
| Tipos de entrada de la bóveda | Inicio de sesión, clave SSH, clave de API, par de claves | Campos específicos por tipo; solo los inicios de sesión los ofrecen el Autollenado y la búsqueda rápida (2.3.8) |
| Agente SSH | macOS y Windows | Aprobación por solicitud; claves con alcance por host; clave firmante borrada de la memoria (2.3.8) |
| Autollenado de contraseñas | Proveedores del sistema de Apple y Android | Safari en Apple; Chrome probado y apps vinculadas en Android; Windows almacena campos para una futura extensión y usa autoescritura (2.3.4) |
| Portapapeles | Borrado acotado por tipo e interruptor para desactivar el portapapeles | La entrega armada de Windows teclea sin escribir en el portapapeles (2.3.3) |
| Códigos de un solo uso | RFC 6238 | Múltiples algoritmos, recuentos de dígitos y periodos |
| Escaneo de código | QR | Importación de emparejamiento y autenticador |
| Desbloqueo de tienda | Compra desde la app de la plataforma | Gratis con límites; la compra única desbloquea recuentos y transferencias ilimitados |
| Informes de fallos | Servicio opcional de terceros, con exclusión voluntaria | Sin contenido de bóveda, secretos ni portapapeles |

---

## 6. Cronograma de lanzamiento

| Lanzamiento | Hito | Estado | Titular |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | Shell de la app, bóveda local, desbloqueo de la tienda |
| 2.2.0 | M1 | Shipped | Autenticador incorporado |
| 2.2.2 | M1 | Shipped | Secretos de solo bytes, borrado del portapapeles, correcciones de estabilidad |
| 2.2.6 | M1 | Shipped | Cambio de nombre del producto |
| 2.2.7 | M2 | Shipped | Custodia de claves controlada por presencia desde un chip de seguridad del dispositivo |
| 2.2.8 | M3 | Shipped | Base de datos relacional cifrada |
| 2.3.0 | M4 | Shipped | Contenedor de respaldo con frase de contraseña, compartición unidireccional, emparejamiento post-cuántico |
| 2.3.3 | — | Shipped | Entrega armada al portapapeles, vidas acotadas del portapapeles, interruptor para desactivar el portapapeles |
| 2.3.4 | — | Shipped | Autollenado de contraseñas en Apple y Android; puerta de bloqueo de Autollenado |
| 2.3.8 | — | Shipped | Tipos de entrada de la bóveda (inicio de sesión, clave SSH, clave de API, par de claves); agente SSH en macOS y Windows |
| 2.4.0 | M7 | Shipped | Almacenamiento de claves de acceso, autenticador de plataforma, importación, sincronización |
| 2.4.1 | — | Shipped | Línea de versión actual |
| 2.5.0 | M5, M6 | Planned | Cuenta / Cartera / Valores, tarjetas bancarias y registros de respaldo de criptomonedas |

---

## 7. Qué desbloquea cada hito

| Hito | Resultado visible para el usuario | Resultado arquitectónico |
|-----------|----------------------|----------------------|
| M0 | Una bóveda local en cuatro plataformas | Modelo de categoría/entrada, cifrado por secreto, pantalla de bloqueo |
| M1 | Códigos de autenticación dentro de la app; copia e introducción más seguras | Almacén de autenticador independiente; manejo de secretos a nivel de bytes |
| M2 | Desbloquear con un gesto del dispositivo; clave sellada en un chip de seguridad | Capa de custodia de claves; registro de envoltura; sesión protegida |
| M3 | Bóveda transaccional más rápida; restablecimiento explícito en lugar de corrupción | Almacén relacional; migración verificada del formato antiguo |
| M4 | Copia de seguridad protegida con frase de contraseña; compartición unidireccional; transferencia LAN segura | Un contenedor sellado; sesión de transferencia autenticada |
| M5 | Tarjetas bancarias en una sección Cartera separada | Almacenes por tipo de registro; claves de respaldo aditivas |
| M6 | Registros de respaldo cripto en Cartera | Esquema cripto de solo almacenamiento |
| M7 | Claves de acceso sin extensión del navegador | Integración del autenticador de plataforma |

Capacidades posteriores a los hitos enviadas sobre la misma arquitectura:

- **2.3.3–2.3.4** — entrega armada al portapapeles y vidas acotadas del portapapeles; Autollenado de contraseñas en
  Apple y Android.
- **2.3.8** — tipos de entrada de la bóveda (inicio de sesión, clave SSH, clave de API, par de claves) y el agente SSH en macOS y
  Windows.
- **2.4.0–2.4.1** — claves de acceso (M7) y la línea de versión actual.

---

## 8. No objetivos en todos los hitos

- Sincronización en la nube, una bóveda en la nube, un sistema de cuentas del vendedor o recuperación de cuenta asistida por el servidor.
- Cambiar el formato de cifrado de la bóveda o rotar la clave de bóveda como parte de una función.
- Almacenar tarjetas, copias de seguridad cripto o claves de acceso dentro del almacén de entradas de inicio de sesión.
- Vencer a un proceso activo y totalmente comprometido (inyección, enganche durante una operación criptográfica).
- Transferencia por Bluetooth, retransmisión en la nube o compartición con múltiples receptores.
- Recuperar una frase de contraseña de respaldo olvidada o una clave perdida vinculada al hardware sin una copia de seguridad o
  otro dispositivo sincronizado.
- Publicar identificadores de implementación, esquemas o disposiciones de cable en estos documentos.

---

## 9. Cómo agregar o cambiar un documento de hito

1. **Instantánea**: versión, estado, dependencias, qué desbloquea.
2. **Objetivo**: la propiedad que establece el hito.
3. **Problema**: lo que el estado anterior no podía garantizar, descrito sin detalles explotables.
4. **Diseño**: el modelo y las garantías, a nivel de capacidad en lugar de a nivel de implementación.
5. **Decisiones y alternativas rechazadas**: por qué este diseño y qué no se construyó deliberadamente.
6. **Componentes**: responsabilidades, no estructura de código.
7. **Propiedades de seguridad**: declaraciones verificables desde fuera de la implementación, incluidos los casos negativos.
8. **Riesgos**: exposición residual y partidas abiertas.
9. **Provenance**: una línea que dice que el resumen se deriva del comportamiento shipped, sin citar artefactos internos.

Antes de agregar detalles, aplique el [modelo de divulgación](../documentation-set.md). La prueba para cualquier frase:

- ¿Describe *lo que está garantizado* o *cómo se construye*? Aquí solo pertenece lo primero.
- ¿Permitiría al lector apuntar a una plataforma específica? Si es así, generalice al nivel de capacidad.
- ¿Identifica un proyecto, documento o persona interna? Retírelo.
- ¿Es un valor de parámetro, esquema, nombre de clave o campo de conexión? Retírelo.
