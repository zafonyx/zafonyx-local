# M1 — Bóveda secreta

| | |
|---|---|
| **Lanzamientos** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Depende de** | M0 |
| **Desbloquea** | M2, M3 |
| **Tema** | Deje de tratar los secretos de texto sin formato como texto inmutable; agregue el autenticador incorporado |

---

## 1. Objetivo

Haga defendible el manejo de los secretos por parte de la aplicación antes de agregar la custodia de claves de hardware:

- Una contraseña o PIN descifrado se encuentra en un búfer de bytes que se puede borrar, no en un valor de texto inmutable.
- Los secretos copiados no permanecen en el portapapeles indefinidamente.
- Las semillas de autenticación obtienen la misma protección que las contraseñas y se pueden vincular a una entrada de cuenta.
- El producto recibe un nombre que es seguro para enviar.

M1 no cambia el lugar donde reside la clave de la bóveda; eso es M2.

---

## 2. Problema

M0 contenía contraseñas descifradas en valores de texto inmutables. El texto inmutable no se puede poner a cero, por lo que una contraseña podría sobrevivir en la memoria hasta la recolección de basura, y luego en un volcado de memoria. Tres lagunas concretas:

1. La entrada secreta fluyó a través de widgets de edición de texto comunes.
2. Los secretos copiados permanecieron en el portapapeles indefinidamente.
3. La bóveda tenía contraseñas pero no admitía códigos de verificación, por lo que los usuarios mantenían una segunda aplicación de autenticación.

---

## 3. Diseño

### 3.1 Autenticador incorporado

**Modelo récord** (nivel de producto):

Un registro de autenticador contiene un identificador único, una etiqueta y un emisor para su visualización, el secreto como
texto cifrado bajo la misma protección que una contraseña, el algoritmo, el recuento de dígitos y el punto para
Los códigos importados siguen coincidiendo con su fuente, una referencia opcional a una entrada de cuenta vinculada y un
hora de la última actualización.

- Los nuevos secretos utilizan de forma predeterminada los parámetros estándar de código de un solo uso.
- Las cuentas importadas mantienen su propio algoritmo, recuento de dígitos y período para que los códigos generados coincidan con el
  aplicación de la que proceden.
- Los registros del autenticador viven en su propia tienda; una entrada de cuenta mantiene sólo una referencia no secreta.
- El vínculo es bidireccional: vincular, desvincular, renombrar y mover mantiene ambas partes consistentes. Las referencias obsoletas se borran al cargar.

**Superficie de importación:**

- Genere un nuevo secreto, pegue un secreto existente o pegue un URI de aprovisionamiento estándar.
- Escanear un QR de emparejamiento en el móvil; selección de cámara o imagen en el escritorio.
- Importación masiva desde un formato de exportación de autenticador conocido, con una lista de revisión antes de confirmar algo.
- Supresión de duplicados por secreto o emisor + etiqueta.
- Las cuentas de contrapartida de una exportación se saltan con un aviso; un secreto a medio analizar nunca se almacena.

**Navegación:**

El autenticador es su propio destino en el escritorio. En el móvil se accede desde Valores
y páginas generadoras en lugar de ocupar un espacio propio en la barra inferior.

**Integración:**

- Una entrada de cuenta puede adjuntar, crear o desvincular un registro de autenticador.
- Una entrada vinculada puede copiar el código actual sin abrir la pantalla del autenticador.
- La búsqueda rápida ofrece una segunda acción de copia solo cuando una entrada está vinculada.
- Todas las copias pasan por el servicio de portapapeles.

### 3.2 Manejo de secretos de solo bytes

- Un secreto descifrado se guarda en un búfer de bytes que se puede borrar y se pone a cero cuando ya no se muestra.
- Cada búfer tiene exactamente un propietario. Los ayudantes piden prestado; Sólo el dueño lo autoriza.
- Ningún secreto descifrado se convierte en un tipo de cadena inmutable en ningún punto del flujo de la bóveda.
- El registro registra únicamente el ciclo de vida y los errores, nunca el contenido.

**Ingreso de PIN:**

- La entrada de PIN utiliza un teclado numérico exclusivo en lugar de un campo de texto general, por lo que los dígitos nunca son
  retenido en un valor de texto normal mientras el usuario escribe.
- Los dígitos se guardan en un búfer que se puede borrar durante la vida de la entrada.
- La verificación de PIN funciona directamente en bytes en lugar de en un valor de texto.

**Ingreso de contraseña de formato libre:**

- Un campo de contraseña segura dedicado no transfiere el valor a un campo de texto normal mientras el usuario está editando.
- Alternancia de ocultar/revelar, soporte para pegar y portapapeles opcional para borrar después de pegar.
- Al guardar, el búfer va directamente a la ruta de cifrado y se borra inmediatamente después. No hay mensajes de texto de ida y vuelta.
- Las pantallas de inicio de sesión en la nube aún pueden usar la entrada de texto normal; están fuera de la bóveda.

**Rechazado:** aislamiento de memoria bloqueada o fuera del montón para entrada secreta. La opción disponible cubría sólo dispositivos móviles, mientras que el producto es de escritorio. Riesgo residual aceptado: el búfer se puede borrar pero no está fuera del montón.

### 3.3 Higiene del portapapeles

