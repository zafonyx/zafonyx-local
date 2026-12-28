# M1 — Bóveda segura para secretos

| | |
|---|---|
| **Lanzamientos** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Depende de** | M0 |
| **Desbloquea** | M2, M3 |
| **Tema** | Dejar de tratar los secretos en texto plano como texto inmutable; añadir el autenticador incorporado |

---

## 1. Objetivo

Hacer defendible el manejo de secretos de la app antes de añadir la custodia de claves de hardware:

- Una contraseña o PIN descifrado vive en un búfer de bytes borrable, no en un valor de texto inmutable.
- Los secretos copiados no permanecen en el portapapeles indefinidamente.
- Las semillas de autenticación obtienen la misma protección que las contraseñas y se pueden vincular a una entrada de cuenta.
- El producto recibe un nombre seguro para enviar.

M1 no cambia el lugar donde reside la clave de bóveda; eso es M2.

---

## 2. Problema

M0 contenía contraseñas descifradas en valores de texto inmutables. El texto inmutable no se puede poner a cero, por lo que una contraseña podía sobrevivir en memoria hasta la recolección de basura, y luego en un volcado de memoria. Tres lagunas concretas:

1. La entrada secreta fluía a través de widgets de edición de texto comunes.
2. Los secretos copiados permanecían en el portapapeles indefinidamente.
3. La bóveda tenía contraseñas pero no admitía códigos de verificación, por lo que los usuarios mantenían una segunda app de autenticación.

---

## 3. Diseño

### 3.1 Autenticador incorporado

**Modelo de registro** (nivel de producto):

Un registro de autenticador contiene un identificador único, una etiqueta y un emisor para su visualización, el secreto como
texto cifrado bajo la misma protección que una contraseña, el algoritmo, el recuento de dígitos y el periodo para que
los códigos importados sigan coincidiendo con su fuente, una referencia opcional a una entrada de cuenta vinculada y una
hora de la última actualización.

- Los secretos nuevos usan por defecto los parámetros estándar de código de un solo uso.
- Las cuentas importadas mantienen su propio algoritmo, recuento de dígitos y periodo para que los códigos generados coincidan con la
  app de la que proceden.
- Los registros de autenticador viven en su propia tienda; una entrada de cuenta mantiene solo una referencia no secreta.
- El vínculo es bidireccional: vincular, desvincular, renombrar y mover mantiene ambas partes consistentes. Las referencias obsoletas se borran al cargar.

**Superficie de importación:**

- Generar un secreto nuevo, pegar un secreto existente o pegar un URI de aprovisionamiento estándar.
- Escanear un QR de emparejamiento en el móvil; selección de cámara o imagen en el escritorio.
- Importación masiva desde un formato de exportación de autenticador conocido, con una lista de revisión antes de confirmar nada.
- Supresión de duplicados por secreto o por emisor + etiqueta.
- Las cuentas basadas en contador de una exportación se omiten con un aviso; un secreto a medio analizar nunca se almacena.

**Navegación:**

El autenticador es su propio destino en el escritorio. En el móvil se accede desde Valores
y las páginas del generador en lugar de ocupar un espacio propio en la barra inferior.

**Integración:**

- Una entrada de cuenta puede adjuntar, crear o desvincular un registro de autenticador.
- Una entrada vinculada puede copiar el código actual sin abrir la pantalla del autenticador.
- La búsqueda rápida ofrece una segunda acción de copia solo cuando una entrada está vinculada.
- Todas las copias pasan por el servicio de portapapeles.

### 3.2 Manejo de secretos de solo bytes

- Un secreto descifrado se guarda en un búfer de bytes borrable y se pone a cero cuando ya no se muestra.
- Cada búfer tiene exactamente un propietario. Los ayudantes piden prestado; solo el propietario lo libera.
- Ningún secreto descifrado se convierte en un tipo cadena inmutable en ningún punto del flujo de la bóveda.
- El registro registra únicamente el ciclo de vida y los errores, nunca el contenido.

**Entrada de PIN:**

- La entrada de PIN usa un teclado numérico exclusivo en lugar de un campo de texto general, por lo que los dígitos nunca se
  retienen en un valor de texto normal mientras el usuario escribe.
- Los dígitos se guardan en un búfer borrable durante la vida de la entrada.
- La verificación del PIN funciona directamente sobre bytes en lugar de sobre un valor de texto.

**Entrada de contraseña de formato libre:**

- Un campo de contraseña segura dedicado no transfiere el valor a un campo de texto normal mientras el usuario edita.
- Alternancia de ocultar/revelar, soporte para pegar y portapapeles opcional para borrar después de pegar.
- Al guardar, el búfer va directamente a la ruta de cifrado y se borra inmediatamente después. Sin ida y vuelta de texto.
- Las pantallas de inicio de sesión en la nube aún pueden usar la entrada de texto normal; están fuera de la bóveda.

**Rechazado:** aislamiento de memoria bloqueada o fuera del heap para la entrada secreta. La opción disponible cubría solo dispositivos móviles, mientras que el producto es de escritorio. Riesgo residual aceptado: el búfer se puede borrar pero no está fuera del heap.

### 3.3 Higiene del portapapeles

- Un servicio de portapapeles es la única ruta de copia de secretos.
- Ajuste opcional: sobrescribe el portapapeles con texto aleatorio y luego lo borra tras un breve retraso.
- El historial del portapapeles de la plataforma se elimina cuando el SO lo permite.
- El mismo servicio atiende cuentas, búsqueda rápida y códigos de autenticación.

