# Manual d’Usuari de l'App de GimnàsPau

Benvingut al manual d’usuari de Gimnàs Pau App, una aplicació pensada per facilitar la gestió d'entrenaments, exercicis i usuaris dins d’un entorn virtual. Aquest document et guiarà per entendre com funciona el projecte, com executar-lo i com utilitzar-ne les funcionalitats principals.

<img width="403" alt="Captura de pantalla 2025-04-17 a las 8 36 00 p  m" src="https://github.com/user-attachments/assets/de418cab-164b-4d57-b30b-db14993b1266" />

Aquest document ha estat creat per a la versió 1.0 del projecte i està pensat per a desenvolupar i fer servir l'aplicació des de zero.

## Índex
1. Introducció
2. Requisits
3. Instal·lació
4. Estructura del Projecte
5. Inici de l'Aplicació
6. Pantalles i Funcionalitats Principals
7. Caracteristiques
8. Problemes Comuns i Solucions
9. Contribució i Issues
  10. Contacte

***

## 1. Introducció

L'App del Gimnás Pau és una aplicació d'escriptori desenvolupada en Java amb Swing i Maven que permet:
- Login d’instructors i usuaris.
- Gestió d’usuaris associats a un instructor.
- Creació de nous entrenaments (Workouts).
- Creació, edició i eliminació d'exercicis.
- Generació automàtica d’exercicis per a cada entrenament.
- Feedback de l’usuari i visualització d’horaris.

L'aplicació está desenvolupada exclusivament per als usuaris del Gimnás Pau, ubicat a Inca, Illes Balears.

El projecte està desenvolupat amb una arquitectura **MVC** (Model-Vista-Controlador), separant clarament:
- Les dades (Models),
- La lògica d'accés (Services),
- L'accés a dades (DataAccess).

Aquest manual et guiarà pas a pas per instal·lar, executar i utilitzar totes les funcionalitats.

## 2. Requisits

Per editar i executar el codi mitjançant un IDE (NetBeans, Eclipse, IntelliJ..) es necessita:

- Java Development Kit (JDK) 11 o superior.
- Apache Maven 3.6+.
- Github.
- Sistema operatiu: Windows, macOS o Linux.

A continuació les passes d'instalació

## 3. Instal·lació

1. Clona el repositori:

