# M6 — Cartera: criptomonedas

| | |
|---|---|
| **Lanzamiento** | 2.5.0 |
| **Status** | Planned — forma de registro fijada en el diseño de Cartera para no volver a abrirla |
| **Depende de** | M5 (página de cartera, patrón de tienda por registro) |
| **Desbloquea** | — |
| **Tema** | Almacenar copias de seguridad cripto sin convertirse en una cartera cripto |

---

## 1. Objetivo

Permitir que un usuario guarde el material de recuperación de una cartera cripto en la misma bóveda local, como un tipo de registro propio:

- Registros conscientes de la red (Bitcoin, Ethereum, BNB Chain, Tron, Solana, XRP, Litecoin, Dogecoin, otros).
- Campos públicos (correo electrónico, dirección, nota, ruta de derivación) legibles sin un paso de revelación.
- Campos secretos (palabras de recuperación, frase de contraseña adicional, clave privada, clave pública extendida) cifrados con la clave de bóveda.
- Sin interacción en cadena: sin saldo, envío, recepción, llamadas de red, generación de claves ni derivación de direcciones.

El propósito es el almacenamiento seguro y la recuperación legible, no reemplazar una app de cartera.

---

## 2. Problema

El material de recuperación cripto no encaja ni en una cuenta ni en una tarjeta bancaria:

- Una frase de recuperación o clave privada no es una contraseña y el registro no tiene nombre de usuario ni URL.
- Las carteras abarcan varias redes con distintas formas de respaldo.
- La información pública debe ser legible, mientras que el material de recuperación nunca debe mostrarse por defecto.
- Poner estos campos en el almacén de cuentas haría que todas las rutas de cuenta fueran conscientes de la red y arriesgaría exponer una frase semilla a través de la búsqueda o la copia de seguridad de cuentas.

M5 rechazó una lista de cartera compartida con un campo de tipo por la misma razón que se rechazaron las tarjetas: dos esquemas en una lista fallan juntos y obligan a cada versión a tolerar filas que no puede editar.

---

## 3. Diseño

### 3.1 Tipo de registro

| Elemento | Valor |
|------|-------|
| Almacenamiento | Su propia lista plana de registros, del mismo estilo que los elementos de autenticador y las tarjetas |
| Clave de respaldo | Su propia lista opcional en la carga útil de respaldo |
| Fusión | Recifrar por identificador, después de las tarjetas |
| Compatibilidad | Una compilación anterior a 2.5.0 ignora la lista cripto; una compilación 2.5.0 la fusiona; se omite una lista vacía |

### 3.2 Campos

Un registro cripto contiene su propio identificador, la red, un nombre de activo opcional, una etiqueta de visualización, un
correo electrónico opcional, la dirección pública, una nota opcional o etiqueta de destino, una ruta de derivación opcional
y la hora de la última actualización, además de hasta cuatro campos secretos.

Las **palabras de recuperación, la frase de contraseña adicional, la clave privada y la clave pública extendida son texto cifrado**. Cada
otro campo son metadatos confidenciales. Se requiere al menos uno de: palabras de recuperación, clave privada o
clave pública extendida.

El correo electrónico, la dirección, la nota y la ruta de derivación se muestran sin un paso de revelación. Las palabras de recuperación, la
frase de contraseña adicional, la clave privada y la clave pública extendida están enmascaradas hasta que se revelan.

### 3.3 Redes

| Red | Material de respaldo típico |
|---------|----------------|
| Bitcoin | dirección, lista de palabras, frase de contraseña opcional, clave privada, clave pública extendida, ruta de derivación |
| Ethereum | dirección, lista de palabras, frase de contraseña opcional, clave privada o exportación de almacén de claves; nombre de activo opcional |
| BNB Chain | dirección, lista de palabras, clave privada, nota opcional; nombre de activo opcional |
| Tron | dirección, lista de palabras o clave privada; nombre de activo opcional |
| Solana | dirección base58, lista de palabras o clave privada |
| XRP | dirección más etiqueta de destino |
| Litecoin | Copia de seguridad en forma de Bitcoin |
| Dogecoin | dirección, lista de palabras o clave privada |
| Otro | nombre proporcionado por el usuario, con los campos que este proporcione |

Campos comunes a cada red: red, etiqueta, correo electrónico, dirección, palabras de recuperación, clave privada.

Si un registro restaurado tiene un campo que el editor normalmente oculta, mostrar el campo de todos modos para que el valor no quede atrapado.

La forma de la dirección es una **advertencia sin bloqueo**; el guardado nunca se rechaza. Cada red admitida tiene una sugerencia de forma clara (prefijo o familia de longitud) y «otro» no tiene marca.

La entrada BNB significa una cartera en BNB Chain, no un inicio de sesión de exchange, una clave API ni un secreto API. Las credenciales de exchange permanecen en cuentas.

### 3.4 Cifrado

- Reutiliza la clave de bóveda y el mismo servicio de cifrado autenticado que las contraseñas, los secretos de autenticador y las tarjetas para los cuatro campos secretos.
- Descifrar solo para revelar, editar, copiar o recifrar al restaurar.
- Borrar los bytes descifrados después de su uso.
- Nunca registrar palabras de recuperación, la frase de contraseña adicional, una clave privada ni una clave pública extendida.
- Al restaurar, recifrar cada secreto presente con la clave local. Un secreto fallido falla en esa lista; nunca se escribe una lista cripto parcial.
- Al cargar, no reemplazar un secreto fallido con un valor vacío; mostrarlo como ilegible.
- Los secretos opcionales vacíos se omiten y no se almacenan como texto cifrado vacío.

