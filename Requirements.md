The system that we are working for needs to satisfy some requirements. These requirements can be split into the two major categories: The system requirements that about the system, and the user requirements which are visible and manageable by users.
## Glossary
* User: All people who use this app are users. 

  * Guest: Non-registered user.
  * Registered User: User who is already registered .
* Profile Page: A page that corresponds to a user and shows personal information of the user.
* Interest: Interest of a user. Interests help users to filter events that they are interested in. 
* Skills: Skills of a user. 
* Event: A post in the app that is created by users and corresponding to a sports event in real life.
* Game: A sports event that participants are competing each other. (e.g., football)
* Event Creator: A user who created an event. 
* Participant: User who participates in an event.
* Badge System: The badge system is used for specifying events and members.
* Profile: A page that includes user information.
* Player: Participant of a game.
* Sports Field: Location of a sports event.


## 1. Functional Requirements

## SYSTEM REQUIREMENTS
1. User data are held in a data structure that contains the all necessary info.
2. User data is consisting of name, address, gender, personal bio, personal ID, skills, interests etc.
3. Events are held in a data structure that contains the all necessary info.
4. Events have the attributes that event ID, event name, participant list, participant ID's, owner list etc.
5. Member types are kept as integer values. Higher values means more privileges. The highest one is the system administrator.


## USER REQUIREMENTS

* SIGN UP
  * Users shall register to be a registered user.
  * Users shall specify their email, password and user name while registering.
  * Users shall accept the terms and conditions document to register.
  * Users shall fill personal information form while registering.
  * Users should select their interests and skills to get suggestions from the system.    

* SIGN IN
  * Registered users shall enter their email or user name and password to sign in.
* REGISTERED USERS
  * Registered users shall have a personal profile page.
  * Registered users should edit their profile page according to their interests and skills.
  * Registered users should be able to edit their profile page and password.

* GUESTS
  * Guests shall be able to view events list.
  * Guests shall be able to view event pages.
  * Guests shall not be able to participate any event.

* VIEW EVENTS
* MANAGE EVENTS
* ANALYTICS

1. Users should be able to register. Non-registered users can use the program with only a subset of complete functions.
2. Users have a personal profile page.
3. Users can specify their profile according to their interests and skills.
4. Users can view potential games according to their interests.
5. Users can search games near a specified region.
6. Events can be created by users. 
7. Users can apply to join an event.
8. Events are managed by their owners and other administrators. To change an event's content, a user must have the privileges on this event.
9. Participants are managed by event owners. Owners can accept or reject the newcomers and inform those about the events.
10. Event creators can choose preset event type while creating, or create a custom event and list its characteristics.
11. Users will receive notifications and recommendations about events, people and other sports related content from the system.
12. Events can be viewed by all users, but only members see the full set of visible contents.
13. The badge system is used for specifying events and members.
14. A reputation system used for evaluating users according to the contributions to the community.
15. Users can give badges to players according to their participation in specific events.
16. Event owners are responsible for reporting results of their events to keep the users informed constantly.
17. Users can share their profile.
18. Users can follow another user.
19. Users can send and receive messages from other users.
20. Users can block other users permanently, which is used for blocking messages, invitations etc. from the blocked user. Only the administrators can ban a user.
21. Players can discuss topics in the forum which is specialized only about the contents of the program.
22. Images and charts can be created by users.

## 2. Non-Functional Requirements
<details>
  <summary><b>2.1. Availability</b>
</summary>

* **2.1.1.** System shall be available as a web application for modern browsers such as Chrome, Firefox, Opera, Microsoft Edge and Safari.  
* **2.1.2.** System shall be available for Android based devices.  
* **2.1.3.** Both English and Turkish characters shall be supported.   
</details>

<details>
  <summary><b>2.2. Deployment</b>  
</summary>

* **2.2.1.** System shall be containerized using Docker.  
* **2.2.2.** System shall run on an Amazon EC2 server.  

</details>

<details>
  <summary><b>2.3. Performance</b>
</summary>

* **2.3.1.** Response time for any request shall be below 5 seconds.  

</details>

<details>
  <summary><b>2.4. Privacy</b>
</summary>

* **2.4.1.** All personal data shall be stored and processed according to KVKK.   
* **2.4.2.** Users shall accept the privacy policy when signing up to the system.

</details>

<details>
  <summary><b>2.5. Security</b>
</summary>

* **2.5.1.** Passwords shall be at least 8 characters long and be a mixture of lowercase characters, uppercase characters and digits.  
* **2.5.2.** Passwords shall be encrypted using SHA-256 before storing.  
* **2.5.3.** Users shall verify their login information via email after 3 unsuccessful login attempts.  
* **2.5.4.** All inputs from users shall be checked to prevent SQL injections.  

</details>

<details>
  <summary><b>2.6. Standards</b>
</summary>

* **2.6.1.** System shall follow the standards introduced by W3C Activity Stream Standard 2.0.  
* **2.6.2.** The semantic taggings should be supported with Wikidata.  

</details>






































