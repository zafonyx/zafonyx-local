# M0 — Fundación y envoltorio del producto

| | |
|---|---|
| **Lanzamientos** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Depende de** | — |
| **Desbloquea** | M1, M2, M3 |
| **Tema** | Una bóveda local-first y multiplataforma con un desbloqueo de tienda único |

---

## 1. Objetivo

Incluye una bóveda local utilizable en Windows, macOS, iOS y Android donde la bóveda es local, los secretos están cifrados en reposo y el desbloqueo de pago es una compra única en la tienda en lugar de una suscripción o una cuenta.

M0 es la línea base que endurecen los hitos de seguridad posteriores. Varios de sus atajos son la razón por la que existen M1–M4.

---

## 2. Problema

El producto necesitaba un shell funcional antes de poder justificar una arquitectura de seguridad:

- Cuatro plataformas con diferentes reglas de entrada, empaquetado y tienda.
- Una bóveda sin sistema de cuentas: instalar y usar directamente, sin inicio de sesión ni perfil remoto.
- Un desbloqueo de pago que funciona sin conexión y sobrevive a la reinstalación sin un servidor de licencias.
- Un modelo de datos lo bastante sencillo de enviar: categorías de entradas de inicio de sesión.

---

## 3. Diseño

### 3.1 Shell de la aplicación

- Una base de código Flutter con un shell de navegación compartido.
- El escritorio se cierra a la bandeja del sistema en lugar de salir, con un menú de bandeja (mostrar, búsqueda rápida, iniciar al inicio, salir) y una tecla de acceso rápido global de búsqueda rápida que abre una ventana de búsqueda compacta.
- Inicio opcional al iniciar sesión en el SO.
- El móvil usa navegación inferior; el escritorio usa una barra lateral con los mismos destinos.
- Interfaz localizada; el producto se publica en 13 idiomas.

### 3.2 Modelo de datos de la bóveda

Un mapa del nombre de categoría a una lista ordenada de entradas, persistido como un único documento.

Una entrada tiene un título, su contraseña, una nota opcional y la hora de la última actualización. Solo la contraseña
es texto cifrado; el título y la nota se almacenan como metadatos confidenciales. Un título es único
dentro de su categoría, y su longitud está acotada.

- El orden de las categorías es el orden de las claves del mapa; las entradas van de más recientes a menos recientes por hora de actualización.
- La primera instalación siembra dos categorías de muestra.

### 3.3 Criptografía y almacenamiento de claves

- Se genera una clave de bóveda de 32 bytes en el primer uso.
- Cada contraseña se cifra y autentica con un nonce aleatorio.
- La clave de bóveda estaba protegida por un almacenamiento seguro de la plataforma; la envoltura por hardware y la presencia por uso
  llegan en M2.

### 3.4 Conjunto de funciones

| Área | Comportamiento |
|------|-----------|
| Bóveda | Categorías, entradas de inicio de sesión, añadir/editar/eliminar, mover entre categorías, títulos únicos |
| Generador | Longitud ajustable y juegos de caracteres, indicador de fuerza, copia |
| Seguridad | Puntuación más lista de contraseñas débiles/reutilizadas/antiguas, profundizar en la entrada |
| Búsqueda | Coincidencia de varios términos con frases entre comillas |
| Copia de seguridad | Exportación JSON y fusión por hora de actualización |
| Bloqueo | Pantalla de bloqueo con PIN, biometría opcional, bloqueo automático, bloqueo manual |
| Sistema de cuentas | Ninguno: la bóveda se abre directamente, sin inicio de sesión ni perfil remoto |
| Ajustes | Idioma, tema, ajustes del portapapeles, gestión de datos |
| Perfil | Información de uso local y restauración de compras; sin inicio de sesión de cuenta |

### 3.5 Desbloqueo de pago

- Compra única de no consumibles: a través de las tiendas de plataforma, o directamente para la
  compilación de máquina única.
- Se admite la restauración, incluido el uso sin conexión de una titularidad ya verificada.

### 3.6 Empaquetado

- Las compilaciones de escritorio y móviles se producen desde un proceso compartido.
- Cada plataforma se distribuye a través de su tienda nativa y, en su caso, de una descarga del vendedor.
- Los metadatos de la tienda y las páginas de políticas se preparan por plataforma.

