## 01) Requirements Specification
Requirements specification is the elicitation, evaluation and analysis of the system’s objectives, functionalities and constraints to be achieved by a software system. They are important to create a clear understanding of the system and help us build the system as the stakeholder’s request. More information about the requirements of the system can be accessed from the related GitHub repository. 
The requirements of the project are grouped as functional requirements and non-functional requirements. A score of 10 to 50 are given to requirements depending on their importance to the system (50 is highest, 10 is lowest).
1)	**User Roles**
1.	A user shall be able to search a Twitter query by text. (50)
2.	A user shall be able to search a Twitter query by image. (40)
3.	A user shall be able to search tweets by user. (40)
4.	A user shall be able to search tweets by language. (30)
5.	A user shall be able to search tweets by date. (30)
2)	**Functional Requirements**
1.	The application shall let the users to upload an image of a tweet to search. (50)
2.	The application shall search the Twitter API to retrieve results. (50)
3.	The application shall return the related tweets based on the search. (40)
4.	The application shall mark the searched query as hoax if the results don’t match any tweets. (40)
3)	**Non-Functional Requirements**
1.	Java and Spring Boot shall be used as the primary language and framework in the server side to develop the project. (50)
2.	Spring Social Twitter extension can be used as a library to connect to Twitter API. (30)
3.	JavaScript and Vue.js shall be used as the primary language and framework in the client side. (50)
4.	The system shall have REST architecture. (40) 