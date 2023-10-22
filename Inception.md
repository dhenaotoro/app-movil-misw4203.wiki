## Backlog

| Historia de usuario | Descripción | Puntos de historia de usuario | Resumen | Listado de tareas |
| ------ | ------ | -------------------- | -------------------- | -------------------- |
| HU01 | Consultar catálogo de álbumes | 2 | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan | <ul><li>Consumir servicio que consulta álbumes.</li><li>Construir pantalla para listar los albumes consultados.</li></ul> |
| HU02 | Consultar la información detallada de un álbum | 2 | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él|<ul><li>Consumir servicio que consulta el detalle de un álbum seleccionado.</li><li>Construir pantalla para mostrar: <ol><li>Nombre</li><li>Imagen de caratula</li><li>Fecha de salida del mercado</li><li>Descripción</li><li>Genero</li><li>Casa discográfica</li><li>Listado de tracks.</li><ol></li></ul> |
| HU03 | Consultar el listado de artistas | 2 | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan |<ul><li>Consumir servicio que consulta artistas.</li><li>Construir pantalla para listar los artistas consultados.</li></ul> |
| HU04 | Consultar la información detallada de un artista | 2 | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él |<ul><li>Consumir servicio que consulta el detalle de un artista seleccionado.</li><li>Construir pantalla para mostrar: Nombre, Imagen de artista, Descripción, Si es una banda se muestra fecha de formación, de lo contrario, si es persona, se muestra fecha de nacimiento.</li></ul> |
| HU05 | Consultar listado de coleccionistas | 2 | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese |<ul><li>Consumir servicio que consulta colecciones.</li><li>Construir pantalla para listar los coleccionistas consultados.</li></ul> |
| HU06 | Consultar la información detallada de coleccionista | 2 | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales  | <ul><li>Consumir servicio que consulta el detalle de un coleccionista seleccionado.</li><li>Construir pantalla para mostrar: Imagen del coleccionista, Nombre, Teléfono, Correo y Artistas favoritos.</li></ul> |
| HU07 | Crear un álbum | 5 | Como coleccionista quiero agregar un álbum al listado |<ul><li>Construir pantalla para poder crear un album con campos que permita: <ol><li>Registrar el nombre.</li><li>Seleccionar la imagen que representa el Cover del album.</li><li>Seleccionar la fecha de lanzamiento.</li><li>Seleccionar el género desde un dropdown.</li><li>Seleccionar el sello discográfico desde un dropdown.</li><li>Registrar la descripción del álbum.</li></ol></li><li>Consumir servicio que guarda la información de un album.</li></ul> |
| HU08 | Asociar tracks con un álbum | 3 | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | <ul><li>Consumir servicio para consultar los tracks antes de mostrarlo en el Dropdown de lista de tracks.</li><li>Construir pantalla para asociar un track a un album el cual contiene: <ol><li>Dropdown para seleccionar el track.</li></ol></li><li>Consumir un servicio que permita asociar el track con el album</li></ul> |

_**Nota:** La lista de artistas por album no será incluida para estos 3 sprints debido a que está en la HU15 y no hace parte de las HU comprometidas para estos 3 sprints._

_**Nota:** El backlog también se puede visualizar en el siguiente panel: [aquí](https://github.com/users/dhenaotoro/projects/3/views/1)_

_**Nota:** El tablero kanban con las columnas esperadas (ToDo, Diseño, Implementación, Integración, Pruebas y Done) se puede visualizar en el siguiente panel: [aquí](https://github.com/users/dhenaotoro/projects/3/views/2)_

## Enlace al diseño UX/UI

* Se adjunta el URL con navegabilidad que describen todas las HU, este URL se encuentra [_**aquí**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=283-2897&t=MobMRrrBSjXHsj2k-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=52%3A446&show-proto-sidebar=1)

* Se adjunta la imagen exportada desde Figma donde se describe la navegabilidad de todas las HU.
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/ce198591-a940-4a18-b639-b2640e61fca7)

**Nota:** Los diseños tienen navegabilidad, para iniciar las HU dar click en el menú de hamburguesa en el lado superior derecho.
Esta navegabilidad no esta para todos los componentes de cada imagen, fijarse en el icono del mouse que cambia a un icono de mano indicando que partes son navegables. 

| Historia de usuario | Diseño UX/UI |
| ------ | ------ |
| HU01 | [_**Diseño HU01**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=130-2032&t=ea9HaZ9TZZDO8AVk-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=130%3A2032&show-proto-sidebar=1) |
| HU02 |[_**Diseño HU02**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=147-1752&t=zxDASjhl0GP3fZWh-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=52%3A446)|
| HU03 | [_**Diseño HU03**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?page-id=0%3A1&type=design&node-id=137-2137&viewport=712%2C-1114%2C0.5&t=ymnziHOeeQdGfcpU-1&scaling=min-zoom&starting-point-node-id=52%3A446&show-proto-sidebar=1&mode=design)|
| HU04 | [_**Diseño HU04**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?page-id=0%3A1&type=design&node-id=137-2137&viewport=712%2C-1114%2C0.5&t=ymnziHOeeQdGfcpU-1&scaling=min-zoom&starting-point-node-id=52%3A446&show-proto-sidebar=1&mode=design)|
| HU05 | [_**Diseño HU05**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=129-1497&t=3QafIcvGU8QiU6G6-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=52%3A446&show-proto-sidebar=1)|
| HU06 |[_**Diseño HU06**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=129-1497&t=3QafIcvGU8QiU6G6-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=52%3A446&show-proto-sidebar=1)|
| HU07 | [_**Diseño HU07**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=130-1634&t=ea9HaZ9TZZDO8AVk-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=52%3A446)|
| HU08 | [_**Diseño HU08**_](https://www.figma.com/proto/2BeMovtGRtvIZObjiLRHch/Desarrollo-m%C3%B3vil?type=design&node-id=147-1752&t=zxDASjhl0GP3fZWh-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=52%3A446)|


## Evidencia reunión Lunes 9 de Octubre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 

### Resumen de bitácora:

1. Definimos un contrato con los respectivos acuerdos de trabajo para el equipo de desarrollo de la aplicación Vinilos. 
2. Elegimos las historias de usuario que se van a desarrollar en los próximos 3 Sprint. 
3. Definimos los roles de cada integrante del equipo. 

**_Evidencia de reunión realizada._**
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/83d3cede-a8b9-4d41-b4b0-98af486ed2c4)

## Evidencia reunión Domingo 22 de Octubre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 

### Resumen de bitácora:

De acuerdo a la retroalimentación recibida el día sábado 21 de Octubre a través de un PQR, se hicieron los siguientes ajustes:

* Se incluye el enlace a Figma con navegabilidad a todas las HU.
* Se incluye imagen exportada de Figma donde se describe todas las interacciones de las diferentes pantallas de la aplicación.


![image (3)](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/bc77db00-a120-4ff5-8c81-5f4b71bd4b1c)

<img width="1239" alt="Captura de pantalla 2023-10-22 a la(s) 12 52 45 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/fb8f12a7-da71-4821-96a6-ee5f98a47505">
