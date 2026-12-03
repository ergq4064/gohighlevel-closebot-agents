# Agente IA GoHighLevel: ¿te basta el agente nativo o necesitas CloseBot? Precios por mensaje, límites reales y qué plan elegir (tabla de planes incluida)

GoHighLevel ya trae tres formas de montar un agente IA sin comprar nada aparte, y ninguna es gratis del todo: la capa sin coste cubre agentes, bases de conocimiento y ejecuciones que no llaman al modelo, pero los tokens de los LLM se facturan a la tarifa pública de la API. CloseBot se coloca encima de esa capa y cobra por mensaje: 100 mensajes al mes incluidos en el plan Free, $0.08 por cada mensaje adicional, y 7 días de prueba en cualquier plan de pago antes del primer cobro.

La decisión se reduce a una pregunta. Si lo que necesitas es que un workflow decida, puntúe o enrute, el agente nativo de HighLevel te sobra. Si lo que necesitas es una conversación de venta por SMS o chat que termine agendando en tu calendario real, el agente nativo se queda corto en varios puntos concretos que verás más abajo.

## Lo esencial en 30 segundos

- **Solo quieres una decisión dentro de un workflow** (puntuar un lead, asignar un deal, resumir una llamada): usa la acción AI Agent de Workflow AI. Máximo 10 herramientas por agente, y se factura por tokens más herramientas premium.
- **Quieres varios agentes con lógica visual, ramas condicionales y RAG sobre tus documentos**: Agent Studio. Agentes ilimitados, pagas tokens. Hoy solo publica en Ask AI.
- **Quieres que un agente opere webs sin API** (portales, paneles de terceros): Managed Agents, con 8 a 10 sesiones de navegador en paralelo. El espacio unificado de trabajo sigue en Labs.
- **Vendes o cualificas leads por conversación y quieres agenda real en HighLevel**: ahí entra CloseBot, con conexión OAuth al subaccount y un solo bot para varios clientes.