---

## 4. Decisiones que sobrevivieron a M0

1. **Bóveda solo local.** Ningún servidor almacena la bóveda ni la clave.
2. **Modelo categoría → entrada.** Sigue siendo el almacén de entradas de inicio de sesión (cuentas); los tipos de entrada de la bóveda añadidos en 2.3.8 comparten el almacén con sus propios campos, y otros tipos de registro obtienen sus propias tiendas.
3. **Cifrado autenticado por secreto.** Sigue siendo la primitiva en cada hito posterior.
4. **Desbloqueo de tienda por única vez.** Sin cambios; solo se reforzó la máquina de estados de titularidad.
5. **Sin sistema de cuentas.** La bóveda se abre directamente, sin inicio de sesión, inicio de sesión social ni perfil remoto.
6. **Título único por categoría.** Aún lo aplica la base de datos cifrada en M3.
7. **13 idiomas.** Cada función posterior añade cadenas a todos ellos.

---

## 5. Limitaciones que obligaron a hitos posteriores

| Limitación | Cerrada por |
|------------|-----------|
| La clave de bóveda estaba protegida únicamente por el almacenamiento seguro del SO | M2: envoltura por hardware/SO con un gesto del usuario |
| Las contraseñas descifradas viven en valores de texto inmutables que no se pueden borrar | M1: búferes borrables y entrada protegida |
| El portapapeles retenía secretos copiados indefinidamente | M1 — borrado automático |
| Toda la bóveda era un documento reescrito | M3: almacén relacional cifrado |
| La copia de seguridad no cumplía la barra de confidencialidad de un archivo que sale del dispositivo | M4 — contenedor sellado |
| La transferencia no cumplía el estándar de confianza cero para una red no confiable | M4 — sesión post-cuántica autenticada |
| Sin soporte para autenticador, cartera o claves de acceso | M1, M5/M6, M7 |

Cada hito posterior elimina una debilidad concreta de M0 en lugar de añadir una función por sí misma.

---

## 6. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Shell de la aplicación | Navegación, locales, tareas de inicio, integración de escritorio |
| Interfaz de usuario de la bóveda | Lista de categorías, editor de entradas, filas de entradas, búsqueda |
| Servicio criptográfico | Acceso a la clave de bóveda y cifrado por secreto |
| Servicio de bloqueo | Verificación de PIN y estado de bloqueo |
| Puntuación de seguridad | Lee solo el almacén de cuentas |
| Servicio de compra | Compra desde la app de la plataforma y estado de titularidad |
| Localización | Catálogos de cadenas compartidos para todos los idiomas admitidos |

---

## 7. Security properties

- [x] Un usuario puede crear categorías y entradas, editarlas y moverlas entre categorías.
- [x] Las contraseñas son texto cifrado en reposo y se descifran solo al revelarse.
- [x] La app se bloquea bajo demanda y tras el periodo de inactividad configurado.
- [x] La bóveda se comporta de manera idéntica en las cuatro plataformas shipped con el mismo modelo de datos.
- [x] Una compra en la tienda desbloquea las superficies de pago y se puede restaurar.
- [x] No se requiere cuenta para el uso como invitado.
- [x] Todas las cadenas visibles para el usuario existen en los idiomas admitidos.

Las propiedades de M0 son históricas: describen lo que se envió, no un nuevo plan de pruebas.

---

## 8. Riesgos trasladados a M1

- La clave de bóveda es tan segura como el archivo de almacenamiento seguro (M2 cierra esto).
- El manejo de secretos se basa en texto inmutable (M1 cierra esto).
- Las reescrituras de documentos completos corren el riesgo de escrituras parciales y pérdida de datos (M3 cierra esto).
- La ruta de respaldo es una brecha de confidencialidad (M4 cierra esto).
- La titularidad se verifica con la tienda de la plataforma o, para la compilación de máquina única,
  contra el endpoint de titularidad del vendedor. Aceptado: no hay ningún servicio de licencias delante de la
  bóveda, así que el producto vende conveniencia en lugar de una suscripción.

---

## 9. Provenance

Derivado del comportamiento shipped de las versiones 2.0–2.1 y del historial de versiones públicas. Los identificadores de implementación se retienen según el modelo de divulgación del [índice](../documentation-set.md).
