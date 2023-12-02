# Semana 7 - Semana 8 (Sprint 3)

# Documentación

## Retrospectiva

El link de la retrospectiva se puede encontrar [**__aquí__**](https://miro.com/app/board/uXjVNLNQyPc=/)

![Captura de pantalla 2023-10-26 a la(s) 5 52 10 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/08419b36-9f30-4165-97a9-f47b1d5e474d)
![Captura de pantalla 2023-11-23 a la(s) 7 02 39 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0f47fc84-fd71-438b-8058-732934289e11)
![Captura de pantalla 2023-11-23 a la(s) 7 02 46 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3b983b04-ffc7-46b1-9a8a-c18ee0bb6bce)

## Cálculo y gráficas de velocidad iteración 2

A continuación, se describe el cálculo y gráfica de velocidad respecto a las historias desarrolladas en el sprint 2

**Historia base (Catálogo de Albumes)**

![Captura de pantalla 2023-11-17 a la(s) 6 35 01 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7663d875-8ce9-4f0f-82f9-c8bb48f4ef72)

**Cálculo de velocidad**

![Captura de pantalla 2023-11-17 a la(s) 6 36 56 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/2d2f8087-fa7c-4a36-a5b2-5284ee360759)

**Estimación de PHUs para las historias de usuario**

![Captura de pantalla 2023-11-24 a la(s) 2 51 53 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/1d74398b-ece4-4485-a075-b35abc995bc5)


**Gráfica de velocidad iteración 2**

![Captura de pantalla 2023-11-24 a la(s) 2 47 14 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/8fd6cbea-ee03-4d9f-a187-fa32c6b22bac)


**Reflexión de la estimación de la iteración 2**

Se mejoro bastante la interfaz gráfica y se ajusto acorde a los mockups que se realizaron en la etapa de Inception, falta mejorar un poco la interfaz gráfica del detalle de los artistas, coleccionistas y álbumes pero en general las historias de usuario que se habían definido desarrollar para la iteración dos fueron cumplidas sin ningún desvío considerable en el cronograma de ejecución.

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

_**COMPLETAR**_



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

* Verificar el correcto funcionamiento de las historias de usuario establecidas para el sprint 3( Crear un álbum, asociar tracks con un álbum, consultar información detallada de un álbum)
 
* Reportar posibles errores en la aplicación móvil de vinilos en el sistema de reporte de incidentes del repositorio del proyecto.

**2.2. Duración de la iteración de pruebas:**  

La iteración de pruebas del sprint 3 tiene una duración de dos semanas y los recursos con los cuales contamos son 4 ingenieros junior y en recursos computacionales 4 computadores de escritorio cuyas especificaciones se describen en la sección de recursos computacionales. En esta iteración cada uno de los ingenieros automatizadores dedicará 2 horas por 4 días a la semana ejecutando las pruebas E2E con la herramienta Espresso y una hora por día explorando la herramienta de Firebase. 

**2.3. Presupuesto de pruebas**

**2.3.1 Recursos Humanos** 

Para la ejecución de las pruebas, nuestro equipo está compuesto por cuatro ingenieros con conocimientos en pruebas de software. Los cuatro miembros han completado el curso de pruebas automatizadas de software, lo que nos ha permitido desarrollar habilidades y adquirir experiencia en el uso de diversas herramientas y tipos de pruebas. 

Adicionalmente, dos de los integrantes del equipo cuentan con experiencia profesional en diferentes lenguajes de programación, incluyendo Kotlin, JavaScript, Java y Python, entre otros.  

Para el sprint 3, cada miembro del equipo contribuirá con 8 horas de trabajo, lo que nos proporciona un total de 32 horas de esfuerzo dedicadas a la ejecución de las pruebas. 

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
| Integración | Pruebas funcionales de caja blanca | Manuales | Verificar el correcto funcionamiento de las historias de usuario establecidas para el sprint 3(Consultar información detallada de un álbum, asociar tracks con un álbum, crear un álbum) 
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

* Iteración 3

    * Carga del APK listo para la instalación. 

    * Desarrollo de las historias de usuario 'Consultar información detallada de un álbum', 'Asociar tracks con álbum' y 'Crear un álbum'. 

    * Ajustes diseño arquitectónico si es el caso.

    * Definición de la estrategia de pruebas. 


<img width="1316" alt="Captura de pantalla 2023-12-01 a la(s) 8 11 11 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/98715bdd-c44e-45cb-8fea-a4a30d35091b">


**3. Ejecución de pruebas**

A continuación se describen los códigos que se ejecutaron usando Espresso para validar el listado de álbumes, coleccionistas, artistas, detalle de los artistas, detalle de los coleccionistas, detalle de los álbumes, asociar tracks con un álbum y crear un álbum.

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

* **Test historia de usuario detalle de álbum**

```
public class AlbumDetailTest {
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void testAlbumDetail() {
        // Abre el icono de navegación de la izquierda
        onView(withId(R.id.drawer_layout)).perform(DrawerActions.open());

        // Encontrar y hacer clikc en el elemento que corresponde a los albumes ID nav_home.
        ViewInteraction navSlideshowItem = onView(ViewMatchers.withId(R.id.nav_home))
                .check(ViewAssertions.matches(ViewMatchers.isDisplayed()))
                .perform(ViewActions.click());

        // Haga click en la primera imagen del RecyclerView de Albumes
        onView(withId(R.id.albumRecyclerView))
                .perform(RecyclerViewActions.actionOnItemAtPosition(0,
                        ViewActions.click()));
    }
}
```


* **Test historia de usuario asociar tracks con un álbum**


_**COMPLETAR**_

* **Test historia de usuario crear un álbum**

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class CrearAlbumTest {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityScenarioRule =
            new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void crearAlbumTest() {
        ViewInteraction actionMenuItemView = onView(
                allOf(withId(R.id.action_new_entity), withContentDescription("Crear Album"),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.toolbar),
                                        2),
                                0),
                        isDisplayed()));
        actionMenuItemView.perform(click());

        ViewInteraction textInputEditText = onView(
                allOf(withId(R.id.group_name_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.name),
                                        0),
                                0)));
        textInputEditText.perform(scrollTo(), replaceText("Ivan"), closeSoftKeyboard());

        ViewInteraction textInputEditText2 = onView(
                allOf(withId(R.id.group_cover_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.cover),
                                        0),
                                0)));
        textInputEditText2.perform(scrollTo(), replaceText("testcaratula"), closeSoftKeyboard());

        ViewInteraction textInputEditText3 = onView(
                allOf(withId(R.id.group_date_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.date),
                                        0),
                                0)));
        textInputEditText3.perform(scrollTo(), click());

        ViewInteraction textInputEditText4 = onView(
                allOf(withId(R.id.group_date_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.date),
                                        0),
                                0)));
        textInputEditText4.perform(scrollTo(), click());

        ViewInteraction textInputEditText5 = onView(
                allOf(withId(R.id.group_date_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.date),
                                        0),
                                0)));
        textInputEditText5.perform(scrollTo(), replaceText("29/11/2023"), closeSoftKeyboard());

        ViewInteraction appCompatSpinner = onView(
                allOf(withId(R.id.genre),
                        childAtPosition(
                                allOf(withId(R.id.fragment_new_album),
                                        childAtPosition(
                                                withClassName(is("android.widget.ScrollView")),
                                                0)),
                                4)));
        appCompatSpinner.perform(scrollTo(), click());

        DataInteraction appCompatCheckedTextView = onData(anything())
                .inAdapterView(childAtPosition(
                        withClassName(is("android.widget.PopupWindow$PopupBackgroundView")),
                        0))
                .atPosition(1);
        appCompatCheckedTextView.perform(click());

        ViewInteraction textInputEditText6 = onView(
                allOf(withId(R.id.group_description_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.description),
                                        0),
                                0)));
        textInputEditText6.perform(scrollTo(), click());

        ViewInteraction textInputEditText7 = onView(
                allOf(withId(R.id.group_description_edit_text),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.description),
                                        0),
                                0)));
        textInputEditText7.perform(scrollTo(), replaceText("Test descripcion album"), closeSoftKeyboard());

        ViewInteraction appCompatButton = onView(
                allOf(withId(R.id.create_button), withText("Crear"),
                        childAtPosition(
                                allOf(withId(R.id.fragment_new_album),
                                        childAtPosition(
                                                withClassName(is("android.widget.ScrollView")),
                                                0)),
                                7)));
        appCompatButton.perform(scrollTo(), click());

        ViewInteraction appCompatButton2 = onView(
                allOf(withId(R.id.create_button), withText("Crear"),
                        childAtPosition(
                                allOf(withId(R.id.fragment_new_album),
                                        childAtPosition(
                                                withClassName(is("android.widget.ScrollView")),
                                                0)),
                                7)));
        appCompatButton2.perform(scrollTo(), click());
    }

    private static Matcher<View> childAtPosition(
            final Matcher<View> parentMatcher, final int position) {

        return new TypeSafeMatcher<View>() {
            @Override
            public void describeTo(Description description) {
                description.appendText("Child at position " + position + " in parent ");
                parentMatcher.describeTo(description);
            }

            @Override
            public boolean matchesSafely(View view) {
                ViewParent parent = view.getParent();
                return parent instanceof ViewGroup && parentMatcher.matches(parent)
                        && view.equals(((ViewGroup) parent).getChildAt(position));
            }
        };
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

* **Resultados historia de usuario consultar información detallada de un álbum**


![Captura de pantalla 2023-11-29 a la(s) 10 30 46 a m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/06ee7d0d-02b4-4b65-850d-1327ebbebbf9)

* **Resultados historia de usuario asociar tracks con un álbum**

_**COMPLETAR**_

* **Resultados historia de usuario crear un álbum**

<img width="1556" alt="Captura de pantalla 2023-11-29 a la(s) 10 41 49 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/6644e917-782b-412d-a9ee-cb6fdc5bdb3a">


A continuación se describen los resultados obtenidos ejecutando en **Firebase** pruebas tipo Robo sobre el APK de la aplicación de vinilos.

Los parámetros de entrada que utilizamos para ejecutar las pruebas en Firebase fueron las siguientes:

| Dispositivo | Tiempo | Tipo de prueba | Herramienta Utilizada |
| ------ | ------ | -------------------- | -------------------- |
| Pixel 5 | 5 minutos | Robo | Firebase |

* **Gráfico de rastreo**

_**COMPLETAR**_

* **Video de Pruebas**

_**COMPLETAR**_

* **Rendimiento**

_**COMPLETAR**_


## Reporte Perfilamiento Aplicación Vinilos

Para realizar el perfilamiento de la aplicación se definió el siguiente escenario de exploración.

* **Escenario 1: Listado y detalle de álbumes**

**Paso 1.** Correr un script en Python el cual va a enviar 100 Post Requests al backend con el objetivo de tener un mayor cantidad de registros y evaluar como se comporta la aplicación cuando tiene que leer del backend un gran volumen de información. El script define una imagen por defecto para el cover y se siguen los parámetros establecidos en el backend para que los géneros y el recordLabel sean los permitidos.

**Paso 2.** Ejecutar el profiler desde Android Studio y analizar el consumo de la memoria RAM, CPU y Energía.

**Paso 3.** Ir al menu de álbumes por **tres minutos y treinta segundos** y empezar a realizar scroll para visualizar todos los registros que la aplicación solicite en el backend e igualmente hacer click en varios de los álbumes para ver el detalle. 

* Procedimientos y Resultados Escenario 1

1. Se ejecutó el siguiente script en python para tener un mayor volumen de datos random de álbumes

```
import requests
import json
import random
from datetime import datetime, timedelta

# Base URL
url = "https://web-ivandsanchezc.cloud.okteto.net/albums"

# Common cover URL
cover_url = "https://i.pinimg.com/564x/aa/5f/ed/aa5fed7fac61cc8f41d1e79db917a7cd.jpg"

# List of genres
genres = ["Classical", "Salsa", "Rock", "Folk"]

recordLabel = ["Sony Music", "EMI", "Discos Fuentes", "Elektra", "Fania Records"]

# Function to generate a random release date within a given range
def random_date(start_date, end_date):
    return start_date + timedelta(
        seconds=random.randint(0, int((end_date - start_date).total_seconds()))
    )

# Create 100 random records
for _ in range(100):
    album_name = f"Album_{random.randint(1, 1000)}"
    album_data = {
        "name": album_name,
        "cover": cover_url,
        "releaseDate": random_date(datetime(1970, 1, 1), datetime(2023, 1, 1)).isoformat(),
        "description": f"Description for {album_name}",
        "genre": random.choice(genres),
        "recordLabel": random.choice(recordLabel)
    }

    # Make a POST request
    response = requests.post(url, json=album_data)

    # Print the response
    print(response.status_code, response.text)

```

<img width="1116" alt="Captura de pantalla 2023-11-29 a la(s) 4 59 00 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/270f48ed-6fd0-4914-af5d-12aa5f95a6e7">

2. Resultados obtenidos luego de ejecutar el profiler desde Android Studio

A continuación se describe la imagen general del comportamiento de los recursos de CPU, memoria y energía durante el perfilamiento que se hizo en los tres minutos y treinta segundos. En la parte superior de la imagen en los círculos rozados se describen las actividades que se ejecutaron, como era de esperarse basados en el escenario de pruebas definido solo se ejecutó **MainActivity**  y **AlbumDetailActivity**. Al igual que el perfilamiento que se realizó en el sprint 2 se nota un consumo elevado al principio en el recurso de la memoria, sin embargo algo para destacar y que se describe más adelante, es que en este perfilamiento el consumo de memoria **estuvo arriba de 128MB**, lo cual es el doble de memoria que se obtuvo en el escenario de listado de coleccionistas.  

<img width="1342" alt="Captura de pantalla 2023-11-29 a la(s) 6 56 22 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/819d8be6-7dcf-4589-a054-54931e4292ab">

Otro aspecto importante para resaltar comparándolo con el perfilamiento que se realizó en el sprint 2, es que ahora se ve una mayor cantidad de hilos utilizados y con mayor volumen como se describen en las siguientes imágenes, la diferencia se puede haber dado porque en el momento de hacer el perfilamiento del sprint 2 no se habían implementado micro-optimizaciones y las optimizaciones de las corutinas. Al igual que la semana pasada los hilos más importantes son el principal **_movil_misw4203** y el **RenderThread** que tiene como responsabilidad construir la interfaz gráfica. En esta gráfica hay nuevos threads que no se vieron en el perfilamiento anterior como es el caso de los threads **Picasso-Dispatch** y **Picasso-Stats** debido a que en este escenario es necesario utilizar esta librería para el despliegue de las imágenes de los cover, en el escenario anterior para el listado de coleccionistas como el backend no tiene una url con la imagen no era necesario el uso de Picasso y por eso  no se vio el uso de ese Thread en el perfilamiento anterior. Por último otro aspecto importante para destacar es que la CPU tuvo un gran consumo y estuvo en un rango de **95% y 100%** la gran cantidad de tiempo que se realizó el perfilamiento, lo que indica que esta historia de usuario con el volumen que inyectamos al principio del escenario (100 registros) genera un gran impacto en el consumo de la CPU.


![Captura de pantalla 2023-11-29 a la(s) 7 10 23 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3e565f10-5d61-4c2f-b210-bfe910b3478b)

![Captura de pantalla 2023-11-29 a la(s) 7 10 37 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3e50370a-9748-40cc-a389-52bbe4a2bb1b)

El consumo de memoria descrita en el primer minuto describe dos aumentos importantes de memoria que no se habían visualizado con los escenarios realizados en la iteración 2. En este escenario en los primeros 10 segundos alcanzo los **64MB de memoria**, y en los siguientes 15 segundos incremento nuevamente a casi **90MB**, comparándolo con el escenario de listado de artistas se ve un incremento significativo debido a que en ese escenario nunca se supero los **64MB**, demostrando que esta historia de usuario que tiene más detalle especialmente en las imágenes de los álbumes genera que la aplicación de vinilos tenga que hacer un mayor uso de este recurso. La línea horizontal que se ve en la imagen fue el momento que el perfilamiento empezó a grabar el Heap Dump desde el minuto uno.

![Captura de pantalla 2023-11-29 a la(s) 8 03 18 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/784a4cf9-21ef-4be0-a439-15fdf24e9de4)

Organizamos de mayor a menor los objetos que ocupan la mayor cantidad de memoria y se describen en la siguiente imagen.

<img width="1323" alt="Captura de pantalla 2023-11-29 a la(s) 8 16 50 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/44d800aa-bbf5-4aa6-bc60-798fc7d4ab04">

En el consumo de red el aspecto más importante y que se observa claramente en la siguiente gráfica es un pico en el que la aplicación de vinilos recibió 16KB/s y envío 2.3KB/s, esto seguramente en el instante que se abrió la pantalla principal de álbumes y se tuvo que consultar al backend los 100 registros almacenados. 
 
<img width="1641" alt="Captura de pantalla 2023-11-29 a la(s) 8 18 32 p m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/e0a51ebe-8afd-4f14-981a-1d50ab896089">

Para concluir el escenario 1 listado y detalle de álbumes y comparándolo con los resultados anteriores de listado y detalle de coleccionistas, se observa que el hecho que en este escenario el backend devuelva una URL y toque generar la imagen con la librería de Picasso genera un impacto significativo en el consumo de los recursos de CPU y memoria. Los hilos principales de _movil_misw4203 y RenderThread influyen en el consumo de CPU, sin embargo los thread de Picasso vistos en este escenario generan un gran impacto en este recurso. 

## Micro-optimizaciones

_**COMPLETAR**_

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

_**COMPLETAR NUEVAS EVIDENCIAS DE COROUTINES**_

# [APK Semana 7](https://github.com/dhenaotoro/app-movil-misw4203/releases/tag/v1.0.3)

## Reporte de Accesibilidad

Para el reporte de accesibilidad se instaló la aplicación **Accessibility Scanner** y se inicio la grabación pasando por las diferentes vistas de álbumes, artistas, coleccionistas y crear álbum con el objetivo de identificar mejoras en los colores, textos, imágenes, etc y poder hacer la aplicación de vinilos más accesible. A continuación no se describen la totalidad de los hallazgos porque son más de cincuenta, sin embargo se describen tres escenarios que cubren la mayoría de las vistas de la aplicación, las cuales son vista de catálogo de álbumes, detalle de un artista y crear un álbum. 

* **Hallazgos de accesibilidad en la vista de catálogo álbumes**

En la siguiente imagen de álbumes se identificaron 15 sugerencias que se describen a continuación:

<img width="323" alt="Captura de pantalla 2023-11-30 a la(s) 9 14 32 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/251f467a-58a9-453e-8e4e-0c37ce8ccd19">

Sugerencias identificadas por la herramienta **Accessibility Scanner**

<img width="405" alt="Captura de pantalla 2023-11-30 a la(s) 9 19 43 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/9c3d4845-d68f-476a-b776-d02cdc34383c">
<img width="408" alt="Captura de pantalla 2023-11-30 a la(s) 9 19 57 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0e7bac99-18a5-4127-aec3-f9e41eaa5386">
<img width="412" alt="Captura de pantalla 2023-11-30 a la(s) 9 20 09 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/a9579b70-9cc3-4d1a-af69-893b6617238c">
<img width="409" alt="Captura de pantalla 2023-11-30 a la(s) 9 20 22 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/3d27c8f9-ac58-41a8-818a-3370869ae17c">
<img width="406" alt="Captura de pantalla 2023-11-30 a la(s) 9 20 33 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0be8ea7b-ecb8-4223-b1a0-3d1df150c3de">
<img width="411" alt="Captura de pantalla 2023-11-30 a la(s) 9 20 47 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7d4e11b7-4d7c-4fa3-b510-3b051181b0e9">
<img width="407" alt="Captura de pantalla 2023-11-30 a la(s) 9 21 02 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/5d662082-54b7-4d08-bbbf-1bf0dbbc0eef">
<img width="411" alt="Captura de pantalla 2023-11-30 a la(s) 9 21 15 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/70ef160a-0cec-40e2-9082-334763a6bbfa">
<img width="405" alt="Captura de pantalla 2023-11-30 a la(s) 9 21 26 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/2d1972d6-5bc9-4b12-9640-00cf44f0f7e5">
<img width="413" alt="Captura de pantalla 2023-11-30 a la(s) 9 21 39 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/5f45eff0-0dae-4f04-8537-15ea46204c2e">
<img width="404" alt="Captura de pantalla 2023-11-30 a la(s) 9 21 48 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/8c5db214-874c-44eb-b2a2-653844b088c2">

* **Hallazgos de accesibilidad en la vista de detalle de artista**

En la siguiente imagen de detalle de artistas se identificaron cuatro sugerencias que se describen a continuación:

<img width="324" alt="Captura de pantalla 2023-11-30 a la(s) 9 28 06 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/d18df2c5-114a-4a5b-a119-4595c8a8f794">

Sugerencias identificadas por la herramienta **Accessibility Scanner**

<img width="405" alt="Captura de pantalla 2023-11-30 a la(s) 9 32 50 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/53a7011e-eb34-4803-a301-ac7168376390">

<img width="409" alt="Captura de pantalla 2023-11-30 a la(s) 9 32 58 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/e0796758-b03a-4005-a7e0-fac02b8ed2b8">

<img width="407" alt="Captura de pantalla 2023-11-30 a la(s) 9 33 05 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/518434e5-b86c-48ca-886c-7b587cd814f8">

* **Hallazgos de accesibilidad en la vista crear álbum**

En la siguiente imagen de crear álbum se identificaron nueve sugerencias que se describen a continuación:

<img width="319" alt="Captura de pantalla 2023-11-30 a la(s) 9 45 56 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7a8f36a1-84da-453d-8012-020dc64688e9">

Sugerencias identificadas por la herramienta **Accessibility Scanner**

<img width="410" alt="Captura de pantalla 2023-11-30 a la(s) 9 48 01 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/cf4b8bb0-c77a-43ad-92ea-2bd86388712b">
<img width="409" alt="Captura de pantalla 2023-11-30 a la(s) 9 48 13 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/41d55084-0c89-44a4-a061-0cb6a73ec946">
<img width="406" alt="Captura de pantalla 2023-11-30 a la(s) 9 48 26 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/c8a04ec8-ba0a-46a3-8961-07984dbadb7d">
<img width="408" alt="Captura de pantalla 2023-11-30 a la(s) 9 48 38 a m" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0f79b472-0e03-4b03-a39b-c694e2a91c3f">

* **Cambios realizados para mejorar la accesibilidad**

| Antes | Después | Archivo | Línea de código | Resultado |
| ------ | ------ | -------------------- | -------------------- | -------------------- |
| #BBA5FF | #9f80ff | colors.xml | 10 | Se mejora el ratio de contraste de 2.11 a 2.99   |
| #BBA5FF"| #9f80ff | layout_bg.xml | 4 | Se mejora el ratio de contraste de 2.11 a 2.99   |
| viewportHeight y viewportWidth = 24| viewportHeight y viewportWidth = 48 | baseline_more_horiz_24.xml | 2 | El ítem de los tres puntos se coloca más grande en sus dimensiones  |
| layout_height = 43dp| layout_height = 48dp| new_album_form.xml | 82, 106, 130 | La altura de los campos de texto se aumenta |

![Accesibilidad - Moviles - Vinilos](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/5741e73f-2fbb-4f05-a8bd-e2b803ade8ae)


![Copy of Accesibilidad - Moviles - Vinilos](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/1f659c28-29d0-4c5b-a7ec-87345de0a20d)


Muchas de las sugerencias encontradas por Accesibility Scanner respecto a **Text Scalling** no se tuvieron en cuenta debido a que estamos siguiendo las buenas prácticas de utilizar "wrap_content" o "match_parent" y colocar el texto en medida de scalable pixels (sp) como de ve en la siguiente imagen
 
![Captura de pantalla 2023-12-01 a la(s) 8 59 19 a m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/7741d788-de1b-4d76-adbf-f51a5a74b54f)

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

## Evidencia reunión Lunes 20 de Noviembre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 
![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/90f6858e-8b7e-4f9e-98c9-49a46333b79c)

## Implementación de la librería de Coroutines de Kotlin
Se usó esta librería para evitar situaciones relacionadar con ANR's. En este caso la creación de un album también fue vinculada a esta solución, donde la creación del album esta aislada del hilo principal. De esta forma, el hilo principal se encargará de la renderización de la parte visual de la aplicación y la gestión de la aplicación en Android. En su defecto, la creación es una operación que también se realizará de manera asincrona y su resultado será indempotente.

### Evidencia para creacion de un album:

- Código del archivo `CollectorServiceAdapter.kt` (Ver el contenido de la función `getCollectors()` el cual corresponde a una función de tipo suspendido y usa una coroutine a partir de la utilidad suspendCoroutine)
<img width="1440" alt="CollectorServiceAdapter" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/f315e50b-5917-44f6-a3eb-e48205abcf35">

- Código del archivo `CollectorRepository.kt` (Ver el contenido de la función `refreshCollectors()` el cual corresponde a una función de tipo suspendido)
<img width="1440" alt="CollectorRepository" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/cdc8bfa3-2d56-4866-b8a3-f5eac0e7ae17">

- Código del archivo `CollectorViewModel.kt` (Ver las líneas 39 a 51 o el contenido de la función `refreshCollectorsFromNetwork()`, donde se implementa un contexto con Hilos que usan Dispatchers de tipo IO para cargar la lista de coleccionistas)
<img width="1440" alt="CollectorViewModel" src="https://github.com/dhenaotoro/app-movil-misw4203/assets/78186561/71db71c6-8caf-4996-9dd6-a0901d343b0b">

### Resumen de bitácora:

* Prioridad a las tres historias de usuario que hacen falta para poder avanzar con las siguientes tareas (perfilamiento, micro-optimizaciones, memoria, etc).
* Cada miembro del equipo va estudiar principalmente el nuevo tema de está entrega enfocada en accesibilidad.