👉 [Ver los planes de CloseBot y la tarifa por mensaje](https://app.closebot.com/a?fpr=li87)

## Planes de CloseBot: qué incluye cada uno y cuánto cuesta el mensaje

| Plan | Para quién | Mensajes incluidos | Coste del mensaje | Contratar |
| --- | --- | --- | --- | --- |
| **Free** | Negocios pequeños, poco volumen y poca complejidad | 100 al mes, sin coste | $0.08 por mensaje adicional | [Empezar gratis](https://app.closebot.com/a?fpr=li87) |
| **Business** | Negocios con volumen constante que ya viven de las citas | 500 al mes en la base, ampliable pagando más al mes | El exceso se descuenta de la cartera del plan | [Ver el plan Business](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencias que montan agentes para clientes y los revenden | Tarifa plana por mensaje, con el margen que tú fijes | $0.012 por mensaje, re-facturable | [Abrir el plan Agency](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Dos aclaraciones sobre la tabla, porque aquí es donde se lía todo el mundo.

La primera: la cuota mensual base de Business y Agency depende del techo de mensajes que elijas. Subir el techo no solo da más margen, también mejora el precio por bloque, así que la cifra mensual se mueve con tu configuración y aparece en la página de planes. Lo que está fijado son las tarifas por mensaje de la tabla.

La segunda: CloseBot no cubre los costes de tu proveedor de IA con una clave propia. La página de planes lo dice expresamente, no permiten "bring your own key" por motivos de seguridad. Si vienes de la documentación antigua donde se pedía conectar tu clave de OpenAI o Anthropic, ese requisito ya no aplica.

Cualquier plan de pago incluye 7 días de prueba antes del primer cobro. Reembolsos, no hay.

## Qué hace un agente IA en GoHighLevel cuando lo montas con CloseBot

CloseBot se conecta a un subaccount de HighLevel por OAuth y trabaja sobre tres piezas: el **Source** (de dónde nace la conversación, por ejemplo un subaccount conectado), la **Persona** (cómo habla el agente) y el **Job Flow** (qué tiene que conseguir). Juntas forman el agente operativo. Separar esas tres capas permite reutilizar una persona en varios flujos sin reescribir instrucciones.

Con esa estructura conectada, el agente puede:

- Leer y escribir en el CRM: actualizar campos, añadir o quitar tags. Los tags son la pieza más útil del conjunto, porque un tag nuevo dispara los workflows que ya tienes montados en HighLevel.
- Consultar la disponibilidad real del calendario antes de proponer un hueco, en lugar de fiarse de horarios escritos a mano en el prompt.
- Atender varios subaccounts con una sola instancia del bot, sin duplicar el agente por cliente.
- Registrar conversiones con su propio píxel de inteligencia de ventas sobre los sources conectados.
- Funcionar también con HubSpot, no solo con HighLevel.

Sobre la calidad de la conversación hay reseñas públicas de usuarios en G2 que merecen mención porque van en la dirección contraria al entusiasmo habitual. Varios usuarios describen respuestas más naturales que el AI nativo de HighLevel y citan una tasa de reserva del 4% sobre leads que llevaban meses sin responder. En el lado negativo, las mismas reseñas señalan problemas para atribuir reservas entre el bot y el equipo humano, y desconexiones puntuales tras actualizaciones de la API de GoHighLevel. Nada de eso invalida el producto, pero si tu operación depende de saber exactamente qué reserva generó el bot, pruébalo con tus propios datos durante los 7 días.

## Las tres capas de agente IA que ya trae GoHighLevel

Antes de pagar una suscripción conviene saber qué estás dejando sobre la mesa. HighLevel tiene tres productos distintos de agente y se confunden constantemente porque los tres se facturan de forma diferente.

### Agent Studio: el constructor visual de varios agentes

Es un lienzo sin código donde arrastras nodos. Hay dos tipos. El **AI Agent Node** conecta un prompt del LLM con herramientas como búsqueda web, búsqueda en base de conocimiento, generación de contenido o APIs externas. El **Sequential Node** ejecuta acciones deterministas: llamar a una API, validar un formulario, disparar un webhook.

El enrutado condicional vive en las aristas, no en bloques separados. Puedes escribir una expresión como `orderTotal > 500` o dejar que el propio modelo decida por intención. La base de conocimiento admite PDF, CSV, FAQ y sitios web completos, con filtros por fuente, y al modelo solo le llegan los fragmentos recuperados, no el documento entero.

Tiene control de versiones real: cada guardado genera un borrador y publicas a producción con un clic, con vuelta atrás a cualquier versión anterior. Los borradores y las pruebas consumen cuota de sandbox, no tokens facturables.

**El límite que importa:** hoy solo se puede desplegar en Ask AI. Los widgets web y los endpoints de API están anunciados pero no disponibles. Exportar e importar agentes entre subaccounts sigue en el roadmap, así que si trabajas con muchos clientes tendrás que reconstruir a mano.

### Managed Agents: describes el trabajo y el agente se monta

Antes se llamaban Super Agents. Le describes en lenguaje natural el rol, los canales, las bases de conocimiento, qué acciones de CRM puede tocar y cómo debe comportarse, y el sistema genera un borrador con comportamiento, disparadores y acciones. A partir de ahí se afina conversando ("haz que el tono sea más formal").

Lo interesante aquí es **Computer**: cada agente tiene su propio entorno con navegador, y un mismo agente puede correr entre 8 y 10 conversaciones de navegador en paralelo, cada una en su pestaña. Las credenciales de las webs se guardan en el llavero de HighLevel, y existe un botón de Take Control para pasar de agente a humano y volver.

Los disparadores son de evento: tag cambiado, formulario enviado, interfaz de chat, lead form de Facebook, encuesta respondida, además de eventos de calendario, contacto y oportunidad. Para el lead form de Facebook hace falta tener la página conectada y que un administrador acepte los términos de Lead Ads de Meta.

**El límite que importa:** el espacio de trabajo unificado, que junta descubrimiento, pruebas, conversaciones, actividad y configuración en una sola pantalla, está disponible solo a través de Labs. Sin Labs activo sigues en la interfaz anterior. Y las herramientas de Meeting Rooms son de solo lectura: la única escritura permitida es generar el resumen de la primera reunión, que además es gratis para el subaccount.

### La acción AI Agent dentro de Workflow AI

Es la más barata de las tres y la que más se infravalora. Dentro de un workflow cualquiera, añades una acción, buscas "Agent" y escribes instrucciones en lenguaje natural. El agente tiene conciencia completa del CRM: contactos, pipeline, disponibilidad de calendario, historial de oportunidades y campos personalizados, sin mapear variables a mano.

Devuelve texto o JSON con el esquema que definas, así que puedes alimentar directamente un If/Else con algo como `{"qualified": true, "score": 85}`. Tiene memoria de conversación con resumen acumulado por contacto, once plantillas listas (seguimiento de lead de formulario, recuperación de cita no presentada, nurturing de lead de Facebook, reactivación de deals estancados, resumen de transcripción de llamada, entre otras) y registros de ejecución donde ves cada paso de razonamiento del modelo y cada llamada a herramienta con sus entradas y salidas exactas, tokens y estado.

**Los dos límites que importan:** máximo 10 herramientas por agente, y los modelos disponibles son GPT-5.2 y GPT-5.1 en niveles de razonamiento bajo, medio y alto, más GPT-5 Nano para lo más rápido. El valor recomendado por defecto es GPT-5.2 en razonamiento bajo.

## El coste real: son tres facturas distintas, no una

Esta es la parte que casi ningún artículo separa, y es la que decide si el agente nativo te sale gratis o no.

**Agent Studio.** La capa gratuita incluye agentes ilimitados, base de conocimiento y ejecuciones que no son de IA. Pagas solo los tokens del LLM a la tarifa pública de la API. Detalle relevante: únicamente las ejecuciones en producción consumen tokens; los borradores y las pruebas van contra la cuota de sandbox, y tener cinco versiones del mismo agente no multiplica la factura. El consumo se consulta en Ajustes → Facturación → Uso de IA.

**Managed Agents.** El resumen de reuniones generado por el agente es gratis para el subaccount. El resto consume según las acciones y herramientas que ejecute el agente.

**Acción AI Agent de Workflow AI.** Aquí hay dos conceptos que se suman. Primero, tokens: todo el razonamiento y todas las llamadas a herramientas, multiplicado por la tarifa del modelo elegido, bajo la tarifa de modelos externos de IA. Segundo, ejecuciones de herramientas premium: si el agente usa ClickUp, Airtable o Notion, se cobra la misma tarifa por ejecución que ya tienen esas apps como acción suelta del workflow. Las herramientas CRM estándar (enviar SMS, actualizar contacto, añadir tag) no llevan recargo.

**CloseBot.** Se factura por mensaje o segmento. Con el Agent Node y muchas herramientas activadas, el consumo se convierte en coste por tokens y un mismo mensaje puede valer varios segmentos. El almacenamiento de la biblioteca de conocimiento se cobra solo por el tamaño del texto: 1 MB equivale aproximadamente a 1.000 páginas.

Traducido a una regla práctica: "gratis" en HighLevel significa que no pagas por la estructura, no que no pagues nada. Si tu agente razona mucho y llama a herramientas premium, la factura de tokens y ejecuciones puede superar sin drama el coste por mensaje de CloseBot en un volumen bajo o medio.

## Cuándo no necesitas CloseBot

- **Necesitas una sola decisión por lead.** Puntuar un formulario, asignar un deal a la persona correcta, resumir una llamada y crear tareas. La acción AI Agent de Workflow AI lo hace con instrucciones en español y devuelve JSON listo para ramificar. Si no pasas de 10 herramientas, no hay razón para añadir otra suscripción.
- **Solo quieres responder preguntas sobre tu documentación** dentro de Ask AI. Agent Studio con RAG sobre tus PDF, CSV o la web entera cubre ese caso, y las ejecuciones sin IA no cuestan.
- **Necesitas operar portales sin API.** Rellenar formularios de terceros, consultar paneles ajenos, mover datos entre webs que no se hablan. Managed Agents con Computer está diseñado para eso, con 8 a 10 pestañas en paralelo.
- **Tu volumen conversacional es casi cero.** Si no tienes chats ni SMS entrantes que atender, un plan Free de 100 mensajes al mes sería capacidad infrautilizada.

## Cuándo CloseBot resuelve algo que el agente nativo no te da igual

Hay cuatro escenarios donde la capa de conversación marca diferencia.

**Conversación de venta con agenda real.** El agente nativo decide y ejecuta acciones, pero la conversación larga por SMS o chat, con objeciones, seguimiento y cierre en el calendario, es el terreno para el que CloseBot está construido. Consulta la disponibilidad del calendario conectado en lugar de improvisar horarios.

**Varios subaccounts con un solo bot.** Si gestionas diez clientes, mantener diez instancias del mismo agente es trabajo duplicado. Un bot que atiende varios subaccounts cambia el cálculo de horas.

**Agencias que revenden.** El plan Agency está pensado para eso: tarifa plana de $0.012 por mensaje que tú re-facturas con el margen que decidas, portal white label para el cliente, asientos de equipo ilimitados y re-facturación de todos los costes. La cartera del cliente se recarga y te paga a ti; tu cartera paga a CloseBot.

👉 [Ver cómo funciona el plan Agency para revender agentes](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

**Volumen bajo con coste predecible.** Con 100 mensajes gratis al mes y $0.08 por extra, un negocio pequeño sabe exactamente cuánto va a pagar. Eso es difícil de conseguir con facturación por tokens, donde el coste depende de cuánto "piense" el modelo.

## Preguntas frecuentes

**¿Los agentes IA de GoHighLevel son gratis?**
Depende de qué capa uses, y hay que responder las tres por separado. En Agent Studio, los agentes son ilimitados y la base de conocimiento y las ejecuciones no-AI no cuestan; los tokens del LLM se pagan aparte. En la acción AI Agent de Workflow AI pagas tokens más las herramientas premium que use el agente. En Managed Agents, el resumen de reuniones es gratis y el resto consume según las acciones ejecutadas. Ninguna de las tres es "gratis" si el agente razona.

**¿Puedo usar mis propias claves de API de OpenAI o Anthropic?**
En HighLevel sí: Agent Studio tiene variables globales donde guardar claves de API y constantes de entorno para referenciarlas en cualquier punto del flujo. En CloseBot no: la página de planes indica que no permiten "bring your own key" por motivos de seguridad y cumplimiento.

**¿CloseBot tiene prueba gratuita y devoluciones?**
Hay un plan Free permanente con 100 mensajes al mes y $0.08 por mensaje adicional. Cualquier plan de pago incluye 7 días de prueba antes de que te cobren. No hay reembolsos, así que la prueba es el momento de decidir.

**¿Qué pasa si me paso del límite de mensajes?**
En Free, pagas $0.08 por cada mensaje por encima de los 100. En Business, el exceso se descuenta de la cartera del plan, y si te pasas a menudo lo razonable es subir el techo mensual para entrar en mejor precio por bloque. En Agency, cada mensaje cuesta $0.012 y lo re-facturas a tu cliente.

**¿Cuántas herramientas puede usar un agente?**
En la acción AI Agent de Workflow AI, 10 como máximo. En CloseBot, el Agent Node permite añadir muchas más herramientas e instrucciones sin límite de tamaño, pero en ese modo el consumo se factura por tokens convertidos en segmentos.

**¿CloseBot solo funciona con GoHighLevel?**
No. Tiene integración nativa con HighLevel y también con HubSpot.

## Cómo elegir sin equivocarte

Si tu necesidad es una decisión puntual dentro de un workflow, empieza por la acción AI Agent de Workflow AI y no pagues nada más hasta que el límite de 10 herramientas o la falta de conversación te empujen a otra capa.

Si necesitas varios agentes con lógica visual, RAG y control de versiones, monta en Agent Studio y asume que el despliegue hoy se queda en Ask AI.

Si vendes por conversación, trabajas con varios subaccounts o revendes a clientes, el plan que te toca es el de CloseBot, y el nivel lo marca tu volumen: Free por debajo de 100 mensajes al mes, Business cuando el flujo es constante, Agency cuando el agente es parte del servicio que facturas.

Antes de contratar, confirma tres cosas: cuántos mensajes consumes al mes en tu histórico real, si necesitas el Agent Node con muchas herramientas (porque cambia el modelo de facturación), y si vas a re-facturar a clientes, porque el plan Agency tiene una estructura de cartera distinta a la de Business.

👉 [Elegir plan en CloseBot y empezar los 7 días de prueba](https://app.closebot.com/a?fpr=li87)
