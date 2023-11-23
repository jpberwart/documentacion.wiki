# Indicaciones principales
1. Todo debe estar implementado en minúscula, sin tilde ni caracteres especiales.
2. Los escrito entre los símbolos **< >** son valores referenciales que deben ser reemplazados por el valor real
3. El precio del producto debe estar sin separador de miles, y en caso de que exista algún decimal, el separador es el punto.

El campo event es el activador, en donde **GARDevent** se utiliza cuando queremos información al momento de realizar una acción como go to, click to action, interactio y **GARDNIevent** //se utiliza cuando queremos rescatar alguna información de la pantalla.

El campo **eventCategory**, permite agrupar los eventos pertenecientes a una seccion. Para ello se definen las siguientes taxonomías (según correspondan). `Ejemplo: planesv2 -(seccion) ** // esto dependerá de la sección del flujo donde me encuentre`

El campo ** eventAction ** está destinado para la acción que se quiera medir en su momento. Para ellos tenemos definidos los siguientes valores:

* **go to**, cuando la acción es un click en un enlace que lleva a otra página
* **click to action**, cuando el click lleva al usuario a una acción (descargar archivo, llenar un formulario, etc.)
* **interaction**, cuando el usuario interactúa con el sitio, como puede ser navegar entre tabs, utilizar un selector.
* **Info**, el evento no está asociado a una acción del usuario como tal, sino que son datos que están asociados a la visualización de la pantalla, de un dashboard por ejemplo.

El campo **eventLabel**, permite identificar el nivel donde se encuentra el usuario en el flujo digital. Describe la acción e incluye el texto de la misma si corresponde. Ejemplo: info desplegable -  ‘<texto tab>’ 

Cuando algún atributo no esté disponible o no corresponda, dejar como “no aplica” (minúsculas)

***


# **Variables principales**
```javascript
journey_name: '<producto>' // (plan | plan nueva linea | plan portabilidad ) 
journey_type: '<describe la instancia en la que se encuentra el usuario>'// (interes | solicitud | transaccion)
journey_name: '<producto>' // (plan | plan nueva linea | plan portabilidad ) 
journey_type: '<describe la instancia en la que se encuentra el usuario>'// (interes | solicitud | transaccion)
journey_name: '<producto>' // (plan | plan nueva linea | plan portabilidad ) 
journey_type: '<describe la instancia en la que se encuentra el usuario>'// (interes | solicitud | transaccion)
journey_name: '<producto>' // (plan | plan nueva linea | plan portabilidad ) 
journey_type: '<describe la instancia en la que se encuentra el usuario>'// (interes | solicitud | transaccion)
```

***


# Ejemplo de Documento

```javascript
window.dataLayer.push({
	'event': 'GARDNIevent',
        'eventCategory': ‘planes - ¿como quieres contratar?‘,
        'eventAction': 'info',
        'eventLabel': 'carga', 
        'origen':'<origen flujo>', // según parámetro de origen en url 
        'segmento': 'po',
        'mercado': 'pe',
        'page_owner': 'publico',
        'eventPlan': '<nombre plan seleccionado>',
        'description': ‘<descripcion plan>’,
        'price': ‘<precio del plan seleccionado oferta>’,
        'plan_subprice': ‘<precio del plan seleccionado normal>’,
        'type_offer': ‘<oferta al contratar plan>’, //ej. 25% dcto exclusivo online
        'form_name': '<nombre formulario>’, //ej. ‘estas solicitando plan 60gb’
        'form_type':'flujo digital',
        'form_step_name': 'plan < paso 0> - <form name> - <visitor_type>',
        'journey_name': ‘plan’,
        'journey_type':'solicitud',
        'visitor_type': 'nuevo cliente',
});
```
