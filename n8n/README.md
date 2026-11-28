# Menú del Robot Cotizador — cómo ponerlo en marcha

Todo esto es para el bot de WhatsApp de Todo Artesanal (número 961 106 1857).

El menú ya no reemplaza lo que tienes en vivo: se conecta **dentro** del flujo
"Mensajes entrantes", que es el que hoy recibe los mensajes, verifica la firma,
revisa los interruptores y redacta la respuesta. Lo único que le faltaba era el
menú y mandar la respuesta por WhatsApp, y eso es lo que se agrega aquí.

Nada de esto está prendido todavía: los archivos solo están guardados en la
rama TACAPP-31. Para que el bot conteste hay que seguir estos pasos en tu
máquina.

## Qué hay en esta carpeta

- `workflows/tac-mensajes-entrantes-whatsapp.json` — "Mensajes entrantes" v2:
  es tu flujo en vivo, igual que lo tienes, con dos cambios: en vez de
  interpretar el texto libre y redactar una respuesta que nunca se mandaba,
  ahora llama al menú; y se borraron dos nodos sueltos que no hacían nada
  (Verificar duplicado y Registrar mensaje, de la tabla "Mensajes procesados").
  Todo lo demás sigue igual: la verificación de la firma, los dos
  interruptores (general y por chat) y que no procesa mensajes duplicados.
- `workflows/tac-menu-robot-cotizador.json` — el menú nuevo: las 6 opciones,
  los submenús, la conexión con el motor de cotización, el envío de respuestas
  y el pase a Karo. Ya no tiene webhook propio: lo llama "Mensajes entrantes".
- `workflows/tac-entrada-pedidos-whatsapp.json` — el motor de siempre, con dos
  cambios pequeños: la ruta del webhook ahora es `tac-cotizador` (antes era
  `tac-cotizador-prueba`) y las tazas prediseñadas ya cotizan a $38 fijas.
- `sql/001_estado_menu_whatsapp.sql` — la tabla nueva donde el bot guarda en
  qué paso del menú va cada cliente. Se corre en el Postgres del robot.
- Este archivo, con los pasos.

Lo que ya NO está: el Receptor nuevo que se había armado antes
(`tac-receptor-meta-whatsapp.json`) se quitó de la rama. No se usa porque
chocaba con los dos flujos que ya tienes en vivo en la misma ruta del webhook
(el Receptor viejo y "Mensajes entrantes"): los mensajes se habrían procesado
dos veces. El Receptor viejo se queda como está, atendiendo la verificación
de Meta.

## Lo que hace el menú

1. Dirección — responde con la dirección del negocio.
2. Horarios — responde con los horarios.
3. Piñatas — siempre pasan a Karo; el bot cambia ese chat a manual con Karo.
4. Papel / Plástico picado — pide los datos y cotiza con el motor.
5. Tazas — pide los datos y cotiza con el motor.
6. Otros productos — pasan a Karo.

El robot contesta por defecto. Antes de contestar revisa primero el
interruptor general de todo el WhatsApp y luego el de ese chat. Si el
general está pausado, no contesta nada. Si el chat está en Karo, no contesta
ese chat.

Precios que usa el motor (los que confirmaste): picado prediseñado $40
(menos de 10 tiras) y $38 (10 o más); picado personalizado $85 (10–29),
$55 (30–99), $45 (100); tazas personalizadas $70 y $38 a partir de 12 con
el mismo diseño; tazas prediseñadas $38. Anticipo siempre 60%.

## Estado actual (lo que ya hiciste)

- Paso 1 (el SQL) ya está corrido: la tabla `estado_menu_whatsapp` ya existe.
  Si la borraste o estás en otra base, vuelve a correrlo (paso 1 de abajo).
- Paso 2 (las dos variables) ya está: el token y el ID del número ya están
  en el `n8n-tac-compose.yml` y n8n ya se volvió a levantar.

## Paso 1 — Corre el SQL en el Postgres del robot (solo si no lo corriste)

En tu máquina, desde la carpeta del repo:

    docker exec -i postgres-tac psql -U tac_robot -d tac_cotizador < n8n/sql/001_estado_menu_whatsapp.sql

El usuario es `tac_robot`, el dueño de la base: el rol `postgres` no existe
en este contenedor y `panel_tac` no tiene permiso para crear tablas.
Esto crea la tabla `estado_menu_whatsapp`.

## Paso 2 — Agrega dos variables al n8n (solo si no lo hiciste)

En el archivo `n8n-tac-compose.yml`, dentro de `environment`, agrega:

    TAC_META_WHATSAPP_TOKEN=<el token de WhatsApp>
    TAC_META_PHONE_NUMBER_ID=<el ID del número 961 106 1857>

Los dos valores están en Meta Developers, en tu app, en WhatsApp → API Setup.
No los pegues en el chat. Después vuelve a levantar el contenedor:

    docker compose -f n8n-tac-compose.yml up -d

## Paso 3 — Crea la credencial de Postgres en n8n

En n8n, abre cualquier nodo de Postgres de los flujos nuevos y crea la
credencial (llámala "Postgres TAC"):

