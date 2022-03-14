# Diagramma delle classi del dominio del problema
A partire dal diagramma delle classi, per ottenere il class diagram del dominio del problema, sono state aggiunte le seguenti responsabilità:
- **User:**
  - registerUser() : Rappresenta l'azione di un utente generico (professore o studente) di registrarsi al sistema.
- **Student:**
  - turnInTest() : Rappresenta l'azione dello studente di eseguire un test;
  - viewTestResult() : Rappresenta l'azione dello studente di visualizzare il risultato di un test, è possibile solo se il professore ha corretto quel test.
- **Professor:**
  - createTest() : Rappresenta l'azione del professore di creare un test;
  - reviseOpenAnswer() : Rappresenta l'azione del professore di correggere una domanda a risposta aperta;
  - createClass() : Rappresenta l'azione del professore di creare una classe;
  - createLecture() : Rappresenta l'azione del professore di creare una lezione.
- **ClosedAnswer:**
  - reviseClosedAnswer() : Rappresenta l'azione del sistema di correggere automaticamente le domande a risposta chiusa.

Inoltre la visibilità della maggior parte degli attributi è stata messa privata, tranne per gli attributi di **User** e **Quiz**, essendo due generalizzazioni. Verrano creati degli appositi "getter & setter" per l'accesso degli attributi.
Infine è stato reso il modello più simile alla realtà aggiungento le composizioni tra **OpenAnswer, ClosedAnswer** e **TestTaken**.

<img width="1349" alt="Schermata 2022-02-05 alle 17 32 26" src="https://user-images.githubusercontent.com/91316353/152650437-59f9b909-1e32-4075-930c-aa1010bbf4e5.png">


# Diagramma di dettaglio delle classi nel dominio della soluzione
Nel diagramma delle soluzioni sono presenti i seguenti package:
- **Model**: In questo package vi sono le classi che abbiamo individuato;
- **DAO**: Qui sono presenti le interfacce per la comunicazione con il database;
- **Database**: E' presente una sola classe, che permette l'accesso e la comunicazione con il database;
- **GUI**: Qui sono presenti tutti i JFrame per l'interfaccia grafica;
- **Controller**: In questo package avremo una sola classe, che si occupa della comunicazione tra l'interfaccia grafica e i dati;
- **PostgreImplementationDAO**: Infine in questo package sono presenti le classi che implementano le interfacce DAO, e che ci permetteranno di comunicare con un database Postgres.

<img width="591" alt="Schermata 2022-03-14 alle 13 29 53" src="https://user-images.githubusercontent.com/91316353/158183192-2843f5b2-53f9-49a1-8933-a59674eaff66.png">

## Model
A partire dal diagramma del dominio del problema, sono stati specificati i tipi ad ogni attributo.

<img width="688" alt="Schermata 2022-03-07 alle 09 26 24" src="https://user-images.githubusercontent.com/91316353/156994956-0e54da80-93ab-48ad-928d-79c268952a15.png">

### Dizionario degli attributi
 Nome Classe | Attributo | Visibilità | Tipo   |
 ----------- | --------- | ---------- | -------|
 Test        | Name      | Private | String |
 Test        | CreationDate | Private | Date | 
 Test        | StartingDateTime | Private | DateTime | 
 Test        | ClosingDateTime | Private | DateTime | 
 Test        | MinScore | Private | float | 
 --  
 Quiz        | Question  | Protected | String |
 -- 
 ClosedQuiz | AnswerA | Private | String | 
 ClosedQuiz | AnswerB | Private | String |
 ClosedQuiz | AnswerC | Private | String | 
 ClosedQuiz | AnswerD | Private | String | 
 ClosedQuiz | RightAnswer | Private | char | 
 ClosedQuiz | ScoreIfRight | Private | float | 
 ClosedQuiz | ScoreIfWrong | Private | float | 
 -- 
 OpenQuiz | MaxScore | Private | float | 
 OpenQuiz | MinScore | Private | float | 
 OpenQuiz | MaxLength | Private | int | 
 -- 
 ClosedAnswer | GivenAnswer | Private | char | 
 ClosedAnswer | Score | Private | float | 
 -- 
 OpenAnswer | GivenAnswer | Private | String | 
 OpenAnswer | Score | Private | float | 
 -- 
 TestTaken | Revised | Private | boolean | 
 TestTaken | Passed | Private | boolean |
 TestTaken | TotalScore | Private | float |
 -- 
 User | FirstName | Protected | String |
 User | LastName | Protected | String |
 User | Email | Protected | String |
 User | Username | Protected | String |
 User | Password | Protected | String |
 -- 
 Student | StudentID | private | String |
 -- 
 Class | Name | Private | String |
 Class | CFU | Private | int |
 Class | Year | Private | int |
 -- 
 Lecture | Title | Private | String |
 Lecture | Link | Private | String |

