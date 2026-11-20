# M5 — Cartera: tarjetas bancarias

| | |
|---|---|
| **Lanzamiento** | 2.4.0 |
| **Status** | Planned — diseño completo, implementación no iniciada |
| **Depende de** | M3 (almacenamiento por registro), M4 (patrón de clave de respaldo) |
| **Desbloquea** | M6 (registros cripto en la misma página) |
| **Tema** | Dividir la bóveda por tipo de registro en lugar de añadir «tipos» a las cuentas |

---

## 1. Objetivo

Dar a las tarjetas bancarias su propia sección, tipo de registro, almacén y clave de respaldo, manteniendo el almacén de cuentas solo para cuentas. Reemplazar el generador de contraseñas y los destinos de seguridad separados con una página **Valores**.

Una tarjeta no es una cuenta. Tiene número, titular, caducidad, código de seguridad y PIN; ponerlos en una fila de cuenta hace que la carga, la búsqueda, la puntuación de seguridad y la fusión de cuentas traten las no-contraseñas como contraseñas.

---

## 2. Problema

La bóveda es un mapa de categorías de entradas de inicio de sesión. Añadir tarjetas forzaría un campo «tipo» y columnas de tarjeta en cada entrada de cuenta. Se consideraron tres enfoques:

| Enfoque | Veredicto |
|----------|---------|
| **A — tipos dentro de la tienda de cuentas** | Rechazado. La carga de cuentas, la búsqueda, la puntuación de seguridad, el recuento del perfil y la fusión se vuelven conscientes de tipos; los números de tarjeta quedan junto a las contraseñas |
| **B — una lista de cartera compartida con un campo de tipo** | Rechazado. Dos esquemas comparten una lista; un descifrado de tarjeta erróneo y un descifrado cripto erróneo fallan como una sola importación; cada versión debe tolerar filas que no puede editar |
| **C — una tienda por tipo de registro** | Elegido. Cuentas, elementos de autenticador, tarjetas y registros cripto mantienen cada uno un esquema y una clave de respaldo |

C sigue el patrón que el almacén de autenticador ya estableció, por lo que es la extensión de menor riesgo.

---

## 3. Diseño

### 3.1 Navegación y arquitectura de la información

Destinos en orden:

1. **Cuenta**: la página de la bóveda actual, solo cuentas. La etiqueta cambia de Bóveda a Cuenta. Las categorías, la edición en línea, el enlace del autenticador y la búsqueda se comportan como hoy.
2. **Cartera** — nueva página. 2.4.0 muestra tarjetas bancarias.
3. **Valores**: generador de contraseñas y estado de seguridad de la cuenta en una sola página. Generador y Seguridad se eliminan como destinos.
4. **Autenticador**: el escritorio mantiene el elemento de la barra lateral; el móvil lo abre desde Valores.
5. **Transferencia**, **Ajustes**: sin cambios.
6. **Perfil**: información de cuenta y uso.

Navegación inferior del móvil: Cuenta, Cartera, Valores, Transferencia, Ajustes.

- El autenticador sigue siendo su propia tienda y no se fusiona con Valores.

### 3.2 Tienda de cuentas sin cambios

El almacén de cuentas sigue siendo un mapa de categorías de entradas de inicio de sesión: un título, la contraseña como texto cifrado, una
descripción opcional, la hora de la última actualización y una referencia de autenticador opcional.

Ningún campo de tipo. Sin número de tarjeta, código de seguridad, PIN, clave privada ni palabras de recuperación en una cuenta. Los inicios de sesión en servicios de pago siguen siendo cuentas.

El estado de seguridad y el recuento de contraseñas del perfil siguen leyendo solo el almacén de cuentas. Una tarjeta no debe cambiar la puntuación ni el total de contraseñas.

Un identificador de cuenta estable sigue fuera del alcance de esta versión.

### 3.3 Registros de tarjetas bancarias

Las tarjetas viven en su propia lista plana, sin categorías.