- Host: postgres-tac
- Puerto: 5432
- Base de datos: tac_cotizador
- Usuario: panel_tac (el mismo de panel-tac.env)
- Contraseña: la de panel-tac.env

Si la conexión falla con ese usuario, prueba con tac_robot.

## Paso 4 — Importa los 3 flujos (sin activar nada todavía)

En n8n: Workflows → ⋯ → Import from File, y elige los 3 archivos JSON de
`n8n/workflows/` (Mensajes entrantes v2, Menú y Entrada). Los 3 quedan
inactivos al importar: **no actives nada todavía**.

En los nodos de Postgres que te pidan credencial, elige "Postgres TAC".

Después revisa el enlace entre flujos: abre "Mensajes entrantes v2", entra
al nodo "TAC | Llamar al menú" y verifica que apunte al flujo
"TAC | Menú Robot Cotizador". Al importar, n8n le da un número nuevo al
menú, así que si el nodo dice que no lo encuentra, ahí mismo lo eliges
de la lista.

## Paso 5 — Apaga el viejo y prende los nuevos (en este orden)

Este es el paso delicado: el viejo y el nuevo "Mensajes entrantes" usan la
misma ruta del webhook, así que nunca deben estar activos los dos juntos.

1. Primero apaga o archiva el viejo **"TAC | Mensajes entrantes Meta
   WhatsApp"** (el que está activo ahorita). Archivar no lo borra, queda
   guardado por si se necesita.
2. Solo después de eso, activa los 3 nuevos: "Mensajes entrantes v2",
   "Menú Robot Cotizador" y "Entrada de pedidos WhatsApp".
3. El viejo **"TAC | Receptor Meta WhatsApp"** se queda como está, activo:
   es el que atiende la verificación de Meta.
4. La vieja "Entrada de pedidos WhatsApp" (inactiva, ruta de pruebas) se
   puede archivar cuando ya compruebes que el motor nuevo cotiza bien.
   El "Robot Cotizador WhatsApp" de pruebas déjalo inactivo como está.

## Paso 6 — Revisa que el túnel esté arriba

El bot recibe los mensajes por el túnel de Cloudflare. Revisa que esté
corriendo:

    cloudflared tunnel --url http://localhost:5678

Si la dirección del túnel cambió desde la última vez, actualízala en
Meta Developers (la ruta del webhook es la misma: `tac-meta-verificacion`).
También revisa en el panel que el interruptor general esté en Activo: si
no hay ningún renglón de `modo_general` en la base, el flujo lo toma como
pausado y el bot no contesta nada.

## Paso 7 — Prueba desde otro teléfono

Escribe "hola" al 961 106 1857 desde un teléfono que no sea el del negocio.
Debe llegar el menú con las 6 opciones. Prueba también una cotización
(de picado y de tazas) y la opción de piñatas (debe pasar el chat a Karo).

Confirmaciones que hay que ver en vivo:
- 5 tazas prediseñadas deben dar $190 en total (con $114 de anticipo).
- Una cotización de picado personalizado (por ejemplo 30 tiras) debe llegar
  con su total y su anticipo del 60%.
- Después de elegir piñatas, ese chat debe quedar en Karo: si escribes de
  nuevo, el bot ya no debe contestar ese chat.

## Si algo no contesta

1. Mira la pestaña Executions en n8n: ahí se ve en qué nodo se atoró.
2. Revisa que el SQL del paso 1 se haya corrido.
3. Revisa que las dos variables del paso 2 estén en el contenedor.
4. Revisa que los 3 flujos nuevos estén activos y que el viejo "Mensajes
   entrantes" esté apagado o archivado (si los dos están activos, los
   mensajes se procesan dos veces).
5. Revisa que el túnel esté arriba.
6. Revisa en el panel que el chat no esté en Karo y que el general esté activo.
7. Si el menú no se abre al escribir, revisa el enlace del paso 4 (el nodo
   "TAC | Llamar al menú" debe apuntar al flujo del menú).
8. Si la cotización llega vacía o sin total, revisa el nodo "Juntar ruta y
   cotización" del menú y que la "Entrada" esté activa (su ruta es
   `tac-cotizador`).

## Notas

- Los flujos se armaron con los 4 flujos en vivo que exportaste el
  28 de noviembre, no con el respaldo del 19: el Receptor y la Entrada
  están iguales al respaldo, el Robot de pruebas cambió un poco desde
  entonces, y "Mensajes entrantes" no estaba en ese respaldo.
- Versiones de nodo usadas: Webhook 2.2, Code 2, IF 2.2, Merge 3,
  HTTP Request 4.2, Postgres 2.4 y 2.8, Respond to Webhook 1.5,
  Execute Workflow 1 (las de tu n8n 2.48.5). Si al importar n8n dice que
  un nodo no existe, dime.
- La ruta del webhook en Meta no cambia: sigue siendo
  `tac-meta-verificacion`. No hay que tocar nada en Meta Developers,
  salvo la dirección del túnel si cambió.
