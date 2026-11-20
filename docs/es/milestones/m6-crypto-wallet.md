# M6 — Monedero: criptomoneda

| | |
|---|---|
| **Lanzamiento** | 2.5.0 |
| **Status** | Planned — forma de registro fijada en el diseño 2.4.0 para que no se vuelva a abrir |
| **Depende de** | M5 (página de billetera, patrón de tienda por registro) |
| **Desbloquea** | — |
| **Tema** | Almacene copias de seguridad criptográficas sin convertirse en una billetera criptográfica |

---

## 1. Objetivo

Permita que un usuario guarde el material de recuperación de una billetera criptográfica en la misma bóveda local, como un tipo de registro propio:

- Registros conscientes de la red (Bitcoin, Ethereum, cadena BNB, Tron, Solana, XRP, Litecoin, Dogecoin, otros).
- Campos públicos (correo electrónico, dirección, nota, ruta de derivación) legibles sin un paso de revelación.
- Campos secretos (palabras de recuperación, frase de contraseña adicional, clave privada, clave pública extendida) cifrados con la clave de la bóveda.
- Sin interacción en cadena: sin saldo, envío, recepción, llamadas de red, generación de claves o derivación de direcciones.

El propósito es el almacenamiento seguro y la recuperación legible, no reemplazar una aplicación de billetera.

---

## 2. Problema

El material de recuperación criptográfica no se ajusta ni a una cuenta ni a una tarjeta bancaria:

- Una frase de recuperación o clave privada no es una contraseña y el registro no tiene nombre de usuario ni URL.
- Las billeteras abarcan varias redes con diferentes formas de respaldo.
- La información pública debe ser legible, mientras que el material de recuperación nunca debe mostrarse por defecto.
- Colocar estos campos en el almacén de cuentas haría que todas las rutas de la cuenta tuvieran en cuenta la red y se correría el riesgo de exponer una frase inicial a través de la búsqueda o copia de seguridad de la cuenta.

M5 rechazó una lista de billetera compartida con un campo de tipo por la misma razón por la que se rechazaron las tarjetas: dos esquemas en una lista fallan juntos y obligan a cada versión a tolerar filas que no puede editar.

---

## 3. Diseño

### 3.1 Tipo de registro

| Artículo | Valor |
|------|-------|
| Almacenamiento | Su propia lista de registros plana, del mismo estilo que los artículos y tarjetas autenticadores |
| Clave de respaldo | Su propia lista opcional en la carga útil de respaldo |
| Fusionar | Volver a cifrar por identificador, después de las tarjetas |
| Compatibilidad | Una compilación 2.4.0 ignora la lista de criptomonedas; una compilación 2.5.0 lo fusiona; se omite una lista vacía |

### 3.2 Campos

Un registro criptográfico contiene su propio identificador, la red, un nombre de activo opcional, una etiqueta de visualización, un
correo electrónico opcional, la dirección pública, una nota opcional o etiqueta de destino, una derivación opcional
ruta y hora de la última actualización, además de hasta cuatro campos secretos.

Las **palabras de recuperación, la frase de contraseña adicional, la clave privada y la clave pública extendida son texto cifrado**. cada
El otro campo son metadatos confidenciales. Al menos una de las palabras de recuperación, clave privada o extendida
Se requiere clave pública.

El correo electrónico, la dirección, la nota y la ruta de derivación se muestran sin un paso de revelación. Palabras de recuperación, extra
la frase de contraseña, la clave privada y la clave pública extendida están enmascaradas hasta que se revelan.

### 3.3 Redes

| Red | Material de respaldo típico |
|---------|----------------|
| Bitcoin | dirección, lista de palabras, frase de contraseña opcional, clave privada, clave pública extendida, ruta de derivación |
| Etereum | dirección, lista de palabras, frase de contraseña opcional, clave privada o exportación de almacén de claves; nombre del activo opcional |
| Cadena BNB | dirección, lista de palabras, clave privada, nota opcional; nombre del activo opcional |
| Trón | dirección, lista de palabras o clave privada; nombre del activo opcional |
| solana | dirección base58, lista de palabras o clave privada |
| XRP | dirección más etiqueta de destino |
| Litecoin | Copia de seguridad en forma de Bitcoin |
| Dogecoin | dirección, lista de palabras o clave privada |
| Otro | nombre proporcionado por el usuario, con los campos que el usuario proporciona |

Campos comunes para cada red: red, etiqueta, correo electrónico, dirección, palabras de recuperación, clave privada.

Si un registro restaurado tiene un campo que el editor normalmente oculta, muestre el campo de todos modos para que el valor no quede atrapado.

La forma de la dirección es una **advertencia sin bloqueo**; El ahorro nunca se rechaza. Cada red admitida tiene una sugerencia de forma clara (prefijo o familia de longitud) y "otra" no tiene marca.

La entrada BNB significa una billetera en cadena BNB, no un inicio de sesión de intercambio, una clave API o un secreto API. Las credenciales de intercambio permanecen en cuentas.

### 3.4 Cifrado

