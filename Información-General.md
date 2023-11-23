# Indicaciones principales
1. Todo debe estar implementado en minúscula, sin tilde ni caracteres especiales.
2. Los escrito entre los símbolos **“< >” **son valores referenciales que deben ser reemplazados por el valor real
3. El precio del producto debe estar sin separador de miles, y en caso de que exista algún decimal, el separador es el punto.

El campo event es el activador, en donde **GARDevent **se utiliza cuando queremos información al momento de realizar una acción como go to, click to action, interactio y **GARDNIevent **se utiliza cuando queremos rescatar alguna información de la pantalla.

El campo **eventCategory**, permite agrupar los eventos pertenecientes a una seccion. Para ello se definen las siguientes taxonomías (según correspondan). Ejemplo: ** planesv2 - ‘seccion’ ** // esto dependerá de la sección del flujo donde me encuentre

El campo ** eventAction ** está destinado para la acción que se quiera medir en su momento. Para ellos tenemos definidos los siguientes valores:

* **go to**, cuando la acción es un click en un enlace que lleva a otra página
* **click to action**, cuando el click lleva al usuario a una acción (descargar archivo, llenar un formulario, etc.)
* **interaction**, cuando el usuario interactúa con el sitio, como puede ser navegar entre tabs, utilizar un selector.
* **Info**, el evento no está asociado a una acción del usuario como tal, sino que son datos que están asociados a la visualización de la pantalla, de un dashboard por ejemplo.

El campo **eventLabel**, permite identificar el nivel donde se encuentra el usuario en el flujo digital. Describe la acción e incluye el texto de la misma si corresponde. Ejemplo: info desplegable -  ‘<texto tab>’ 

Cuando algún atributo no esté disponible o no corresponda, dejar como “no aplica” (minúsculas)


**Variables principales**

`journey_name ‘<producto>’ (plan | plan nueva linea | plan portabilidad ) `
`journey_type ‘<describe la instancia en la que se encuentra el usuario>’ (interes | solicitud | transaccion).`
`page_type '<tipo de página>' (catalogo | ficha producto | registro | carrito compra | checkout | purchase | error). `
`page_name '<título de la pagina o h1>'`
`origen '<origen del flujo>' (app | mientel | entel). `
`mercado pe`
`segmento po-ss`
`page_owner público`
`eventPlan '<plan seleccionado>' | no aplica.`
`price '<precio plan>' | no aplica.`
`offer_type ‘<oferta plan>’ | no aplica.`
`visitor_type. ‘<tipo de visitante>’ (cliente | nuevo cliente).`
`form_name ‘<nombre del formulario>’ `
`form_type  ‘<tipo de flujo>’ (flujo digital | c2c)`
`form_step_name <numero paso pantalla UX> - <form name> - <visitor_type>', `
`nombre, rut, email, telefono_cliente, direccion, `
`‘<nombre + apellido>’, ‘<rut>’,‘<email>’, ‘<telefono cliente>’, ‘<calle + número>’ (encriptados con base 64). `
`region, comuna, horario '<region>', '<comuna>', '<fecha + horario>'.`
`‘variant2’: ‘<tienda entel>’`
`‘variant3’: ‘<compania anterior> - <plan/prepago>’, // ej. ‘movistar - plan’ o ‘wom - prepago’`
`delivery <tipo de envio> (retiro en tienda | despacho a domicilio)`
`description <descripcion plan> | ‘<datos tercero>’ (nombre-rut-telefono concatenado) | ‘<descripción oferta>’ | no aplica.`
`dimension57 código GTIN o EAN (número internacional de producto).`
`transaction_id número de orden generado por el sistema.`