## Database
In questo package è presente una sola classe, che permette l'accesso e la comunicazione con il database, essa è definita come segue:
### Dizionario degli attributi
 Attributo | Visibilità | Tipo |
 --------- | ---------- | ---- |
 instance | private | static QuizDBConnection |
 conn | private | Connection |
 name | private | String |
 password | private | String |
 url | private | String |
 driver | private | String |

### Dizionario dei metodi
 Metodo | Visibilità | Tipo di ritorno |
 ------ | ---------- | --------------- |
 QuizDBConnection() | public | Costruttore | 
 getConnection() | public | Connection |
 getInstance() | public | static QuizDBConnection |

## GUI

<img width="1088" alt="Schermata 2022-03-14 alle 15 20 18" src="https://user-images.githubusercontent.com/91316353/158191667-945e424a-20d4-4ea8-a02e-17716dfa3a83.png">

## Controller
In questo package avremo una sola classe, che si occupa della comunicazione tra l'interfaccia grafica e i dati, essa è definita come segue:
### Dizionario degli attributi
 Attributo | Visibilità | Tipo |
 --------- | ---------- | ---- |
 user | private | User |
 classDAO | private | ClassDAO |
 closedQuizDAO | private | ClosedQuizDAO |
 openQuizDAO | private | OpenQuizDAO |
 professorDAO | private | ProfessorDAO |
 studentDAO | private | StudentDAO |
 testDAO | private | TestDAO |
 testTakenDAO | private | TestTakenDAO |
 userDAO | private | UserDAO |

### Dizionario dei metodi 
 Metodo | Visibilità | Tipo di ritorno |
 ------ | ---------- | --------------- |
 Controller() | public | Costruttore | 
 logIn(String, String, String) | public | void | 
 userIsNull() | public | boolean | 
 signUpS(String, String, String, String, String) | public | void | 
 signUpP(String, String, String, String, String) | public | void |
 getNSetProfessorClasses() | public |  ArrayList of String |
 getNSetProfessorTests() | public | ArrayList of String |
 getTestString(String) | public | String | 
 getTestStartingDate(String) | public | Date |
 getTestStartingTime(String) | public | Time |
 getCodTestByName(String) | public | String |
 getOpenQuizStrings(String) | public | ArrayList of String | 
 getClosedQuizStrings(String) | public | ArrayList of String | 
 insertTestNQuizzes(TestCreation, String, String) | public | void |
 updateTestNQuizzes(TestCreation, String x 5, float, ArrayList of String x 2) | public | void |
 deleteTestNQuizzes(String) | public | void | 
 getStudentTestsTaken() | public | ArrayList of String |
 getStudentClasses() | public | ArrayList of String |
 updateAccount(String, String, String, String, String, String) | public | void |
 getTestInformations(String) | public | ArrayList of String |

## PostgreImplementationDAO & DAO
In questi packages sono presenti sia le interfacce DAO, che le classi che implementano le interfacce DAO, e che ci permetteranno di comunicare con un database Postgres, esse sono definite come segue:

<img width="769" alt="Schermata 2022-03-14 alle 14 34 51" src="https://user-images.githubusercontent.com/91316353/158183130-d5bd1f69-b539-4556-8b5b-26982dcee1d5.png">

Nel diagramma sono stati omessi getters & setters per aumentare la leggibilità. 

# Sequence diagram (di due funzionalità scelte)
## Login
Dalla schermata di log in è possibile inserire le credenziali (email o username, e password), e selezionare dal toggleButton Student o Professor, poi sarà possibile cliccare il Button Login per poter accedere. Una volta fatto ciò quello che accade è che la GUI controllerà se le credenziali inserite sono valide e, se sono valide, verrà creato un oggetto Home. Dipenderà dal toggleButton se questa Home è una HomeStudent o una HomeProfessor.

<img width="1001" alt="Schermata 2022-03-14 alle 16 29 44" src="https://user-images.githubusercontent.com/91316353/158205885-c68892dc-e237-4a68-b29b-043e3a7b0c3c.png">

## InsertTestAndQuizzes
![Immagine 2022-03-14 162806](https://user-images.githubusercontent.com/93043279/158205529-981e1a2a-9862-4d41-8586-6d9b6d81bd4a.png)
