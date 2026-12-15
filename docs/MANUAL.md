# 📘 Manual de usuario · Comparador de bases de datos

## 1. Portada

![Pantalla de inicio del Comparador de bases de datos: tu consulta escrita y ejecutada en seis bases de datos](img/manual/01-portada.png)

| Dato | Detalle |
|---|---|
| **Producto** | Comparador de bases de datos |
| **Documento** | Manual de usuario |
| **Versión** | 2.0 · diciembre de 2026 |
| **Dirigido a** | Personas que quieren ver cómo se escribe y qué devuelve la misma consulta en distintos motores de bases de datos |
| **Dirección** | [Comparador de bases de datos](https://generador-consultas-multimotor.amplify.app) |
| **Autor** | Luis F. A. |

## Contenido

1. [Portada](#1-portada)
2. [Introducción](#2-introducción)
3. [Objetivo](#3-objetivo)
4. [Alcance](#4-alcance)
5. [Acceso al sistema](#5-acceso-al-sistema)
6. [Pantalla principal](#6-pantalla-principal)
7. [Navegación](#7-navegación)
8. [Funcionalidades](#8-funcionalidades)
9. [Gestión de perfil](#9-gestión-de-perfil)
10. [Mensajes frecuentes](#10-mensajes-frecuentes)
11. [Preguntas frecuentes](#11-preguntas-frecuentes)
12. [Glosario](#12-glosario)

---

## 2. Introducción

El **Comparador de bases de datos** toma una consulta y la escribe en **seis motores de bases de
datos**: PostgreSQL, MySQL, SQL Server, Oracle, MongoDB y DynamoDB. Puedes pedirla con tus palabras, en
cualquier idioma, o pegar una ya escrita en cualquier dialecto. Cada motor la ejecuta sobre los mismos
datos de demostración y la pantalla muestra sus filas, qué motores coinciden y en qué celdas difieren.
Al terminar, te llega una copia al correo y, si lo vinculas, a Telegram.

Este manual recorre cada pantalla paso a paso, con imágenes.

![Cómo funciona el Comparador de bases de datos: personas, aplicación, plataforma e información](img/manual/00-como-funciona.svg)

## 3. Objetivo

Con este manual, cualquier persona puede, sin escribir código:

- Crear su cuenta e ingresar de forma segura.
- Pedir una consulta o pegar una ya escrita y ver cómo queda en cada motor.
- Comparar los resultados de los seis motores y entender por qué difieren.
- Revisar y corregir una consulta propia, o ajustarla a mano y volver a ejecutarla.
- Recibir una copia de cada consulta en el correo y en Telegram.

## 4. Alcance

**Incluye:**

- Registro con confirmación de correo e ingreso con verificación en dos pasos obligatoria.
- Generación de la consulta para seis motores y ejecución en solo lectura.
- Revisión de consultas pegadas y comparación de resultados.
- Edición de consultas.
- Copia automática al correo y a Telegram.
- Ficha de cada motor y ajustes.
- Uso en celular, tablet y computador, también como aplicación instalada.

**No incluye:** cargar tus propios datos ni modificar los que existen. Todas las consultas son de solo
lectura sobre datos de demostración ficticios.

**Qué necesitas:**

- Un navegador actualizado y conexión a internet.
- Un correo propio.
- Una app autenticadora en el celular: Google Authenticator, Microsoft Authenticator, Authy u otra
  compatible.
- Para la copia en Telegram (opcional), una cuenta de Telegram.

## 5. Acceso al sistema

### 5.1 Pantalla de inicio

Al abrir la dirección aparece la pantalla de inicio. Explica qué hace el Comparador, cómo funciona y
qué motores incluye. Si instalaste la aplicación, al abrirla se ve primero una animación corta con el
logo.

![Pantalla de inicio con sus elementos numerados](img/manual/02-pantalla-inicio.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Cómo funciona / Motores | Bajan a esa parte de la página |
| 2 | Tema | Cambia entre tema claro y oscuro |
| 3 | Ingresar | Abre el inicio de sesión (5.3) |
| 4 | Crear cuenta | Abre el registro (5.2) |

Si ya tienes la sesión abierta, la pantalla de inicio te lleva directo a **Consulta**.

### 5.2 Crear una cuenta

En la pantalla de inicio o en el inicio de sesión, pulsa **Crear cuenta**.

![Formulario para crear la cuenta con sus campos numerados](img/manual/03-registro.png)

| # | Elemento | Qué hacer |
|:-:|---|---|
| 1 | Nombre | Escribe tu nombre |
| 2 | Correo | Escribe un correo al que tengas acceso: allí llega el enlace de confirmación |
| 3 | Contraseña | Mínimo 12 caracteres; mejor una frase larga o la que te sugiera tu navegador. La barra indica qué tan segura es y **Mostrar** la deja ver |
| 4 | Crear cuenta | Crea la cuenta y envía el enlace de confirmación |
| 5 | Inicia sesión | Vuelve al inicio de sesión si ya tienes cuenta |

Abre el enlace que llega a tu correo (revisa también la carpeta de spam) y luego inicia sesión.

### 5.3 Iniciar sesión

![Formulario de inicio de sesión con sus elementos numerados](img/manual/04-ingreso.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Correo | Recibe el correo de tu cuenta |
| 2 | Contraseña | Recibe tu contraseña; **Mostrar** la deja ver mientras escribes |
| 3 | ¿Olvidaste tu contraseña? | Abre la recuperación de contraseña (5.5) |
| 4 | Iniciar sesión | Comprueba tus datos y pasa al código de tu app autenticadora |
| 5 | Crear cuenta | Abre el registro (5.2) |

### 5.4 Verificación en dos pasos

La verificación en dos pasos es **obligatoria**. La primera vez que inicias sesión, activas tu app
autenticadora:

![Activación de la app autenticadora con sus elementos numerados](img/manual/05-activar.png)

| # | Elemento | Qué hacer |
|:-:|---|---|
| 1 | Código QR | En tu app, elige **agregar cuenta → escanear código QR** |
| 2 | Clave y Copiar | Si no puedes escanear, copia la clave y escríbela en la app |
| 3 | Código de la app | Escribe los 6 dígitos que muestra la app; el círculo indica cuánto falta para que cambien |
| 4 | Activar | Confirma el código y activa la verificación |

Después recibes **10 códigos de respaldo**. Se muestran una sola vez, así que guárdalos: sirven para
entrar si pierdes el teléfono.

![Códigos de respaldo con sus elementos numerados](img/manual/06-respaldo.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Códigos de respaldo | Cada código te deja entrar una sola vez |
| 2 | Copiar | Copia los 10 códigos |
| 3 | Descargar .txt | Descarga los códigos en un archivo de texto |
| 4 | Casilla de confirmación | Confirma que guardaste los códigos en un lugar seguro |
| 5 | Entrar al generador | Se habilita al marcar la casilla y abre la pantalla principal |

En los ingresos siguientes, después de la contraseña se pide el código:

![Pantalla del código de verificación con sus elementos numerados](img/manual/07-verificacion.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Código de la app | Recibe los 6 dígitos de tu app; al completarlos se envía solo |
| 2 | Verificar | Confirma el código y abre la pantalla principal |
| 3 | Recibir un código por correo | Si no tienes la app a mano, envía un código de 6 dígitos a tu correo |
| 4 | Usar un código de respaldo | Deja entrar con uno de tus códigos guardados (formato `xxxxx-xxxxx`) |

### 5.5 Recuperar la contraseña

![Pantalla para pedir el enlace de recuperación](img/manual/08-recuperar.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Correo | Recibe el correo con el que te registraste |
| 2 | Enviar enlace | Envía un enlace para crear una contraseña nueva; vence en 15 minutos |
| 3 | Volver a iniciar sesión | Regresa al inicio de sesión |

El enlace del correo abre esta pantalla:

![Pantalla para crear la contraseña nueva](img/manual/09-restablecer.png)

Escribe la contraseña nueva (1) y pulsa **Guardar contraseña** (2). Tu verificación en dos pasos sigue
activa: al entrar se te pedirá el código de tu app.

## 6. Pantalla principal

Al entrar se abre **Nueva consulta**. Aquí pides la consulta y ves cómo se escribe y qué devuelve en
cada motor.

![Pantalla principal con sus partes numeradas](img/manual/10-pantalla-principal.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Menú | Lleva a **Consulta** (esta pantalla), **Motores** (8.6) y **Ajustes** (9) |
| 2 | Pregunta | Recibe tu petición con tus palabras, en cualquier idioma, o una consulta ya escrita (hasta 4000 caracteres) |
| 3 | Generar y comparar | Escribe la consulta para cada motor, la ejecuta y compara los resultados |
| 4 | Preguntas de ejemplo | Al pulsar una, se escribe en el cuadro de la pregunta |
| 5 | Tema oscuro / claro | Cambia los colores de toda la aplicación |
| 6 | Cerrar sesión | Sale de tu cuenta |

Debajo, cada tarjeta muestra un motor con su versión y su lenguaje. Las seis esperan tu primera
consulta.

## 7. Navegación

En el computador, el menú está a la izquierda; el botón **«** lo reduce a íconos y lo vuelve a
extender. En la tablet, el menú aparece reducido a íconos. En el celular, arriba quedan el tema y
**Cerrar sesión**, y abajo una barra con **Consulta**, **Motores** y **Ajustes**.

| Tablet en vertical | Celular |
|:-:|:-:|
| ![Pantalla principal en una tablet en vertical](img/manual/11-navegacion-tablet.png) | ![Pantalla principal en el celular con la barra inferior](img/manual/12-navegacion-movil.png) |

**Instalar la aplicación:**

- En Chrome o Edge, usa **Instalar** en **Ajustes** (9) o la opción **Instalar aplicación** del
  navegador.
- En iPhone, abre Safari → **Compartir → Agregar a inicio**.

Se abre en su propia ventana, con su ícono, como cualquier aplicación.

## 8. Funcionalidades

### 8.1 Crear: pedir una consulta

1. En el menú, abre **Consulta**.
2. Escribe tu petición en el idioma que prefieras, pega una consulta ya escrita en cualquier dialecto
   (1, hasta 4000 caracteres) o elige una pregunta de ejemplo.
3. Pulsa **Generar y comparar** (2). **Enter** también envía y **Shift + Enter** agrega una línea.

![Pregunta escrita antes de enviarla](img/manual/13-crear.png)

Puedes pedir lo que necesites sobre una consulta, sencilla o avanzada:

- construirla, traducirla a otro motor, revisarla y corregirla;
- optimizarla, explicarla o modificarla: filtros, uniones, agrupaciones, subconsultas, CTE, funciones
  de ventana, pivote, fechas o texto.

Siempre verás cómo queda en los seis motores.

Mientras se generan y ejecutan las consultas aparece **Generando y ejecutando en seis motores** con los
segundos transcurridos. La pregunta debe tratar de los datos de demostración: ciudades, clientes,
productos, pedidos y su detalle.

### 8.2 Consultar: la respuesta de cada motor

Arriba aparece la **Interpretación**: cómo se entendió tu petición, en tu idioma. Cada tarjeta muestra
cómo se escribe la consulta en su motor y, al pie, el resultado.

![Respuesta de los seis motores](img/manual/14-resultados.png)

| Al pie de la tarjeta | Qué significa |
|---|---|
| **Coincide** | Devolvió el mismo resultado que otros motores |
| **Respondió** | Respondió, pero ningún otro motor coincidió con él |
| **Distinto** | Su resultado difiere del de referencia |
| **No comparable** | Devolvió otras columnas; por ejemplo, DynamoDB no puede unir ni agrupar |
| Filas y milisegundos | Cuántas filas devolvió y cuánto tardó; **(recortado)** si superó el límite de filas |
| Copiar / Editar | Copia la consulta o la abre para editarla (8.4) |
| Ver la ejecución en … | Despliega las filas que devolvió ese motor con los datos de demostración |

Si un motor no responde, su tarjeta lo indica y ofrece **Reintentar** solo para ese motor. Los avisos
posibles son **Motor en pausa, despertando**, **Tardó demasiado**, **Sin conexión al motor** y
**Error del motor**.

### 8.3 Revisar una consulta pegada

Si pegas una consulta ya escrita, encima de las tarjetas aparece su **revisión**:

- **Tu consulta está bien:** se indica en qué motor se probó tal cual y cuántas filas devolvió.
- **Tu consulta tiene errores:** se muestra el mensaje del motor, se explica **Qué falla** y aparece
  **Así queda corregida**, con un botón para copiarla. El resultado de la versión corregida es el de la
  tarjeta de ese motor.

![Revisión de una consulta pegada con errores](img/manual/16-revision.png)

### 8.4 Modificar: editar una consulta

Pulsa el lápiz de una tarjeta para editar su consulta.

![Edición de la consulta de un motor](img/manual/15-editar.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Consulta | Recibe tus cambios |
| 2 | Ejecutar editadas | Ejecuta las consultas editadas; antes se validan otra vez (solo lectura y con límite de filas) |
| 3 | Descartar | Deshace todas las ediciones |

Si la consulta editada intenta modificar datos, la tarjeta muestra **Bloqueada por seguridad** y no se
ejecuta. El lápiz de la tarjeta también descarta la edición de ese motor.

### 8.5 Reportar: comparación de resultados

Debajo de las tarjetas, **Comparación de resultados**:

- resume cuántos motores respondieron;
- agrupa los que devolvieron el **Mismo resultado**;
- muestra la tabla de referencia;
- marca con **▲** las celdas que cambian cuando un motor devuelve un resultado distinto.

Los resultados no comparables, como los de DynamoDB, se pueden abrir aparte con **Ver filas de …**.

![Comparación de resultados](img/manual/17-comparacion.png)

Si solo MySQL y SQL Server dan un resultado distinto al de los demás, aparece una nota: **Posible
causa: MySQL y SQL Server no distinguen mayúsculas ni tildes al comparar u ordenar texto; los demás
motores sí.** Para comparar texto, la consulta usa el valor tal como está guardado (por ejemplo,
`'Bogotá'`). Si pides ignorar mayúsculas, la consulta lo hace en los seis motores.

### 8.6 Reportar: copia automática al correo y a Telegram

Al terminar cada consulta, la aplicación envía sola una copia al correo de tu cuenta. Si vinculaste
Telegram en **Ajustes** (9), también la envía allí.

![Copia automática de las consultas con sus elementos numerados](img/manual/18-copia-automatica.png)

| # | Elemento | Qué hace |
|:-:|---|---|
| 1 | Estado de cada envío | Indica si la copia ya llegó al correo y a Telegram |
| 2 | Reenviar al correo | Envía la copia otra vez a tu correo |
| 3 | Reenviar a Telegram | Envía la copia otra vez a tu Telegram |

La copia llega con formato y contiene:

- la petición y la interpretación;
- la revisión, si pegaste una consulta;
- por cada motor, la consulta y su resultado y, si lo eliges en **Ajustes**, sus primeras filas;
- dos adjuntos: `consultas.txt` y las filas de cada motor, en `resultados.csv` en el correo (se abre en
  Excel) o en `resultados.json` en Telegram.

Hay hasta 30 copias al día por canal.

**Vincular Telegram (una sola vez):**

1. En **Ajustes**, pulsa **Vincular Telegram**. Se abre el chat del bot del Comparador.
2. Pulsa **Iniciar** en Telegram. El enlace vence a los 10 minutos.
3. Vuelve a **Ajustes** y pulsa **Comprobar**.

**Desvincular** borra el chat guardado.

### 8.7 Motores: la ficha de cada uno

**Motores** muestra la versión, el lenguaje y las particularidades de cada motor, que explican la
mayoría de las diferencias: si distingue mayúsculas y tildes, cómo limita las filas o cómo guarda los
valores nulos. Los seis tienen los mismos datos, todos ficticios:

- 114 ciudades;
- 500 clientes;
- 100 productos;
- 3000 pedidos;
- 9000 líneas de detalle.

![Ficha de los seis motores](img/manual/19-motores.png)

## 9. Gestión de perfil

**Ajustes** (en el menú) reúne lo que se guarda en este dispositivo.

![Ajustes con sus grupos numerados](img/manual/20-ajustes.png)

| # | Grupo | Qué permite |
|:-:|---|---|
| 1 | Apariencia | Tema claro u oscuro y menú lateral extendido o compacto (en computador y tablet) |
| 2 | Automatizaciones | La copia automática: vincular, comprobar o desvincular Telegram e incluir las primeras filas de cada motor |
| 3 | Aplicación | Instalar la aplicación cuando el navegador lo permite y ver la lista de características |
| 4 | Cuenta | Cerrar la sesión en este dispositivo |

**Tareas frecuentes:**

- **Tema claro u oscuro:** el botón **Tema oscuro / Tema claro** cambia los colores de toda la
  aplicación y recuerda tu elección. En el computador está abajo a la izquierda; en el celular, arriba.
- **Cambiar la contraseña:** cierra sesión y usa **¿Olvidaste tu contraseña?** (5.5).
- **Teléfono nuevo o perdido:** entra con un código de respaldo o con **Recibir un código por correo**
  (5.4).
- **Cerrar sesión:** el botón **Cerrar sesión** termina tu sesión en ese dispositivo.

![Pantalla principal en tema oscuro](img/manual/21-tema-oscuro.png)

## 10. Mensajes frecuentes

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| Correo o contraseña incorrectos. | Los datos no coinciden | Revísalos o usa **¿Olvidaste tu contraseña?** |
| Confirma tu correo: te enviamos un enlace nuevo. | Falta confirmar el correo | Abre el enlace del correo y vuelve a iniciar sesión |
| El código no es correcto. Revisa que la hora del teléfono esté al día. | La hora del teléfono está desfasada | Activa la hora automática del teléfono |
| Demasiados intentos. Espera N min y vuelve a intentarlo. | El ingreso se bloqueó un tiempo por seguridad | Espera los minutos que indica el mensaje |
| El paso del código venció. Inicia sesión de nuevo. | Pasó mucho tiempo antes de escribir el código | Inicia sesión otra vez |
| Esta cuenta está suspendida. Escribe a la administración del sitio. | La administración suspendió la cuenta | Escribe a los contactos de la sección 11 |
| Tope diario alcanzado | Usaste tus 30 consultas del día o se usaron todas las del servicio | Vuelve al día siguiente |
| No se pudo verificar el tope diario. | El conteo de consultas no respondió y, por seguridad, no se ejecuta nada | Intenta en unos minutos |
| Cuota agotada por ahora | Se usó la cuota gratis del servicio que escribe las consultas | Intenta más tarde |
| Esa pregunta no trata de los datos de demostración. | La pregunta no es sobre ciudades, clientes, productos o pedidos | Prueba con una de las preguntas de ejemplo |
| Bloqueada por seguridad | La consulta editada no es de solo lectura o usa algo no permitido | Ajusta la consulta editada |
| Motor en pausa, despertando | El motor se pausa solo tras un rato sin uso | Espera un minuto y pulsa **Reintentar** |
| Telegram sin vincular: vincúlalo en Ajustes para recibirla también allí. | La copia solo salió al correo porque no hay un chat vinculado | Vincúlalo en **Ajustes** (8.6) |
| Llegaste a tus 30 correos (o envíos a Telegram) de hoy. | Usaste las copias del día de ese canal | Vuelve al día siguiente |
| Hoy se alcanzó el cupo de correos de la aplicación. | Entre todas las cuentas se usaron los correos del día | Recibe la copia por Telegram o vuelve mañana |
| No se pudo verificar el tope de envíos. | El conteo de copias no respondió y, por seguridad, no se envía nada | Usa **Reenviar** en unos minutos |
| Se agotaron los correos gratis de hoy. | Se usó el cupo diario de correos del servicio | Usa Telegram o vuelve mañana |
| Esta consulta no devolvió filas | La página que buscas no existe o cambió de dirección | Usa **Volver al inicio** |
| Sin conexión | Tu equipo no tiene internet | La pantalla reintenta sola cuando vuelve la conexión, o pulsa **Reintentar ahora** |
| Servicio en pausa | Una parte del servicio se durmió tras un rato sin uso y está despertando | No hace falta hacer nada: la pantalla vuelve sola a donde estabas; **Revisar ahora** comprueba al instante |

| Página no encontrada | Sin conexión | Servicio en pausa |
|:-:|:-:|:-:|
| ![Página no encontrada](img/manual/22-no-encontrada.png) | ![Pantalla sin conexión](img/manual/23-sin-conexion.png) | ![Pantalla de servicio en pausa](img/manual/24-mantenimiento.png) |

## 11. Preguntas frecuentes

**¿Puedo dañar o cambiar los datos?** No. Cada consulta se valida antes de ejecutarse y cada motor se
usa con un usuario de solo lectura.

**¿Se guardan mis consultas?** No. La aplicación no guarda un historial de consultas ni de resultados.
Si quieres conservarlas, la copia automática te las envía al correo y a Telegram.

**¿Por qué dos motores dan resultados distintos a la misma pregunta?** Cada motor tiene sus
particularidades. Por ejemplo, MySQL y SQL Server no distinguen mayúsculas ni tildes al comparar
texto, y DynamoDB no puede unir tablas ni agrupar. La página **Motores** las resume y la comparación
avisa cuando esa es la posible causa.

**¿Por qué la primera consulta tarda más?** Algunos motores se pausan solos cuando nadie los usa y
tardan un poco en despertar. La tarjeta lo indica y ofrece **Reintentar**.

**¿Hay un límite de consultas?** Sí. Cada cuenta tiene 30 consultas al día y el servicio tiene un tope
diario entre todas las cuentas. Al alcanzarlos, la aplicación lo indica y vuelve a funcionar al día
siguiente.

**¿Quién gestiona las cuentas?** La administración del sitio puede suspender, reactivar o desbloquear
cuentas, pero no ve las preguntas ni los resultados de nadie.

**¿Se puede instalar como aplicación?** Sí: en **Ajustes** → **Instalar**, con la opción **Instalar
aplicación** de Chrome o Edge, o en iPhone con Safari → **Compartir → Agregar a inicio**.

**¿Dónde pido ayuda o reporto un problema?** Por Telegram [@lfac6](https://t.me/lfac6), por WhatsApp
[@carraian160](https://wa.me/carraian160) o por correo a
[ariascluisf@hotmail.com](mailto:ariascluisf@hotmail.com).

## 12. Glosario

| Término | Qué significa |
|---|---|
| **Código de respaldo** | Código de un solo uso para entrar si no tienes tu app autenticadora |
| **Consulta** | Instrucción que se le da a una base de datos para obtener información |
| **Copia automática** | Mensaje con las consultas y sus resultados que llega al correo y a Telegram al terminar cada consulta |
| **Dialecto** | Variante del lenguaje de consultas propia de cada motor |
| **Intercalación** | Regla de un motor para comparar y ordenar texto (por ejemplo, si distingue mayúsculas y tildes) |
| **Motor de base de datos** | Programa que guarda y consulta los datos; aquí hay seis distintos |
| **PartiQL** | Lenguaje de consultas de DynamoDB, parecido a SQL |
| **Pipeline de agregación** | Forma de consultar MongoDB: una lista de pasos en formato JSON |
| **Solo lectura** | Las consultas solo leen datos; nunca los crean, cambian ni borran |
| **SQL / T-SQL** | Lenguaje de consultas de las bases relacionales; T-SQL es la variante de SQL Server |
| **TOTP** | Código de 6 dígitos que tu app autenticadora genera cada 30 segundos |
| **Verificación en dos pasos** | Además de la contraseña, se pide un código que solo tú puedes generar |
