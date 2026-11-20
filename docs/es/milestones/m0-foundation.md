# M0 — Base y cubierta del producto

| | |
|---|---|
| **Lanzamientos** | 2,0 – 2,1 |
| **Status** | Shipped |
| **Depende de** | — |
| **Desbloquea** | M1, M2, M3 |
| **Tema** | Un administrador de contraseñas multiplataforma local con un desbloqueo de tienda único |

---

## 1. Objetivo

Incluye un administrador de contraseñas utilizable en Windows, macOS, iOS y Android donde la bóveda es local, los secretos están cifrados en reposo y el desbloqueo pago es una compra única en la tienda en lugar de una suscripción o una cuenta.

M0 es la línea de base que endurecen los hitos de seguridad posteriores. Varios de sus atajos son la razón por la que existen M1-M4.

---

## 2. Problema

El producto necesitaba un shell funcional antes de poder justificar una arquitectura de seguridad:

- Cuatro plataformas con diferentes reglas de ventana, bandeja, embalaje y tienda.
- Una bóveda utilizable sin una cuenta, con inicio de sesión social opcional.
- Un desbloqueo pago que funciona sin conexión y sobrevive a la reinstalación sin un servidor de licencias.
- Un modelo de datos lo suficientemente sencillo de enviar: categorías de entradas de inicio de sesión.

---

## 3. Diseño

### 3.1 Shell de la aplicación

- Una base de código de Flutter con un shell de navegación compartido.
- El escritorio se cierra en la bandeja del sistema en lugar de salir, con un menú de bandeja (mostrar, búsqueda rápida, iniciar al inicio, salir) y una tecla de acceso rápido global de búsqueda rápida que abre una ventana de búsqueda compacta.
- Inicio opcional al iniciar sesión en el sistema operativo.
- El móvil utiliza navegación inferior; El escritorio usa una barra lateral con los mismos destinos.
- IU localizada; el producto se envía en 13 idiomas.

### 3.2 Modelo de datos de la bóveda

Un mapa del nombre de la categoría a una lista ordenada de entradas persistió como un solo documento.

Una entrada tiene un título, su contraseña, una nota opcional y la hora de la última actualización. solo la contraseña
es texto cifrado; el título y la nota se almacenan como metadatos confidenciales. Un título es único.
dentro de su categoría, y su longitud está acotada.

- El orden de las categorías es el orden de las claves del mapa; las entradas son las más recientes, las primeras según la hora de actualización.
- Primero instale semillas en dos categorías de muestra.

### 3.3 Criptografía y almacenamiento de claves

- Se genera una clave de bóveda de 32 bytes en el primer uso.
- Cada contraseña está encriptada y autenticada con un nonce aleatorio.
- La clave de la bóveda estaba protegida por un almacenamiento seguro de la plataforma; Envoltura de hardware y presencia por uso.
  Llegar a M2.

### 3.4 Conjunto de funciones

| Área | Comportamiento |
|------|-----------|
| Bóveda | Categorías, agregar/editar/eliminar, moverse entre categorías, títulos únicos |
| Generador | Longitud ajustable y juegos de caracteres, indicador de fuerza, copia |
| Seguridad | Puntuación más lista de contraseñas débiles/reutilizadas/antiguas, profundizar en la entrada |
| Buscar | Coincidencia de varios términos con frases entre comillas |
| Copia de seguridad | Exportación JSON y fusión por hora de actualización |
| Bloquear | Pantalla de bloqueo con PIN, biometría opcional, bloqueo automático, bloqueo manual |
| Cuentas | Correo electrónico, Google, Apple, modo invitado |
| Configuración | Idioma, tema, comportamiento del portapapeles, gestión de datos |
| Perfil | Información de cuenta y uso |

### 3.5 Desbloqueo pagado

- Compra única de no consumibles a través de las tiendas de la plataforma.
- Se admite la restauración, incluido el uso sin conexión de un derecho ya verificado.

### 3.6 Embalaje

- Las compilaciones de escritorio y móviles se producen a partir de un proceso compartido.
- Cada plataforma se distribuye a través de su tienda nativa y, en su caso, de una descarga de proveedor.
- Los metadatos de la tienda y las páginas de políticas se preparan por plataforma.

