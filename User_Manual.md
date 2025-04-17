# Manual d’Usuari de l'App de GimnàsPau

[ NO ESTÁ ACABAT. ESTOY EN ELLO ]

Benvingut al manual d’usuari de Gimnàs Pau App, una aplicació pensada per facilitar la gestió d'entrenaments, exercicis i usuaris dins d’un entorn de fitness. Aquest document et guiarà per entendre com funciona el projecte, com executar-lo i com utilitzar-ne les funcionalitats principals.

Aquest document ha estat creat per a la versió 1.0 del projecte i està pensat per a desenvolupar i fer servir l'aplicació des de zero.

## Índex
1. Introducció
2. Requisits
3. Instal·lació
4. Estructura del Projecte
5. Inici de l'Aplicació
6. Funcionalitats Principals
7. Caracteristiques
8. Problemes Comuns i Solucions
9. Contribució i Issues
  10. Contacte

***


## 1. Introducció

L'App del Gimnás Pau és una aplicació d'escriptori desenvolupada en Java amb Swing i Maven que permet:
- Login d’instructors i usuaris.
- Gestió d’usuaris associats a un instructor.
- Creació, edició i eliminació d’entrenaments (Workouts).
- Generació automàtica d’exercicis per a cada entrenament.
- Feedback de l’usuari i visualització d’horaris.

El projecte està desenvolupat amb una arquitectura **MVC** (Model-Vista-Controlador), separant clarament:
- Les dades (Models),
- La lògica de negoci (Services),
- L'accés a dades (DataAccess).

Aquest manual et guiarà pas a pas per instal·lar, executar i utilitzar totes les funcionalitats.

## 2. Requisits

- Java Development Kit (JDK) 11 o superior.
- Apache Maven 3.6+.
- Git.
- Sistema operatiu: Windows, macOS o Linux.

## 3. Instal·lació

1. Clona el repositori:

[ git clone https://github.com/Faisuwu/DI04 ]
[ cd GymManager ]

2. Compila i empaqueta: [ mvn clean package ]

3. Obre l’aplicació: [ java -jar target/GymManager-1.0.jar ]

## 4. Estructura del Projecte

[falta fer]

## 5. Inici de l'Aplicació

En executar el JAR, apareix la finestra de login.

Si no tens usuari, cal crear-ne un a la base de dades o usar-ne un existent (consulta UsuariService).

Login → Menu Principal → Mòduls de Gestió → Tancar Sessió

## 6. Funcionalitats Principals

### Pantalla de Login

- Introdueix usuari i contrasenya.

- Fes clic a Login.

- Si és vàlid, s'obre el Menú Principal.

### Menú Principal

- Botons per gestionar Usuaris, Exercicis, Entrenaments.

- Menú superior amb opcions iguals i accés a Feedback i Horari.

### Gestió d'Usuaris

- Llista d’usuaris associats a l’instructor.

### Gestió d'Entrenaments

- Formulari per crear un nou Workout.

- Validacions de camps obligatoris.

- Generació automàtica d’exercicis.

### Gestió d'Exercicis

- Llista d’exercicis per Workout.

- Edició, eliminació i creació d’exercicis.

### Feedback i Horari

FeedBackPanel permet acceptar requisits i enviar missatge d’informació.

HorariPanel mostra el calendari d’activitats.

## 7. Caracteristiques

- Flux de Navegació amb Animació

La navegació entre panells utilitza un Timer per fer una animació suau. Això millora l’experiència d’usuari. Aixó es fa per [...] (completar)

## 8. Problemes Comuns i Solucions

* Problema | Solució

> Error de compilació -> Mavenmvn clean i comprovar dependències al pom.xml

> Fitxer doc/ no genrat -> Comprovar plugin maven-javadoc-plugin

> Login incorrecte -> Revisar BD i usuari via UsuariService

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