Un registro de tarjeta contiene su propio identificador, una etiqueta de visualización, un nombre de titular opcional, la marca, el
número de tarjeta, los últimos cuatro dígitos para mostrar, una caducidad opcional, un código de seguridad opcional, un
PIN de tarjeta opcional, notas opcionales y la hora de la última actualización.

El **número de tarjeta, el código de seguridad y el PIN de tarjeta son texto cifrado**. El identificador, la etiqueta, el nombre
del titular, la marca, los últimos cuatro dígitos, la caducidad, las notas y las marcas de tiempo son metadatos confidenciales. El valor
almacenado de los últimos cuatro se deriva al guardar y nunca contiene el número completo.

Validación:

- Número de tarjeta: solo dígitos, acotado en longitud. Un fallo de suma de comprobación es una advertencia, no un bloqueo.
- Código de seguridad y PIN de tarjeta, cuando están presentes: cadenas de dígitos cortas, acotadas en longitud.
- El valor de los últimos cuatro almacenado se recalcula cada vez que se guarda o se recifra el número. No se confía en un valor restaurado que no concuerde con el número descifrado.

La fila de la lista muestra la etiqueta, la marca, el número enmascarado y la caducidad. El número completo, el código de seguridad y el PIN permanecen ocultos hasta que se revelan. La copia pasa por el servicio de portapapeles: el número como acción principal, el código de seguridad solo cuando existe.

No hay enlace de autenticador en una tarjeta. Sin escaneo de tarjetas, búsqueda de emisores ni tokenización de red. Etiqueta sugerida cuando está vacía: marca más los últimos cuatro.

### 3.4 Cifrado

Reutiliza la clave de bóveda y el mismo servicio de cifrado autenticado que las contraseñas y los secretos del autenticador:

- Tarjeta: número, código de seguridad, PIN.
- Cuenta: solo contraseña, sin cambios.

Reglas:

- La clave del almacén permanece en la capa de clave de hardware o del SO.
- Descifrar solo para revelar, editar, copiar o recifrar al restaurar.
- Borrar los bytes descifrados después de su uso.
- Nunca registrar un número de tarjeta, código de seguridad o PIN.
- Al restaurar, descifrar cada secreto presente con la clave del contenedor y recifrarlo con la clave local. Un secreto fallido falla en esa lista; nunca se escribe una lista de tarjetas parcial.
- Al cargar, no reemplazar un secreto fallido con un valor vacío; dejarlo y mostrarlo como ilegible.
- Los secretos opcionales vacíos se omiten y no se almacenan como texto cifrado vacío.

### 3.5 Copia de seguridad y transferencia

- La carga útil de respaldo mantiene el documento de cuenta y la lista de autenticador, y puede añadir una lista de tarjetas.
- Se omite una lista de tarjetas vacía.
- Orden de restauración: cuentas, luego elementos de autenticador, luego tarjetas.
- La fusión coincide solo por identificador: el mismo identificador conserva la hora de actualización más reciente; un identificador desconocido se añade; las tarjetas nunca coinciden por etiqueta; los campos desconocidos de una tarjeta se conservan.
- Una versión anterior que importa un archivo más nuevo fusiona cuentas y elementos de autenticador e ignora la lista de tarjetas. Las tarjetas se sincronizan solo entre versiones que las conocen, por lo que se recomienda a los usuarios actualizar cada dispositivo emparejado antes de depender de los elementos de Cartera.
- Una lista de registros desconocida nunca se incorpora a los datos de cuenta.

### 3.6 Página de cartera

Sigue la página del autenticador, no la fila de cuenta en línea:

- Título de cabecera Cartera.
- Añadir abre un editor de tarjetas en blanco.
- Lista, detalle y editor de un registro.
- La búsqueda filtra por etiqueta, nombre del titular, marca, últimos cuatro y caducidad; **no** descifra el número.
- Eliminar elimina solo la tarjeta; no toca cuentas ni registros de autenticador.

### 3.7 Página de valores

Un destino, dos bloques en un desplazamiento (o dos segmentos si un teléfono es demasiado corto):

1. **Generador** — el generador de contraseñas actual; mantiene el enlace del autenticador móvil.
2. **Seguridad** — el informe de salud actual (puntuación, débil, reutilizada, antigua); sigue leyendo únicamente el almacén de cuentas; profundizar en un problema abre esa entrada de cuenta.