---

## 4. Decisiones que sobrevivieron a M0

1. **Bóveda solo local.** Ningún servidor almacena la bóveda ni la clave.
2. **Categoría → modelo de entrada.** Sigue siendo la tienda de cuentas en M5; otros tipos de discos obtienen sus propias tiendas.
3. **Cifrado autenticado por secreto.** Sigue siendo el primitivo en cada hito posterior.
4. **Desbloqueo de tienda por única vez.** Sin cambios; sólo se reforzó la máquina de estados de derechos.
5. **Uso sin cuenta.** El modo invitado sigue siendo una opción de primera clase.
6. **Título único por categoría.** Aún lo aplica la base de datos cifrada en M3.
7. **13 idiomas.** Cada característica posterior agrega cadenas a todos ellos.

---

## 5. Limitaciones que obligaron a alcanzar hitos posteriores

| Limitación | Cerrado por |
|------------|-----------|
| La clave de la bóveda estaba protegida únicamente por el almacenamiento seguro del sistema operativo | M2: ajuste de hardware/sistema operativo con un gesto del usuario |
| Las contraseñas descifradas viven en valores de texto inmutables que no se pueden borrar | M1: buffers borrables y entrada protegida |
| Portapapeles mantuvo secretos copiados indefinidamente | M1 — borrado automático |
| Toda la bóveda era un documento reescrito | M3: almacén relacional cifrado |
| La copia de seguridad no cumplió con la barra de confidencialidad de un archivo que sale del dispositivo | M4 — contenedor sellado || La transferencia no cumplió con el estándar de confianza cero para una red que no es de confianza | M4 — sesión post-cuántica autenticada |
| No hay soporte para autenticador, billetera o clave de acceso | M1, M5/M6, M7 |

Cada hito posterior elimina una debilidad concreta de M0 en lugar de agregar una característica por sí misma.

---

## 6. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Shell de la aplicación | Navegación, configuración regional, tareas de inicio, integración de escritorio |
| Interfaz de usuario de la bóveda | Lista de categorías, editor de entradas, filas de entradas, búsqueda |
| Servicio criptográfico | Acceso a claves de bóveda y cifrado por secreto |
| Servicio de cerradura | Verificación de PIN y estado de bloqueo |
| Puntuación de seguridad | Lee sólo el almacén de cuentas |
| Compra de servicios | Compra desde la aplicación de la plataforma y estado de los derechos |
| Localización | Catálogos de cadenas compartidos para todos los idiomas admitidos |

---

## 7. Security properties

- [x] Un usuario puede crear categorías y entradas, editarlas y moverlas entre categorías.
- [x] Las contraseñas son texto cifrado en reposo y se descifran solo al revelarse.
- [x] La aplicación se bloquea bajo demanda y después del período de inactividad configurado.
- [x] La bóveda se comporta de manera idéntica en las cuatro plataformas enviadas con el mismo modelo de datos.
- [x] Una compra en la tienda desbloquea las superficies pagas y se puede restaurar.
- [x] No se requiere cuenta para uso de invitados.
- [x] Todas las cadenas visibles para el usuario existen en los idiomas admitidos.

Las propiedades de M0 son históricas: describen lo que se envió, no un nuevo plan de prueba.

---

## 8. Riesgos trasladados a M1

- La clave de la bóveda es tan segura como el archivo de almacenamiento seguro (M2 cierra esto).
- El manejo secreto se basa en texto inmutable (M1 cierra esto).
- Las reescrituras de documentos completos corren el riesgo de escrituras parciales y pérdida de datos (M3 cierra esto).
- La ruta de respaldo es una brecha de confidencialidad (M4 cierra esto).
- El derecho se verifica con la tienda de la plataforma. Aceptado: no hay servidor, por lo que no hay
  aplicación de licencias del lado del servidor; el producto vende conveniencia en lugar de una suscripción.

---

## 9. Provenance

Derivado del comportamiento enviado de las versiones 2.0–2.1 y del historial de versiones públicas. Los identificadores de implementación se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