- Un servicio de portapapeles es la única ruta de copia de secretos.
- Configuración opcional: sobrescribe el portapapeles con texto aleatorio y luego bórralo después de un breve retraso.
- El historial del portapapeles de la plataforma se elimina cuando el sistema operativo lo permite.- El mismo servicio atiende cuentas, búsqueda rápida y códigos de autenticación.

### 3.4 Endurecimiento de pantalla y diagnóstico

- Las capturas de pantalla y la grabación de pantalla se bloquean cuando el sistema operativo lo permite, incluida la aplicación reciente.
  vista previa en el móvil.
- Las versiones de lanzamiento resisten la inspección en tiempo de ejecución cuando el sistema operativo lo permite.
- Los informes de fallos son opcionales y excluyen el contenido de la bóveda, las contraseñas, el portapapeles y los PIN.
- No se escribe ningún secreto en un registro, un informe de fallos o un archivo de diagnóstico.

### 3.5 Trabajo con calidad de lanzamiento

- Inicio automático al iniciar sesión en el sistema operativo.
- Un canal de soporte en la aplicación.
- **2.2.6 — cambio de nombre del producto.** El nombre de cara al usuario cambió. La identidad del paquete se conservó para que
  las actualizaciones mantienen los datos y las compras de la bóveda.

---

## 4. Decisiones y alternativas rechazadas

| Decisión | Por qué |
|----------|-----|
| Registros de autenticador separados, no campos en un asiento de cuenta | Un secreto puede existir sin una entrada; una entrada sólo necesita una referencia no secreta |
| Parámetros importados respetados por registro | De lo contrario, los códigos importados difieren silenciosamente de la aplicación fuente |
| No hay nueva pestaña inferior móvil | El bar ya está lleno; enlaces de Valores y el generador son suficientes |
| Secretos de sólo bytes, no aislamiento fuera del montón | El soporte fuera del montón no cubría el escritorio; riesgo residual documentado |
| Migración del autenticador sólo de importación | Exportar nuevamente a otras aplicaciones estaba fuera de alcance |
| Sobrescribir y luego borrar el portapapeles | Un simple claro puede dejar el valor recuperable por los administradores del portapapeles |
| Cambiar el nombre sin cambiar la identidad del paquete | Preservar las actualizaciones, las compras y la continuidad del almacén in situ |

---

## 5. Componentes

| Responsabilidad | Rol |
|---------------|------|
| Registros del autenticador | Modelo de registro, mantenimiento de enlaces, fusión, recifrado al importar |
| Generación y análisis de código | Algoritmos estándar de código único y URI de aprovisionamiento |
| Captura QR | Cámara en móvil, cámara o selección de imágenes en escritorio |
| Interfaz de usuario del autenticador | Lista, detalle, editor, revisión de importación |
| Búfers seguros | Búfers de bytes y dígitos que se pueden borrar, un propietario cada uno |
| Entrada protegida | Teclado PIN y campo de contraseña segura |
| Servicio de cerradura | Verificación de PIN en bytes |
| Servicio de portapapeles | La única ruta de copia secreta, con borrado automático |
| Navegación | Destinos e índices |

---

## 6. Security properties

- [x] Un usuario puede generar un secreto, pegar un secreto o un URI de aprovisionamiento, escanear un QR e importar de forma masiva desde un autenticador conocido.
- [x] Las cuentas importadas producen los mismos códigos que su aplicación de origen para el algoritmo, el recuento de dígitos y el período no predeterminados.
- [x] Una importación masiva muestra una lista de revisión; los duplicados y las cuentas basadas en contadores se omiten con un aviso y un secreto a medio analizar nunca se almacena.
- [x] Los secretos del autenticador son texto cifrado en reposo; un código generado sólo existe en la memoria o en el portapapeles.
- [x] Desktop llega al autenticador desde la barra lateral; El móvil le llega desde Valores o el generador.
- [x] Una entrada de cuenta puede vincular y desvincular un registro de autenticador, y una entrada vinculada expone el código actual.
- [x] Importar, fusionar y transferir, preservar los secretos del autenticador y volver a cifrarlos con la clave de destino.
- [x] Un secreto descifrado nunca se mantiene como una cadena inmutable dentro del flujo de la bóveda.
- [x] Se puede habilitar el borrado automático del portapapeles y el historial del portapapeles de la plataforma se elimina cuando el sistema operativo lo permite.
- [x] La compilación renombrada se actualiza y mantiene los datos de la bóveda existentes.

---

## 7. Riesgos y lagunas residuales

| Riesgo | Estado |
|------|--------|
| Un valor de método de entrada existe brevemente como texto mientras el campo está enfocado | Aceptado; fuera del control de la aplicación |
| La generación de pegado o contraseña crea copias breves de texto | Aceptado y documentado |
| Los administradores de teclado, accesibilidad y portapapeles del sistema operativo están fuera de la aplicación | Aceptado |
| Los buffers seguros se pueden borrar pero no están fuera del montón | Aceptado |
| Los registros del autenticador todavía vivían en un único documento almacenado | Cerrado por M3 |
| La clave del almacén aún era legible por un proceso del mismo usuario | Cerrado por M2 |

---

## 8. Provenance

Derivado del comportamiento enviado de las versiones 2.2.0–2.2.7 y el historial de versiones públicas, incluido el trabajo de seguridad en la entrada secreta y el manejo del portapapeles. Los identificadores de implementación se retienen según el modelo de divulgación en el [índice](../documentation-set.md).