Generador y Seguridad ya no existen como destinos; ambos aparecen solo dentro de Valores. El
autenticador mantiene su propia ruta, por lo que ninguna página muestra uno sin el otro.

La búsqueda rápida de cuentas sigue siendo solo para cuentas. Las tarjetas se copian desde Cartera.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Tienda de tarjetas separada | Un esquema, un dominio de error, fusión independiente y clave de respaldo |
| La tienda de cuentas sigue siendo solo para cuentas | La puntuación, la búsqueda y la fusión de seguridad mantienen su significado actual |
| Visualización enmascarada, revelación a demanda | Una lista de tarjetas en pantalla es el principal riesgo de espionaje de hombro |
| Solo los últimos cuatro dígitos en la lista | Suficiente para reconocer una tarjeta sin exponer el número |
| El error de suma de comprobación es una advertencia | Un número válido pero inusual no debe quedar imposible de guardar |
| Conservar campos desconocidos en un registro | El campo de un cliente más nuevo no debe ser eliminado por un guardado anterior |

Rechazado: un campo tipo en cuentas, una lista de cartera compartida, almacenar un número de tarjeta en texto plano y el escaneo de tarjetas o la tokenización de red en esta versión.

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros de tarjetas | Campos, validación, derivación de los últimos cuatro, preservación de campos desconocidos |
| Tienda de tarjetas | Cargar, guardar, exportar, recifrar al restaurar, fusionar por identificador |
| Integración de respaldo | Lista de tarjetas opcional en la carga útil, orden de restauración |
| Navegación de la app | Destinos Cuenta / Cartera / Valores y mapeo de índices |
| Interfaz de usuario de cartera | Listar, detallar, editar, revelar y copiar |
| Interfaz de usuario de valores | Aloja el generador y el informe de seguridad |
| Localización | Nuevas cadenas en todos los idiomas admitidos |

---

## 6. Security properties

- [ ] El destino de cuenta tiene la etiqueta Cuenta y solo edita registros de cuenta.
- [ ] Generador y Seguridad son un destino de Valores; el autenticador sigue siendo accesible.
- [ ] Las tarjetas viven en su propio conjunto de registros, no en la tienda de cuentas.
- [ ] El número, el código de seguridad y el PIN son texto cifrado; las listas muestran solo los últimos cuatro dígitos.
- [ ] La copia de seguridad y la transferencia llevan la lista de tarjetas y recifran los secretos de tarjeta.
- [ ] El comportamiento de fusión de cuentas no cambia; la puntuación de seguridad y el recuento de contraseñas ignoran las tarjetas.
- [ ] Una versión anterior a Cartera aún puede importar cuentas y elementos de autenticador desde un archivo que también contiene tarjetas.
- [ ] Eliminar una tarjeta no afecta a las cuentas ni a los registros de autenticador.
- [ ] La búsqueda nunca descifra un número de tarjeta.
- [ ] Una versión anterior ignora la lista de tarjetas sin reescribirla.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Los metadatos de la tarjeta (etiqueta, titular, últimos cuatro, caducidad) son texto plano en reposo | Aceptado, mismo modelo que los títulos de entrada; los secretos están cifrados |
| Un error de restauración podría eliminar campos futuros desconocidos | Preservar campos desconocidos; nunca reconstruir la lista a partir de un modelo parcial |
| Los clientes antiguos ignoran silenciosamente la lista de tarjetas | Nota de versión: actualice todos los dispositivos emparejados antes de confiar en Cartera |
| Reutilización del índice de navegación tras eliminar Generador/Seguridad | Mapear o restablecer el índice almacenado |
| Aún no hay un identificador de cuenta estable | Las tarjetas usan su propio identificador y no dependen de la identidad de la cuenta |

---

## 8. Provenance

Resume el alcance de 2.4.0 según lo previsto. Las claves de almacenamiento, las ubicaciones de origen y los identificadores internos se retienen según el modelo de divulgación del [índice](../documentation-set.md).