### 3.4 Endurecimiento de pantalla y diagnóstico

- Las capturas de pantalla y la grabación de pantalla se bloquean cuando el SO lo permite, incluida la vista previa
  de app reciente en el móvil.
- Las versiones de lanzamiento se niegan a iniciar con un depurador adjunto; la comprobación se ejecuta antes de abrir la bóveda o cualquier clave almacenada.
- Los informes de fallos son opcionales y excluyen el contenido de la bóveda, las contraseñas, el portapapeles y los PIN.
- Ningún secreto se escribe en un registro, un informe de fallos ni un archivo de diagnóstico.

### 3.5 Trabajo con calidad de lanzamiento

- Auto-inicio al iniciar sesión en el SO.
- Un canal de soporte en la app.
- **2.2.6 — cambio de nombre del producto.** El nombre de cara al usuario cambió. La identidad del paquete se conservó para que
  las actualizaciones mantengan los datos de la bóveda y las compras.
- **2.3.3 — controles del portapapeles.** La entrega armada protege la copia automática en Windows sin
  escribir en el portapapeles; las vidas del portapapeles están acotadas por tipo de copia y un interruptor para desactivar el portapapeles
  detiene la copia; la búsqueda rápida aprende qué tipos de entrada e identificadores ocultar.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Registros de autenticador separados, no campos en una entrada de cuenta | Un secreto puede existir sin una entrada; una entrada solo necesita una referencia no secreta |
| Parámetros importados respetados por registro | De lo contrario, los códigos importados difieren silenciosamente de la app fuente |
| Sin nueva pestaña inferior móvil | La barra ya está llena; los enlaces de Valores y del generador son suficientes |
| Secretos de solo bytes, no aislamiento fuera del heap | El soporte fuera del heap no cubría el escritorio; riesgo residual documentado |
| Migración del autenticador solo de importación | Exportar de nuevo a otras apps estaba fuera de alcance |
| Sobrescribir y luego borrar el portapapeles | Un simple borrado puede dejar el valor recuperable por los gestores del portapapeles |
| Cambiar el nombre sin cambiar la identidad del paquete | Preservar las actualizaciones, las compras y la continuidad del almacén in situ |

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros de autenticador | Modelo de registro, mantenimiento de enlaces, fusión, recifrado al importar |
| Generación y análisis de códigos | Algoritmos estándar de código único y URI de aprovisionamiento |
| Captura QR | Cámara en móvil, cámara o selección de imagen en escritorio |
| Interfaz de usuario del autenticador | Lista, detalle, editor, revisión de importación |
| Búferes seguros | Búferes de bytes y dígitos borrables, un propietario cada uno |
| Entrada protegida | Teclado de PIN y campo de contraseña segura |
| Servicio de bloqueo | Verificación de PIN en bytes |
| Servicio de portapapeles | La única ruta de copia de secretos, con borrado automático |
| Navegación | Destinos e índices |

---

## 6. Security properties

- [x] Un usuario puede generar un secreto, pegar un secreto o un URI de aprovisionamiento, escanear un QR e importar de forma masiva desde un autenticador conocido.
- [x] Las cuentas importadas producen los mismos códigos que su app de origen para el algoritmo, el recuento de dígitos y el periodo no predeterminados.
- [x] Una importación masiva muestra una lista de revisión; los duplicados y las cuentas basadas en contador se omiten con un aviso y un secreto a medio analizar nunca se almacena.
- [x] Los secretos del autenticador son texto cifrado en reposo; un código generado solo existe en memoria o en el portapapeles.
- [x] El escritorio llega al autenticador desde la barra lateral; el móvil llega desde Valores o el generador.
- [x] Una entrada de cuenta puede vincular y desvincular un registro de autenticador, y una entrada vinculada expone el código actual.
- [x] Importar, fusionar y transferir preservan los secretos del autenticador y los recifran con la clave de destino.
- [x] Un secreto descifrado nunca se mantiene como una cadena inmutable dentro del flujo de la bóveda.
- [x] Se puede habilitar el borrado automático del portapapeles y el historial del portapapeles de la plataforma se elimina cuando el SO lo permite.
- [x] La compilación renombrada se actualiza y mantiene los datos de bóveda existentes.

---

## 7. Riesgos y lagunas residuales

| Riesgo | Estado |
|------|--------|
| Un valor de método de entrada existe brevemente como texto mientras el campo está enfocado | Aceptado; fuera del control de la app |
| El pegado o la generación de contraseñas crea copias breves de texto | Aceptado y documentado |
| Los gestores de teclado, accesibilidad y portapapeles del SO están fuera de la app | Aceptado |
| Los búferes seguros se pueden borrar pero no están fuera del heap | Aceptado |
| Los registros del autenticador todavía vivían en un único documento almacenado | Cerrado por M3 |
| La clave del almacén aún era legible por un proceso del mismo usuario | Cerrada por M2 |

---

## 8. Provenance

Derivado del comportamiento shipped de las versiones 2.2.0–2.2.7 y del historial de versiones públicas, incluido el trabajo de seguridad en la entrada secreta y el manejo del portapapeles. Los identificadores de implementación se retienen según el modelo de divulgación del [índice](../documentation-set.md).
