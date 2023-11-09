# Semana 3 - Semana 4 (Sprint 1)

## Retrospectiva

El link de la retrospectiva se puede encontrar [**__aquí__**](https://miro.com/app/board/uXjVNVsJGYc=/)

![Captura de pantalla 2023-10-26 a la(s) 5 52 10 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/08419b36-9f30-4165-97a9-f47b1d5e474d)

![Captura de pantalla 2023-10-26 a la(s) 5 48 07 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/c28e67ea-9ae8-422c-9bb2-a8fd93ff46a0)
![Captura de pantalla 2023-10-26 a la(s) 5 48 38 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/99603a9d-317e-450a-9b8a-ccd89d7fbe1c)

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
![Vista de GUI - Moviles - Vinilos](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/dda0a6a9-348c-49bb-ab4c-f1380c6a1d71)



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

* Desarrollar pruebas automatizadas E2E con la herramienta Espresso en la aplicación móvil de vinilos con el propósito de encontrar posibles errores en la aplicación. 

* Verificar el correcto funcionamiento de las historias de usuario establecidas para el sprint 1( Consultar catálogo de álbumes y Consultar listado de coleccionistas) 
 
* Reportar posibles errores en la aplicación móvil de vinilos en el sistema de reporte de incidentes del repositorio del proyecto.

**2.2. Duración de la iteración de pruebas:**  

La iteración de pruebas del sprint 1 tiene una duración de dos semanas y los recursos con los cuales contamos son 4 ingenieros junior y en recursos computacionales 4 computadores de escritorio cuyas especificaciones se describen en la sección de recursos computacionales. En esta iteración cada uno de los ingenieros automatizadores dedicará 3 horas por 4 días a la semana ejecutando las pruebas E2E con la herramienta Espresso. 

**2.3. Presupuesto de pruebas**

**2.3.1 Recursos Humanos** 

Para la ejecución de las pruebas, nuestro equipo está compuesto por cuatro ingenieros con conocimientos en pruebas de software. Los cuatro miembros han completado el curso de pruebas automatizadas de software, lo que nos ha permitido desarrollar habilidades y adquirir experiencia en el uso de diversas herramientas y tipos de pruebas. 

Adicionalmente, dos de los integrantes del equipo cuentan con experiencia profesional en diferentes lenguajes de programación, incluyendo Kotlin, JavaScript, Java y Python, entre otros.  

Para el sprint 1, cada miembro del equipo contribuirá con 8 horas de trabajo, lo que nos proporciona un total de 32 horas de esfuerzo dedicadas a la ejecución de las pruebas. 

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
| Integración | Pruebas funcionales de caja blanca | Manuales | Verificar el correcto funcionamiento de las historias de usuario establecidas para el sprint 1( Consultar catálogo de álbumes y Consultar listado de coleccionistas) 
| Sistema | Pruebas funcionales de caja negra negativas| Automatizadas | Desarrollar pruebas automatizadas E2E con la herramienta Espresso en la aplicación móvil de vinilos con el propósito de encontrar posibles errores en la aplicación.  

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

![Captura de pantalla 2023-11-05 a la(s) 10 57 55 a m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/2b9c39e4-a65d-40ce-9323-3a30ae76026e)

**3. Ejecución de pruebas**

A continuación se describen los códigos que se ejecutaron usando Espresso para validar el listado de álbumes y coleccionistas.

* Test álbumes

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

* Test coleccionistas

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

**4. Resultados de pruebas**

* Resultados álbumes
![Captura de pantalla 2023-11-05 a la(s) 5 11 17 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/0092db52-cb27-4230-9963-acdcf109b8c2)


* Resultados coleccionistas
![Captura de pantalla 2023-11-05 a la(s) 5 09 57 p m](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/850aa457-a69d-4ec6-9ee4-ba8811ad1106)


## Evidencia reunión Lunes 23 de Octubre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 

### Resumen de bitácora:

* Se revisan las tareas correspondientes a la tercera semana.
* Cada miembro del equipo debe empezar a realizar los tutoriales de la semana para que sirvan de documentación y entrenamiento para el desarrollo de las HU que toca realizar en el sprint 1.
* Se distribuyen las tareas correspondientes entre cada miembro del equipo para empezar a trabajar en esta semana.
* Cada miembro del equipo debe empezar a desplegar el backend en su máquina local. 
* En nuestra reunión de los jueves cada integrante hace un resumen de lo visto en la semana y se discuten las dudas si es el caso.

![image (2)](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/cd52b8bd-049a-43b1-99ff-06281b883cc5)

## Evidencia reunión Lunes 30 de Octubre del 2023

### Participantes: 

- Diego Martin. 
- Iván Sánchez. 
- Sebastian Pineda. 
- Daniel Henao. 

### Resumen de bitácora:

* Vamos a empezar a realizar pair programming para realizar las dos primeras historias de usuario desde el día martes.
* Cada miembro del equipo debe reforzar los conceptos y los patrones que se utilizan en desarrollos de software en móviles antes de llegar a la reunión.
* El grupo se va a enfocar primero en la parte funcional y luego en el diseño


![image](https://github.com/dhenaotoro/app-movil-misw4203/assets/124512110/31eb8f00-aae5-4fdb-8901-c58baa569b4f)