### 3.5 Interfaz de usuario de cartera

La página Cartera gana **Tarjetas bancarias | Cripto**. El cambio no altera la otra tienda.

- Añadir un registro cripto comienza con un selector de red; el editor muestra luego los campos de esa red.
- Fila de lista: nombre de la red, etiqueta, correo electrónico, dirección truncada y nota cuando esté configurada.
- La búsqueda filtra por red, nombre de activo, etiqueta, correo electrónico, dirección y nota únicamente; no descifra un secreto.
- Copiar dirección y nota desde la fila; copiar los campos secretos solo desde el editor revelado, a través del servicio de portapapeles.
- Etiqueta sugerida cuando está vacía: nombre de la red más dirección truncada.
- Eliminar un registro cripto elimina solo ese registro; no toca tarjetas, cuentas ni registros de autenticador.

### 3.6 Comportamiento de fusión

- Mismo identificador: gana la hora de actualización más reciente.
- Identificador desconocido: añadir.
- Nunca coincidir por etiqueta o dirección.
- Preservar los campos desconocidos en un registro para que un campo más nuevo no sea eliminado por un guardado anterior.
- Orden de restauración: cuentas, elementos de autenticador, tarjetas, registros cripto.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Tienda cripto separada | Un esquema, un dominio de error, fusión independiente y clave de respaldo |
| Separada de la tienda de tarjetas | Distinta sensibilidad y distinto flujo de edición |
| La red es un valor almacenado, no una etiqueta de texto libre | Bitcoin, Ethereum y BNB deben ser tipos reales que la interfaz represente correctamente |
| Campos públicos en texto plano, secretos cifrados | La dirección y la nota deben ser legibles; el material de recuperación no debe |
| Solo almacenamiento | Las funciones en cadena añadirían llamadas de red, derivación de direcciones y una superficie de ataque mucho mayor |
| Ruta de derivación y clave pública extendida almacenadas como texto | El usuario pega una copia de seguridad; la app no calcula ni valida una cartera |
| La falta de coincidencia de dirección es una advertencia | No se debe bloquear una dirección válida pero inusual |

Rechazados: tipos de cuenta, una lista de cartera compartida, generación de semillas, visualización de saldo, envío y recepción, códigos QR de pago, búsquedas de servicios de nombres, RPC de red, validación de listas de palabras y cálculo de una dirección a partir del material almacenado.

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros cripto | Campos, metadatos de red, advertencias de validación |
| Tienda cripto | Cargar, guardar, exportar, recifrar al restaurar, fusionar por identificador |
| Integración de respaldo | Lista cripto opcional después de las tarjetas |
| Interfaz de usuario de cartera | Conmutador Tarjetas bancarias / Cripto, selector de red, editor, revelar y copiar |
| Localización | Nombres de redes y etiquetas de campos en todos los idiomas admitidos |

---

## 6. Security properties

- [ ] Los registros cripto viven en su propio conjunto de registros, no en la lista de tarjetas ni en el almacén de cuentas.
- [ ] Los registros de Bitcoin, Ethereum y BNB se guardan con la red configurada y muestran esa red.
- [ ] Las palabras de recuperación, la frase de contraseña adicional, la clave privada y la clave pública extendida son texto cifrado en reposo.
- [ ] El correo electrónico, la dirección, la nota y la ruta de derivación se muestran como texto plano.
- [ ] Se requiere al menos uno de: palabras de recuperación, clave privada o clave pública extendida.
- [ ] La app no genera claves, no deriva direcciones ni muestra un saldo.
- [ ] La copia de seguridad y la transferencia llevan la lista cripto y recifran esos secretos.
- [ ] Una compilación anterior a Cartera ignora la lista cripto sin corromper sus propios registros.
- [ ] Eliminar un registro cripto no afecta a tarjetas, cuentas ni registros de autenticador.
- [ ] La búsqueda nunca descifra un campo secreto.

---

## 7. Riesgos y partidas abiertas

| Riesgo | Mitigación |
|------|------------|
| Una frase de recuperación o clave privada es el secreto de mayor valor de la app | Cifrar en reposo, enmascarar por defecto, revelar bajo demanda, nunca registrar, borrar búferes |
| Los secretos restaurados pueden ser texto cifrado bajo otra clave de dispositivo | Recifrar al restaurar; fallar en toda la lista en lugar de escribir una parcial |
| Los usuarios pueden esperar funcionalidad de cartera | El texto de la interfaz indica solo almacenamiento; sin controles de saldo, envío o recepción |
| Una ruta de derivación puede confundirse con una ruta validada | Etiquetarla como texto proporcionado por el usuario; nunca derivar una dirección |
| Aún no hay un identificador de cuenta estable | Los registros cripto usan su propio identificador y no dependen de la identidad de la cuenta |

---

## 8. Provenance

Resume el alcance de 2.5.0 según lo previsto, junto con las tarjetas bancarias en la misma versión de Cartera. Las claves de almacenamiento y las ubicaciones de origen se retienen según el modelo de divulgación del [índice](../documentation-set.md).