- Reutilice la clave de la bóveda y el mismo servicio de cifrado autenticado como contraseñas, secretos de autenticación y tarjetas para los cuatro campos secretos.
- Descifrar sólo para revelar, editar, copiar o volver a cifrar al restaurar.
- Borrar bytes descifrados después de su uso.
- Nunca registre palabras de recuperación, la frase de contraseña adicional, una clave privada o una clave pública extendida.
- Al restaurar, vuelva a cifrar cada secreto presente con la clave local. Un secreto fallido falla en esa lista; nunca escriba una lista criptográfica parcial.
- Al cargar, no reemplace un secreto fallido con un valor vacío; mostrarlo como ilegible.- Los secretos opcionales vacíos se omiten y no se almacenan como texto cifrado vacío.

### 3.5 Interfaz de usuario de billetera

La página Wallet gana **Tarjetas bancarias | Control cripto**. El cambio no cambia la otra tienda.

- La adición de un registro criptográfico comienza con un selector de red; el editor luego muestra los campos para esa red.
- Fila de lista: nombre de la red, etiqueta, correo electrónico, dirección truncada y nota cuando se configura.
- Red de filtros de búsqueda, nombre de activo, etiqueta, correo electrónico, dirección y nota únicamente; no descifra un secreto.
- Copiar dirección y nota de la fila; copie los campos secretos solo desde el editor revelado, a través del servicio del portapapeles.
- Etiqueta sugerida cuando está vacía: nombre de la red más dirección truncada.
- Al eliminar un registro criptográfico, solo se elimina; no toca tarjetas, cuentas ni registros de autenticación.

### 3.6 Comportamiento de fusión

- Mismo identificador: gana la hora actualizada más reciente.
- Identificador desconocido: anexar.
- Nunca coincidir por etiqueta o dirección.
- Preservar los campos desconocidos en un registro para que un campo más nuevo no sea eliminado por un guardado anterior.
- Restaurar orden: cuentas, elementos de autenticación, tarjetas, registros criptográficos.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Tienda criptográfica separada | Un esquema, un dominio de error, combinación independiente y clave de respaldo |
| Separado de la tienda de tarjetas | Diferente sensibilidad y diferente flujo de edición |
| La red es un valor almacenado, no una etiqueta de texto libre | Bitcoin, Ethereum y BNB deben ser tipos reales que la interfaz de usuario represente correctamente |
| Campos públicos en texto plano, secretos cifrados | La dirección y la nota deben ser legibles; el material de recuperación no debe ser |
| Sólo almacenamiento | Las características de la cadena agregarían llamadas de red, derivación de direcciones y una superficie de ataque mucho mayor |
| Ruta de derivación y clave pública extendida almacenada como texto | El usuario pega una copia de seguridad; la aplicación no calcula ni valida una billetera |
| La falta de coincidencia de direcciones es una advertencia | No se debe bloquear una dirección válida pero inusual |

Rechazados: tipos de cuentas, una lista de billetera compartida, generación de semillas, visualización de saldo, envío y recepción, códigos QR de pago, búsquedas de servicios de nombres, RPC de red, validación de listas de palabras y cálculo de una dirección a partir del material almacenado.

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros criptográficos | Campos, metadatos de red, advertencias de validación |
| Tienda de criptomonedas | Cargar, guardar, exportar, volver a cifrar al restaurar, fusionar por identificador |
| Integración de respaldo | Lista criptográfica opcional después de las tarjetas |
| Interfaz de usuario de billetera | Tarjetas bancarias / Conmutador criptográfico, selector de red, editor, revelar y copiar |
| Localización | Nombres de redes y etiquetas de campos en todos los idiomas admitidos |

---

## 6. Security properties

- [] Los registros criptográficos viven en su propio conjunto de registros, no en la lista de tarjetas ni en el almacén de cuentas.
- [] Los registros de Bitcoin, Ethereum y BNB se guardan con la red configurada y muestran esa red.
- [] Las palabras de recuperación, la frase de contraseña adicional, la clave privada y la clave pública extendida son texto cifrado en reposo.
- [] El correo electrónico, la dirección, la nota y la ruta de derivación se muestran como texto sin formato.
- [] Se requiere al menos una de las palabras de recuperación, clave privada o clave pública extendida.
- [] La aplicación no genera claves, deriva direcciones ni muestra un saldo.
- [] La copia de seguridad y la transferencia llevan la lista de cifrado y vuelven a cifrar esos secretos.
- [] Una compilación anterior a Wallet ignora la lista de criptomonedas sin corromper sus propios registros.
- [] La eliminación de un registro criptográfico no afecta a tarjetas, cuentas ni registros de autenticación.
- [] La búsqueda nunca descifra un campo secreto.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Una frase de recuperación o clave privada es el secreto de mayor valor de la aplicación | Cifrar en reposo, enmascarar de forma predeterminada, revelar bajo demanda, nunca registrar, borrar buffers |
| Los secretos restaurados pueden ser texto cifrado bajo otra clave de dispositivo | Vuelva a cifrar al restaurar; fallar en toda la lista en lugar de escribir una parcial |
| Los usuarios pueden esperar la funcionalidad de billetera | La copia de la interfaz de usuario indica solo almacenamiento; sin controles de saldo, envío o recepción |
| Una ruta de derivación puede confundirse con una ruta validada | Etiquételo como texto proporcionado por el usuario; nunca derivar una dirección |
| Aún no hay un identificador de cuenta estable | Los registros criptográficos utilizan su propio identificador y no dependen de la identidad de la cuenta |

---

## 8. Provenance

Resume el alcance de 2.5.0 según lo previsto. Las claves de almacenamiento y las ubicaciones de origen se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