[ git clone https://github.com/Faisuwu/DI04 ]
[ cd DI04 ]

2. Compila i empaqueta: [ mvn clean package ]

3. Pots obrir l’aplicació mitjançant el jar: [ java -jar target/DI04-1.0.jar ] o executar el "MainJFrame".


## 4. Estructura del Projecte

Les classes es divideixen en 4 packages, com es pot observar a la següent imatge:

<img width="253" alt="Captura de pantalla 2025-04-17 a las 8 52 42 p  m" src="https://github.com/user-attachments/assets/338fd1b6-41a2-4fa1-a885-b368ab3357e7" />

A continuació, una descripció de cada package:

### 1. Interfaz

Són totes les classes Java que composen l'interfaç gràfica de l'aplicació. Hi ha 2 JFrames principals, el de Login i el de l'aplicació, seguit de varis JPanels que son les págines secundaries.

JFrames -> 2; MainJFrame, Menu

JPanels -> 8; els restants de l'imatge

### 2. Conection

Són les clases referents a la conexió de la base de dades, el componen:

- BCryptUtils: La classe que gestiona xifrar contrassenyes per validarles a la base de dades
- DataAcces: La classe que gestiona totes les consultes referents a la base de dades

### 3. Model

Les clases que representen les taules de la base de dades mitjançant "Objectes" de Java. Hi ha una per taula relevant de la BBDD:

- Exercici
- Usuari
- Workout

### 4. Service

Els serveis de les clases del Model, que fant d'intermediari per conectarse a la BBDD mitjançant DataAcces

- ExerciciService
- UsuariService
- WorkoutService

## 5. Inici de l'Aplicació

En executar el JAR o el MainJFrame, apareix la finestra de login.
Si no tens usuari, cal crear-ne un a la base de dades o usar-ne un existent.
Per fer Tests de l'aplicació, es pot utilitzar el següent usuari: Correu: "a@b.c" Contrassenya: "string".

L'estructura de l'aplicació és la següent:

Login → Menu Principal → Mòduls de Gestió → Tancar Sessió

## 6. Pantalles i Funcionalitats Principals

### Pantalla d'Inici

És la pantalla que s'obri al executar l'aplicació. Conté el logo i un botó per anar al login.

<img width="403" alt="Captura de pantalla 2025-04-17 a las 8 36 00 p  m" src="https://github.com/user-attachments/assets/dc8c03e3-9507-402d-846b-4248a39a4cc2" />

### Pantalla de Login

La pantalla de validament d'usuaris. Si el login es correcta s'obri el JFrame del Menú.

Pasos per obrir l'aplicació a partir de aqui:

- Introdueix usuari i contrasenya.

- Fes clic a Login.

- Si és vàlid, s'obre el Menú Principal.

<img width="399" alt="Captura de pantalla 2025-04-17 a las 8 36 16 p  m" src="https://github.com/user-attachments/assets/3b041e0c-53a1-473d-9beb-27444606ac70" />

### Menú Principal

És el nexe per anar a totes les págines de l'aplicació. Conté:

- Botons per gestionar Usuaris, Exercicis, Entrenaments i LogOut.

- Menú superior amb les mateixes opcions que es mantenen a totes les págines i accés a Feedback i Horari.

<img width="499" alt="Captura de pantalla 2025-04-17 a las 8 36 31 p  m" src="https://github.com/user-attachments/assets/64dc8834-3615-4528-ac6b-714461682261" />

### Gestió d'Usuaris

La página on surten tots els usuaris. Es bastant simple peró conté:

- Llista d’usuaris associats a l’instructor.

<img width="499" alt="Captura de pantalla 2025-04-17 a las 8 36 41 p  m" src="https://github.com/user-attachments/assets/c2a7ff39-554f-4022-80cb-45d7eccbb138" />

### Gestió d'Entrenaments

La página per gestionar els entrenaments assignats a un usuari. Conté:

- Llista d'Entranaments de l'usuari seleccionat

- Botó per anar al formulari per crear un nou Entrenament.

<img width="499" alt="Captura de pantalla 2025-04-17 a las 8 36 55 p  m" src="https://github.com/user-attachments/assets/71ef3baf-a24e-44ae-a8dc-301d607819c0" />

### Nou Entrenament

La página per afegir un nou entrenament a l'usuari a la base de dades. Conté:

- Formulari per crear un nou Entrenament.

- Validacions de camps obligatoris.

- Generació automàtica d’exercicis.

<img width="496" alt="Captura de pantalla 2025-04-17 a las 8 37 06 p  m" src="https://github.com/user-attachments/assets/040b18ec-a45b-4b77-89c7-1c54be55e693" />

### Gestió d'Exercicis

La página que permet visualitzar els exercicis assignats a un workout. Conté:

- Llista d’exercicis per Workout.

<img width="498" alt="Captura de pantalla 2025-04-17 a las 8 37 22 p  m" src="https://github.com/user-attachments/assets/b41bcd2a-5327-4bb3-b490-672d0dc32392" />

### Accions a un Exercici

La página que permet l'edició, eliminació i creació d’exercicis dintre de la base de dades.
Depenent de si se ha clicat a fer un exercici nou o un existent, els botons de la página canvien.

- Si se fa un nou exercici, només deixa "afegir" ja que no hi ha res per editar o eliminar
- Si se ha clicat un exercici existent, no es por afegir res nou però el formulari estará completat amb les dades de l'exercici, i deixará els botons actius de "Crear" o "Eliminar".

<img width="499" alt="Captura de pantalla 2025-04-17 a las 8 38 09 p  m" src="https://github.com/user-attachments/assets/1e1dd846-f0f1-458b-b528-8a69351c1c17" />

### Feedback

El FeedBackPanel permet enviar missatges de Feedback. Conté un formulari que es pot completar, i per enviar-ho es necesari aceptar els requisits

<img width="498" alt="Captura de pantalla 2025-04-17 a las 8 38 20 p  m" src="https://github.com/user-attachments/assets/38315543-61f2-4cb9-bf7f-7683302ec53d" />

### Horari

HorariPanel mostra el calendari d’activitats properes del gimnás.

<img width="499" alt="Captura de pantalla 2025-04-17 a las 8 38 32 p  m" src="https://github.com/user-attachments/assets/ffac66d6-ae83-4448-892a-29c040d7e72b" />


## 7. Caracteristiques

- Flux de Navegació amb Animació

La navegació entre panells utilitza un Timer per fer una animació suau. Això millora l’experiència d’usuari.

- Gestió de usuaris per a instructors

La aplicació té moltes págines exclusives destinades a la gestió de usuaris per part dels instructors

- Visualització de les teves própies dades

A pesar de que está destinada a la gestió, si fas login amb un usuari que és un client, podrás observar els teus entrenaments i exercicis.

## 8. Problemes Comuns i Solucions

A continuació, els problemes més comuns a l'hora de executar el codi i les seves solucions:

| Problema | Solució |
|----------|---------|
| Error de compilació | Executar `mvn clean` i comprovar dependències al `pom.xml` |
| Fitxer `doc/` no generat | Comprovar el plugin `maven-javadoc-plugin` |
| Login incorrecte | Revisar BBDD i usuari. Provar amb l'usuari de test |

## 9. Contribució i Issues

Per qualsevol dubte o petició de millora, obre un issue al repositori:

* A la secció Issues, fes clic a New issue.
* Explica breument el problema o idea.
* Assigna l’issue si cal a un col·laborador.

### Exemples d’issues:
- Proposta de nova funcionalitat  
- Informe de bug  
- Suggeriment per millorar la interfície 

## 10. Contacte

Qualsevol problema, pregunta o millora es pot consultar obrint un Github issue o sinó, mitjançant un correu electrónic.

Autor: Antoni Maqueda Bestard

Correu: amaqueda@paucasesnovescifp.cat

Repositori: https://github.com/Faisuwu/DI04



Fi del Manual.

***

Gimnás Pau 2025 © | Aplicació de gestió d'entrenaments i exercicis
