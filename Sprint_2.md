# Semana 5 - Semana 6 (Sprint 2)

# Documentación

## Retrospectiva

El link de la retrospectiva se puede encontrar [**__aquí__**](https://miro.com/app/board/uXjVNVsJGYc=/)

![Captura de pantalla 2023-10-26 a la(s) 5 52 10 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/08419b36-9f30-4165-97a9-f47b1d5e474d)

![Captura de pantalla 2023-11-08 a la(s) 7 26 55 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/4242d583-1082-47fd-a1b9-3070b342d2d8)


![Captura de pantalla 2023-11-08 a la(s) 7 26 32 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/f8c2babb-8f18-401b-8fa8-6d60423bb600)

## Cálculo y gráficas de velocidad iteración 1

A continuación, se describe el cálculo y gráfica de velocidad respecto a las historias desarrolladas en el sprint 1

**Historia base (Catálogo de Albumes)**

![Captura de pantalla 2023-11-17 a la(s) 6 35 01 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7663d875-8ce9-4f0f-82f9-c8bb48f4ef72)

**Cálculo de velocidad**

![Captura de pantalla 2023-11-17 a la(s) 6 36 56 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/2d2f8087-fa7c-4a36-a5b2-5284ee360759)

**Gráfica de velocidad iteración 1**

![image (1)](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/53117302-1d04-4ad6-8329-5939730ff392)

**Reflexión de la estimación de la iteración 1**

Seleccionamos como historia de usuario base la consulta del catálogo de álbumes. Posteriormente, calculamos la velocidad del equipo y, durante el desarrollo de la iteración 1, según lo reportado en el tablero, el equipo logro cumplir de manera exitosa con las expectativas establecidas para las historias de usuarios acordadas en el sprint 1, sin evidenciar desviaciones significativas. 

## Diseño arquitectónico del sistema

### Diagrama de clases:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/befe9cd6-3db3-4154-8c5f-55adfec51bdd)

_**Nota:**_ En caso de no visualizarse el diagrama de clases, por favor ir al siguiente [link](https://uniandes-my.sharepoint.com/:i:/r/personal/id_sanchez2_uniandes_edu_co/Documents/Ingenier%C3%ADa%20de%20Software%20Aplicaciones%20M%C3%B3viles/Semana%203/Diagrama%20de%20clases.jpg?csf=1&web=1&e=cWJL2W) para visualizarlo haciendo zoom

### Diagrama de paquetes:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/28d9bef5-5828-47e7-acbb-eb081e18d66a)

### Diagrama de componentes:
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/d33e6a49-6ddd-46b5-9753-6e8b268b4b1e)

### Diagrama de contexto:
![Captura de pantalla 2023-11-05 a la(s) 10 20 30 a m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/680faa43-4862-41fe-bfad-eb42cdb5b0cb)


### Modelo de GUI:

![Vista de GUI - Moviles - Vinilos (2)](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/dbe0d0c5-2c13-46a3-aa61-406e8de629b5)



## Estrategia de pruebas:

**1. Aplicación Bajo Pruebas** 

 **1.1. Nombre Aplicación:** Vinilos  

**1.2. Versión:** 1.0 

**1.3. Descripción:** Aplicación móvil que proporciona a coleccionistas aficionados la posibilidad de comprar o intercambiar discos en vinilo nuevos o usados.  

**1.4. Funcionalidades Core**

* Consultar catálogo de álbumes. 

* Consultar listado de coleccionistas. 

* Consultar listado de artistas. 

* Consultar información detallada de un álbum. 

* Consultar la información detallada de un artista. 

* Consultar información detallada de un coleccionista. 

* Crear un álbum. 

* Asociar tracks con un álbum. 

**1.5. Diagramas de arquitectura**

[**__Ver la sección Diseño arquitectónico del sistema__**](https://github.com/dhenaotoro/app-movil-misw4203/wiki/Sprint_1/_edit#dise%C3%B1o-arquitect%C3%B3nico-del-sistema)

**2. Contexto de la estrategia de pruebas**

**2.1. Objetivos**

* Desarrollar pruebas automatizadas E2E con la herramienta Espresso en la aplicación móvil de vinilos con el propósito de encontrar posibles errores en la aplicación, tener un reporte del rendimiento y realizar capturas de pantalla. 

* Desarrollar pruebas automatizadas tipo Robo con la herramienta Firebase en la aplicación móvil de vinilos con el propósito de encontrar posibles errores en la aplicación. 

* Verificar el correcto funcionamiento de las historias de usuario establecidas para el sprint 2( Consultar listado de artistas, información detallada de un artista, información detallada de un coleccionista)
 
* Reportar posibles errores en la aplicación móvil de vinilos en el sistema de reporte de incidentes del repositorio del proyecto.

**2.2. Duración de la iteración de pruebas:**  

La iteración de pruebas del sprint 2 tiene una duración de dos semanas y los recursos con los cuales contamos son 4 ingenieros junior y en recursos computacionales 4 computadores de escritorio cuyas especificaciones se describen en la sección de recursos computacionales. En esta iteración cada uno de los ingenieros automatizadores dedicará 2 horas por 4 días a la semana ejecutando las pruebas E2E con la herramienta Espresso y una hora por día explorando la herramienta de Firebase. 

**2.3. Presupuesto de pruebas**

**2.3.1 Recursos Humanos** 

Para la ejecución de las pruebas, nuestro equipo está compuesto por cuatro ingenieros con conocimientos en pruebas de software. Los cuatro miembros han completado el curso de pruebas automatizadas de software, lo que nos ha permitido desarrollar habilidades y adquirir experiencia en el uso de diversas herramientas y tipos de pruebas. 

Adicionalmente, dos de los integrantes del equipo cuentan con experiencia profesional en diferentes lenguajes de programación, incluyendo Kotlin, JavaScript, Java y Python, entre otros.  

Para el sprint 2, cada miembro del equipo contribuirá con 8 horas de trabajo, lo que nos proporciona un total de 32 horas de esfuerzo dedicadas a la ejecución de las pruebas. 

**2.3.2 Recursos Computacionales**

Debido a la simplicidad de las primeras historias de usuario que vamos a probar, en las cuales desplegaremos únicamente información de una aplicación que consulta un backend y la muestra en la aplicación móvil, no consideramos necesario adquirir recursos de cómputo externos. Las pruebas se llevarán a cabo desde equipos locales de de los 4 ingenieros automatizadores del equipo, los cuales cuenta con las siguientes características: 

* Sistema Operativo: macOS Ventura 13.6.1 
* Memoria: 16GB
* CPU: Apple M1 Pro

* Sistema Operativo: Windows 10 Professional
* Memoria: 16GB
* CPU: Intel Core i5

**2.3.3. Recursos Económicos para la contratación de servicios/personal** 

No aplica.

**2.4. TNT (Técnicas, Niveles y Tipos) de pruebas**  

A continuación, se describen las técnicas, niveles y tipos de pruebas propuestos para el desarrollo de la estrategia de pruebas.

| Nivel | Tipo | Técnica | Objetivo |
| ------ | ------ | -------------------- | -------------------- |
| Integración | Pruebas funcionales de caja blanca | Manuales | Verificar el correcto funcionamiento de las historias de usuario establecidas para el sprint 2(Consultar listado de artistas, detalle de cada artista y detalle de los coleccionistas) 
| Sistema | Pruebas funcionales de caja negra negativas| Automatizadas | Desarrollar pruebas automatizadas E2E con la herramienta Espresso en la aplicación móvil de vinilos con el propósito de encontrar posibles errores en la aplicación.
| Sistema | Pruebas funcionales de caja negra negativas| Automatizadas | Desarrollar pruebas de reconocimiento tipo Robo con Firebase en la aplicación móvil de vinilos con el propósito de encontrar posibles errores en la aplicación.  

**2.5 Distribución de Esfuerzo**

La distribución de esfuerzo entre los miembros del equipo a lo largo de las primeras 4 semanas se detalla a continuación, se resaltan las actividades más importantes de cada semana y luego el esfuerzo en horas en un diagrama de Gantt: 

* Inception 

    * Creación del repositorio. 

    * Definición de las reglas de trabajo. 

    * Identificación de las 8 historias de usuario que serán abordadas en los próximos 3 sprints. 

    * Desarrollo de prototipos para la aplicación móvil de vinilos. 

    * Realización de una retrospectiva utilizando la metodología Starfish. 

* Iteración 1

    * Carga del APK listo para la instalación. 

    * Desarrollo de las historias de usuario 'Consultar listado de álbumes' y 'Consultar catálogo de coleccionistas'. 

    * Diseño arquitectónico. 

    * Definición de la estrategia de pruebas. 


* Iteración 2

    * Carga del APK listo para la instalación. 

    * Desarrollo de las historias de usuario 'Consultar listado de artistas', 'Consultar la información detallada de un artista' y 'Consultar la información detallada de un coleccionista'. 

    * Ajustes diseño arquitectónico si es el caso.

    * Definición de la estrategia de pruebas. 

<img width="1233" alt="Captura de pantalla 2023-11-12 a la(s) 8 33 56 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3c9be38d-eee4-43dc-88b7-9583303cdc2d">


**3. Ejecución de pruebas**

A continuación se describen los códigos que se ejecutaron usando Espresso para validar el listado de álbumes, coleccionistas y artistas, detalle de los artistas y detalle de los coleccionistas.

* **Test historia de usuario consultar catálogo de álbumes**

```
public class AlbumTest {
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void testAlbumMenuItem() {
        // Abre el icono de navegación de la izquierda
        onView(ViewMatchers.withId(R.id.drawer_layout)).perform(DrawerActions.open());

        // Encontrar y hacer clikc en el elemento que corresponde a los albumes ID nav_home.
        ViewInteraction navSlideshowItem = onView(ViewMatchers.withId(R.id.nav_home))
                .check(ViewAssertions.matches(ViewMatchers.isDisplayed()))
                .perform(ViewActions.click());
    }

}
```

* **Test historia de usuario consultar catálogo de coleccionistas**

```
public class CollectorTest {
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void testCollectorMenuItem() {
        // Abre el icono de navegación de la izquierda
        onView(ViewMatchers.withId(R.id.drawer_layout)).perform(DrawerActions.open());

        // Encontrar y hacer clikc en el elemento que corresponde a los coleccionistas ID nav_slideshow.
        ViewInteraction navSlideshowItem = onView(ViewMatchers.withId(R.id.nav_slideshow))
                .check(ViewAssertions.matches(ViewMatchers.isDisplayed()))
                .perform(ViewActions.click());
    }
}
```

* **Test historia de usuario consultar catálogo de artistas**

```
public class ArtistaTest {
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void testCollectorMenuItem() {
        // Abre el icono de navegación de la izquierda
        onView(ViewMatchers.withId(R.id.drawer_layout)).perform(DrawerActions.open());

        // Encontrar y hacer clikc en el elemento que corresponde a los artistas ID nav_gallery.
        ViewInteraction navSlideshowItem = onView(ViewMatchers.withId(R.id.nav_gallery))
                .check(ViewAssertions.matches(ViewMatchers.isDisplayed()))
                .perform(ViewActions.click());
    }
}

```

* **Test historia de usuario detalle de coleccionista**

```
public class CollectorDetailTest {
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void testCollectorDetail() {
        // Abre el icono de navegación de la izquierda
        onView(withId(R.id.drawer_layout)).perform(DrawerActions.open());

        // Encontrar y hacer clikc en el elemento que corresponde a los coleccionistas ID nav_slideshow.
        ViewInteraction navSlideshowItem = onView(withId(R.id.nav_slideshow))
                .check(ViewAssertions.matches(isDisplayed()))
                .perform(click());

        // Haga click en la primera imagen del RecyclerView de Coleccionistas
        onView(withId(R.id.collectionRecyclerView))
                .perform(RecyclerViewActions.actionOnItemAtPosition(0,
                        ViewActions.click()));
    }
}
```

* **Test historia de usuario detalle de artista**

```
public class ArtistaDetailTest {
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void testArtistaDetail() {
        // Abre el icono de navegación de la izquierda
        onView(withId(R.id.drawer_layout)).perform(DrawerActions.open());

        // Encontrar y hacer clikc en el elemento que corresponde al artista ID nav_slideshow.
        ViewInteraction navSlideshowItem = onView(withId(R.id.nav_gallery))
                .check(ViewAssertions.matches(isDisplayed()))
                .perform(click());

        // Haga click en la primera imagen del RecyclerView de Artistas
        onView(withId(R.id.artistRecyclerView))
                .perform(RecyclerViewActions.actionOnItemAtPosition(0,
                        ViewActions.click()));
    }
}

```

**4. Resultados de pruebas**

* **Resultados historia de usuario consultar catálogo de álbumes**
![Captura de pantalla 2023-11-05 a la(s) 5 11 17 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0092db52-cb27-4230-9963-acdcf109b8c2)


* **Resultados historia de usuario consultar catálogo de coleccionistas**
![Captura de pantalla 2023-11-05 a la(s) 5 09 57 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/850aa457-a69d-4ec6-9ee4-ba8811ad1106)

* **Resultados historia de usuario consultar catálogo de artistas**

<img width="1623" alt="Captura de pantalla 2023-11-12 a la(s) 8 23 26 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7184af2e-ccca-450d-bb33-7f23e0c97348">

* **Resultados historia de usuario detalle coleccionista**

<img width="1607" alt="Captura de pantalla 2023-11-18 a la(s) 8 33 29 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/4ce52600-10f9-438f-b2d8-0dec47c72213">

* **Resultados historia de usuario detalle artista**

<img width="836" alt="Captura de pantalla 2023-11-19 a la(s) 2 47 11 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/40b6e29d-aa2f-48b0-b0cd-a9960ec981c6">


A continuación se describen los resultados obtenidos ejecutando en **Firebase** pruebas tipo Robo sobre el APK de la aplicación de vinilos.

Los parámetros de entrada que utilizamos para ejecutar las pruebas en Firebase fueron las siguientes:

| Dispositivo | Tiempo | Tipo de prueba | Herramienta Utilizada |
| ------ | ------ | -------------------- | -------------------- |
| Pixel 5 | 5 minutos | Robo | Firebase |

* **Gráfico de rastreo**

<img width="655" alt="Captura de pantalla 2023-11-19 a la(s) 7 50 20 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/5be293a1-9942-4bc2-bbfc-3851ee0ee3c4">

![web-build_20231119_b393_redfin-30-en_US-portrait_artifacts_output_sitemap](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/9cf70195-b9b7-4ca5-a8f0-7984f847940a)

* **Video de Pruebas**

El video con los registros realizados por Firebase se pueden observar [**__Aquí__**](https://uniandes-my.sharepoint.com/personal/id_sanchez2_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fid%5Fsanchez2%5Funiandes%5Fedu%5Fco%2FDocuments%2FIngenier%C3%ADa%20de%20Software%20Aplicaciones%20M%C3%B3viles%2FSemana%206%2Fweb%2Dbuild%5F20231119%5Fb393%5Fredfin%2D30%2Den%5FUS%2Dportrait%5Fvideo%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

* **Rendimiento**

<img width="1261" alt="Captura de pantalla 2023-11-19 a la(s) 7 54 49 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/925be7dd-7241-42c4-bd02-4a5bba5dc554">

<img width="1235" alt="Captura de pantalla 2023-11-19 a la(s) 7 54 30 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/d63e6c67-6df4-4f62-9477-7d1ced4a635a">


## Reporte Perfilamiento Aplicación Vinilos

Para realizar el perfilamiento de la aplicación se definieron los siguientes escenarios de exploración.

* **Escenario 1: Listado de Coleccionistas**

**Paso 1.** Correr un script en Python el cual va a enviar varios Post Requests al backend con el objetivo de tener un mayor cantidad de registros y evaluar como se comporta la aplicación cuando tiene que leer del backend un gran volumen de información.

**Paso 2.** Ejecutar el profiler desde Android Studio y analizar el consumo de la memoria RAM, CPU y Energía.

**Paso 3.** Ir al menu de coleccionistas, y por **tres minutos** empezar a realizar scroll para visualizar todos los registros que la aplicación solicite en el backend.

* **Procedimientos y Resultados Escenario 1**

1. Se ejecutó el siguiente script en python para tener un mayor volumen de datos random de coleccionistas

```
import requests
import random
import json

api_url = "http://web-ivandsanchezc.cloud.okteto.net/collectors"

sample_data = {
    "name": "Jaime Andrés Monsalve",
    "telephone": "3102178976",
    "email": "j.monsalve@gmail.com"
}

def generate_random_data():
    random_name = "User" + str(random.randint(1, 1000))
    random_telephone = str(random.randint(1000000000, 9999999999))
    random_email = f"user{random.randint(1, 1000)}@example.com"

    return {
        "name": random_name,
        "telephone": random_telephone,
        "email": random_email
    }

num_records = 1000

for _ in range(num_records):
    random_data = generate_random_data()

    payload = {**sample_data, **random_data}
    response = requests.post(api_url, json=payload)
    print(f"Status Code: {response.status_code}, Response: {response.text}")
```

<img width="967" alt="Captura de pantalla 2023-11-16 a la(s) 5 23 44 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/566d56a1-b6c4-4451-ae7b-259b416a439d">

2. Resultados obtenidos luego de ejecutar el profiler desde Android Studio

Al iniciar la aplicación y el perfilamiento se observa cuando se crea el MainActivity y se evidencia un ligero aumento en el consumo de CPU y memoria, esto debido a la consulta que tiene que realizar la aplicación en el backend de todos los coleccionistas que previamente cargamos con el script de Python.
 
![Captura de pantalla 2023-11-17 a la(s) 1 27 29 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/2b5be196-b024-4cae-94b1-6278aa788958)

Los hilos involucrados que más consumen CPU como se describe en la siguiente imagen es el hilo principal denominado **_movil_misw4203** que interviene de forma paulatina en varios momentos del perfilamiento y en cada interacción siempre genera que el uso de la CPU este por arriba del 50%. El otro hilo que observamos también influye en el uso de la CPU es el denominado **RenderThread** que tiene como responsabilidad construir la interfaz gráfica, por lo tanto para el escenario que estamos probando era de esperarse ver un consumo de este hilo. Por último vemos que el otro Thread que también influye en el consumo y rendimiento de la CPU es el **Jit thread pool** que de acuerdo a la documentación encontrada este hilo es encargado de mejorar el rendimiento de las aplicaciones cuando se tienen tareas concurrentes. 

![Captura de pantalla 2023-11-17 a la(s) 1 38 44 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/9b489938-43d8-49cd-a379-a00493297d7e)

Para el consumo de memoria usada por el código (verde claro) nunca supero los 96 MB, solo se observaron unos picos al principio de la aplicación de un salto de 32MB a 64MB y otra subida que se debió a que empezamos a grabar el Heap Dump, por lo que esos dos incrementos en memoria es algo que se tenía previsto obtener durante el perfilamiento.

![Captura de pantalla 2023-11-17 a la(s) 1 56 40 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/60eedb46-4194-432f-a264-c4bf42401dd8)

En la siguiente imagen se describen los resultados obtenidos relacionados con el número de objetos creados y el tamaño que ocupan en memoria. Se puede observar que los objetos collector y collector fragment son los que más ocuparon memoria durante el escenario de ejecución.

<img width="1342" alt="Captura de pantalla 2023-11-17 a la(s) 2 27 32 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7982add6-c2cb-4dda-9d71-1809d33bdc6e">


Para concluir el escenario 1 de listado de coleccionistas,  a pesar de observarse un ligero aumento en el consumo de CPU y memoria al iniciar la aplicación, estos incrementos se mantuvieron dentro de límites manejables y previsibles. La consulta al backend a pesar que tenía una gran cantidad de registros para cargar los coleccionistas no generó picos excesivos en el consumo de recursos.

Es también importante destacar que el consumo de memoria se mantuvo por debajo de los 96 MB, este comportamiento sugiere que la aplicación no requiere de una gran cantidad de memoria para listar los coleccionistas.

El hilo principal _movil_misw4203 y el RenderThread, que influyen en el consumo de CPU, la observación al respecto es que estos cumplen con sus funciones específicas sin generar un uso excesivo de recursos.

* **Escenario 2: Perfilamiento de las cinco historias de usuario**

**Paso 1.** Ejecutar el profiler desde Android Studio y analizar el consumo de la memoria RAM, CPU y Energía.

**Paso 2.** Ir al menu de álbumes, luego artistas, dar click en varios artistas para mirar el detalle y por último ir al menú de coleccionistas y ver el detalle de varios de ellos. Realizar y repetir estas actividades por tres minutos para analizar el consumo de los recursos de la aplicación.

* **Procedimientos y Resultados Escenario 2**

1. Resultados obtenidos luego de ejecutar el profiler desde Android Studio

En los puntos rojos que se describen en la parte superior de la gráfica se puede observar las diferentes actividades que se ejecutaron durante el perfilamiento, iniciando con la Main Activity, se muestra que en repetidas ocaciones cuando se cambiaba de actividad se paraba la actividad principal e iniciaba las siguientes actividades tales como **ArtistDetailActivity** y **CollectorDetailActivity**. Al igual que el escenario anterior se ve un incremento en los primeros 15 segundos de la memoria, CPU y energía lo cual es algo que se espera cuando se inicia la aplicación. El incremento que se ve en la siguiente imagen en CPU, memoria y energía se debe a que se empezó a capturar desde el profiler el Heap Dump en la memoria.

<img width="1341" alt="Captura de pantalla 2023-11-19 a la(s) 3 27 17 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7c1f3c1d-b029-4a92-b771-d9a26673214d">

En cuanto al consumo de hilos, se puede observar en las siguientes tres imágenes que al igual que en el escenario 1 y como era de esperarse los más involucrados son el hilo principal **_movil_misw4203** y el **RenderThread**, sin embargo en varios pasajes del perfilamiento cuando se cambia de una actividad a otra bastante rápido se ven estos dos hilos trabajando casi de forma concurrente en un período de tiempo bastante corto. Igualmente se ven en poca medida unos threads denominados **Binder** que de acuerdo a la comunicación encontrada permiten la comunicación entre diferentes componentes de la aplicación. También es importante resaltar que al igual que las pruebas ejecutadas en el escenario 1, en ningún momento la CPU se subió más allá del 50%.

![Captura de pantalla 2023-11-19 a la(s) 3 34 31 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/9d3c580d-b910-4a10-8c25-be42f69f1d42)

![Captura de pantalla 2023-11-19 a la(s) 3 35 05 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/1d7bb2f3-245f-4f5d-b161-c2d8e87b723a)

![Captura de pantalla 2023-11-19 a la(s) 3 36 16 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3fe5ba5f-b283-4a33-bdc1-a0a45ef8b685)

El consumo de memoria comparada con el escenario 1 se puede visualizar que en este escenario perfilando el total de la aplicación y recorriendo varias actividades, el consumo de memoria fue más elevado. Se puede observar que no solamente hubo un aumento significativo al momento de iniciar la aplicación pero hubo también varios aumentos significativos al momento de cambiar y visualizar el detalle de varias actividades, en este escenario hubo momentos en que el consumo de memoria llego aproximadamente a los 100MB.

![Captura de pantalla 2023-11-19 a la(s) 3 50 27 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/28c6c0f9-b963-451a-9c01-27ae6d818d68)

En la siguiente imagen se describen los resultados obtenidos relacionados con el número de objetos creados y el tamaño que ocupan en memoria. Se puede observar que los objetos collector y collector fragment tienen un tamaño más alto comparado al escenario 1, pasando de una locación en el objeto Collector de 363 a 368, y ene l collector fragment de 376 a 392.

<img width="1358" alt="Captura de pantalla 2023-11-19 a la(s) 3 59 01 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0841714b-2236-4769-aaeb-eac2dfd7dbe6">

Para concluir, el escenario 2 tuvo un ligero aumento en los recursos, especialmente en la memoria pero manteniendo límites manejables y previsibles y un comportamiento muy similar como era de esperarse al escenario 1 al consumo de los hilos y objetos utilizados. 

## Micro-optimizaciones

Se realizó el lint performance para revisar principalmente las recomendaciones de rendimiento y analizar recursos que no se estén utilizando en la aplicación, el reporte inicial describe 20 warnings que se describen a conitnuación:

<img width="1623" alt="Captura de pantalla 2023-11-19 a la(s) 5 59 00 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/b223ee38-5485-4663-8aef-8d674c7df9b4">

Luego de analizar las recomendaciones de rendimiento de Lint, se borraron varios recursos que no estaban siendo utilizados, no se borraron todos los recursos que salieron en el reporte porque si están siendo referenciados y si se eliminan no se puede ejecutar la aplicación de vinilos, adicionalmente se corrigio el warning de los strings sin uso. A continuación se ve el reporte de Lint luego de realizar los ajustes de rendimiento. Se paso de 20 a 10 warnings.

<img width="871" alt="Captura de pantalla 2023-11-19 a la(s) 6 47 48 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/09ed8bbc-af8b-4672-8f4f-f272102fe44a">

## Implementación de la librería de Coroutines de Kotlin
Se usó esta librería para independizar la consulta de información en forma de lista del hilo principal tanto de los coleccionistas, álbumes y artistas. De esta forma, el hilo principal se encargará de la renderización de la parte visual de la aplicación y la gestión de la aplicación en Android. En su defecto, consultas donde pueden tener resultados de miles o millones como lo son las operaciones GET de álbumes, artistas y coleccionistas requieren del uso de Hilos independientes que gestionen esa responsabilidad de manera independiente y asíncrona.

### Evidencia para coleccionistas:

- Código del archivo `CollectorServiceAdapter.kt` (Ver el contenido de la función `getCollectors()` el cual corresponde a una función de tipo suspendido y usa una coroutine a partir de la utilidad suspendCoroutine)
<img width="1440" alt="CollectorServiceAdapter" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/f315e50b-5917-44f6-a3eb-e48205abcf35">

- Código del archivo `CollectorRepository.kt` (Ver el contenido de la función `refreshCollectors()` el cual corresponde a una función de tipo suspendido)
<img width="1440" alt="CollectorRepository" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/cdc8bfa3-2d56-4866-b8a3-f5eac0e7ae17">

- Código del archivo `CollectorViewModel.kt` (Ver las líneas 39 a 51 o el contenido de la función `refreshCollectorsFromNetwork()`, donde se implementa un contexto con Hilos que usan Dispatchers de tipo IO para cargar la lista de coleccionistas)
<img width="1440" alt="CollectorViewModel" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/71db71c6-8caf-4996-9dd6-a0901d343b0b">

### Evidencia para artistas:
- Código del archivo `ArtistServiceAdapter.kt` (Ver el contenido de la función `getArtists()` el cual corresponde a una función de tipo suspendido y usa una coroutine a partir de la utilidad suspendCoroutine)
<img width="1440" alt="ArtistServiceAdapter" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/75f0a09e-0401-4fe9-bf68-f178276d2861">

- Código del archivo `ArtistRepository.kt` (Ver el contenido de la función `refreshArtists()` el cual corresponde a una función de tipo suspendido)
<img width="1440" alt="ArtistRepository" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/801ca3e9-ff69-468d-8b40-3fe14928fd3a">

- Código del archivo `ArtistViewModel.kt` (Ver el contenido de la función `refreshArtistsFromNetwork()`, donde se implementa un contexto con Hilos que usan Dispatchers de tipo IO para cargar la lista de artistas)
<img width="1440" alt="ArtistViewModel" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/ba40321a-a790-45e3-9623-0b86d6b33013">

### Evidencia para albumes:
- Código del archivo `AlbumServiceAdapter.kt` (Ver el contenido de la función `getAlbums()` el cual corresponde a una función de tipo suspendido y usa una coroutine a partir de la utilidad suspendCoroutine)
<img width="1440" alt="AlbumServiceAdapter" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/3d110ed4-8ee7-45ca-8963-5a1ce3d6fb82">

- Código del archivo `AlbumRepository.kt` (Ver el contenido de la función `refreshAlbums()` el cual corresponde a una función de tipo suspendido)
<img width="1440" alt="AlbumRepository" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/3995649f-4095-43f7-a261-00e2e549a367">

- Código del archivo `AlbumViewModel.kt` (Ver contenido de la función `refreshAlbumsFromNetwork()`, donde se implementa un contexto con Hilos que usan Dispatchers de tipo IO para cargar la lista de álbumes)
<img width="1440" alt="AlbumViewModel" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/1c9717a1-511f-402b-9593-c92015b38194">

## Evidencia reunión Lunes 13 de Noviembre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 

![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3fa0a14a-4285-4fc3-ac7f-7ee49b9a33e1)

### Resumen de bitácora:

* Cada miembro del equipo va a revisar las microoptimizaciones que se pueden realizar el código.
* Proponer escenarios de perfilamiento para la aplicación de móviles.

## Evidencia reunión Lunes 6 de Noviembre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0bf47820-a850-4a84-84a8-bad4483dade6)

### Resumen de bitácora:

* Vamos a empezar con la HU consultar listado de artistas para el sprint 2.
* Cada miembro del equipo debe reforzar los conceptos relacionados con la estrategia de pruebas en aplicaciones móviles.
* Se van arreglar los conflictos que tenemos entre la rama develop y main.




