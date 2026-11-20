# Preguntas abiertas y limitaciones conocidas

Decisiones que siguen abiertas en el diseño publicado y los límites del producto shipped que usuarios e integradores deben conocer. Nada aquí impide leer los hitos.

| | |
|---|---|
| **Document status** | Public |
| **Se aplica a** | 2.0 a 2.3.5 (shipped); las decisiones abiertas afectan a 2.4.0 a 2.6.0 |
| **Úsese con** | [assurance](assurance.md) y el [threat model](threat-model.md) |

---

## 1. Decisiones de alcance abiertas

| # | Pregunta | Por qué importa | Tendencia actual |
|---|----------|-----------------|------------------|
| Q1 | ¿Una clave de acceso vive en su propio almacén o adjunta a una entrada de cuenta? | Una decisión de esquema es costosa de revertir y afecta a la copia de seguridad y la fusión. | Almacén de claves de acceso separado, lista de claves de acceso en la carga de respaldo y enlace opcional no secreto a una entrada de cuenta. Adjuntar claves de acceso a entradas de cuenta choca con el invariante de un tipo de registro por almacén. |
| Q2 | ¿Qué plataformas entran en el primer lanzamiento de claves de acceso? | El trabajo de integración con el SO difiere mucho por plataforma. | Windows y macOS primero; móvil después; Linux solo mediante un puente local opcional, y solo cuando la plataforma esté Shipped. |
| Q3 | ¿Un backend de clave respaldado por hardware entra en el alcance de Linux? | Sin él, la afirmación de «clave sellada por hardware» cubre solo Windows, macOS, iOS, visionOS y Android. | Sin decidir. Hasta entonces, una compilación de Linux usaría almacenamiento seguro del SO y lo indicaría. |
| Q4 | ¿Cómo recupera un usuario un PIN olvidado en un equipo sin gesto del SO ni copia de PIN sellada por hardware? | Esos usuarios no tienen hoy una vía de restablecimiento. | Una recuperación asistida por un par es una opción; la alternativa es decir claramente que la recuperación no está disponible. |
| Q5 | ¿Los registros de cuenta necesitan un identificador estable? | Tarjetas, elementos del autenticador, registros cripto y claves de acceso ya tienen identificadores propios. Las cuentas siguen direccionándose por categoría y título. | Aplazado hasta que una función necesite enlaces entre registros o un manejo de conflictos más fino. |
| Q6 | ¿Se construye alguna vez el puente local y la extensión de navegador para claves de acceso? | Añade un servicio en bucle local y mantenimiento por navegador. | Solo como respaldo si el autenticador de plataforma no cubre un navegador u OS admitido. |

---

## 2. Limitaciones conocidas

| Limitación | Qué significa en la práctica |
|------------|------------------------------|
| Sin clave sellada por hardware en Linux (planned) | Linux aún no está soportado. Cuando esté Shipped, la clave de bóveda estará protegida solo por almacenamiento seguro del SO; una carpeta de datos de la app copiada no será inútil para el mismo usuario allí, a diferencia de las plataformas con hardware. |
| La envoltura solo con PIN es atacable sin conexión | Solo en dispositivos sin hardware de seguridad. Un PIN corto es débil ante un ataque sin conexión; la pantalla de configuración lo dice. |
| Un proceso vivo ya comprometido queda fuera de alcance | La envoltura por hardware protege copias sin conexión y memoria en reposo. No vence la inyección de código ni el enganche durante una operación criptográfica. |
| La entropía de la frase de respaldo es responsabilidad del usuario | Solo se exige una longitud mínima. Una frase débil debilita el contenedor con independencia del KDF. |
| Sin recuperación de una frase de respaldo perdida | Por diseño. No hay escrow, servidor ni puerta trasera. |
| Un host en la misma red puede agotar una ventana de emparejamiento con solicitudes falsas | Molestia de disponibilidad mientras se muestra un código de emparejamiento; sin efecto en la confidencialidad. |
| La firma silenciosa es imposible por diseño | Las aserciones de claves de acceso requieren un gesto de presencia del usuario; un proceso en segundo plano no puede hacer aserciones en nombre del usuario. |
| El PIN de bloqueo del dispositivo no es credencial de transferencia | La compartición usa un PIN de sesión mostrado en el dispositivo emisor. El receptor nunca necesita el PIN del dispositivo del emisor. |

---

## 3. Reglas de compatibilidad y actualización

- **Los clientes antiguos ignoran listas de registros más nuevas.** Una compilación anterior a un tipo de registro fusiona lo que entiende y deja el resto intacto. Los usuarios deben actualizar cada dispositivo emparejado antes de confiar en un tipo de registro nuevo.
- **Se rechazan contenedores de respaldo heredados, no se leen.** Los formatos anteriores no cumplían la barra de confidencialidad actual; mantener un lector mantendría esa debilidad al alcance.
- **Las versiones de protocolo tienen compuertas.** Un par que no anuncia el protocolo de transferencia actual se rechaza antes de conectar. No hay ruta de degradación.
- **Una bóveda corrupta o no abrible nunca genera una clave nueva.** La app permanece bloqueada y ofrece un restablecimiento explícito y confirmado en su lugar.
- **El texto cifrado de la bóveda es estable entre actualizaciones.** Un cambio de custodia de clave reescribe el registro de envoltura, no el contenido de la bóveda.

---

## 4. Cómo leer una afirmación de seguridad aquí

Las afirmaciones de estos documentos tratan **datos en reposo y transporte por red**. Cuando un documento dice que la clave está sellada por hardware, significa que un atacante que copia el disco o la carpeta de datos de la app no puede desenvolverla sin el gesto del usuario. No significa que el proceso en ejecución sea inmune a la inspección, y no cubre un sistema operativo comprometido.

Cuando una limitación anterior se aplica a una afirmación, gana la limitación. Informe documentación que contradiga esta sección en lugar de asumir la lectura más fuerte.
