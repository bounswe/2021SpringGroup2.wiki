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
* Player: A registered user who participated in a game.
* Sports Field: Location of a sports event.
* Event Page: A page that corresponds to an event and shows details of the event.
* Sports Field Page: A page that corresponds to sports field and shows details of the sports field.
* Analytics: Activity about sports according to age, region and season.


## 1. Functional Requirements

### 1.1. User Requirements

<details>

<summary><b>
1.1.1. Sign Up
</b></summary>
<ul>

**1.1.1.1.** Users shall register to be a registered user.<br>
**1.1.1.2.** Users shall specify their email, password and user name while registering.<br>
**1.1.1.3.** Users shall accept the terms and conditions document to register.<br>
**1.1.1.4.** Users shall fill personal information form while registering.<br>
**1.1.1.5.** Users should select their interests and skills to get suggestions from the system.

</ul>

</details>

<details>

<summary><b>
1.1.2. Sign In
</b></summary>
<ul>

  **1.1.2.1.** Registered users shall enter their email or user name and password to sign in.

</ul>

</details>

<details>

<summary><b>
1.1.3. Registered Users
</b></summary>
<ul>

  **1.1.3.1.** Registered users shall have a personal profile page.<br>
  **1.1.3.2.** Registered users should edit their profile page according to their interests and skills.<br>
  **1.1.3.3.** Registered users should be able to edit their profile page and password.

</ul>

</details>

<details>
<summary><b>
1.1.4. Guests
</b></summary>
<ul>

  **1.1.4.1.** Guests shall be able to view events list.<br>
  **1.1.4.2.** Guests shall be able to view event pages.<br>
  **1.1.4.3.** Guests shall not be able to participate any event.

</ul>

</details>

<details>

<summary><b>
1.1.5. View Events
</b></summary>
<ul>

  **1.1.5.1.** All users shall be able to list all events on the events page.<br>
  **1.1.5.2.** All users shall be able to filter events according to type of sport, location, badges.<br>
  **1.1.5.3.** Registered users shall be able to see the list of events filtered by his/her interests and skills.<br>
  **1.1.5.4.** All users shall be able to see the event pages that includes event creator, location, participants and badges.<br>
  **1.1.5.5.** All users shall be able to see the profile pages of the event participants.<br>
  **1.1.5.6.** All users shall be able to see sports field pages of the event.<br>
  **1.1.5.7.** Registered users shall be able to apply to join an event.<br>
  **1.1.5.8.** Registered users shall be able to give badges to players.<br>
  **1.1.5.9.** Registered users shall be able to tag customizable badges with semantic tags from Wikidata.<br>
  **1.1.5.10.** All users shall be able to see the analytics of any player, event creator or sports field.<br>

</ul>

</details>

<details>

<summary><b>
1.1.6. Manage Events
</b></summary>
<ul>

  **1.1.6.1.** Registered users shall be able to create events.<br>
  **1.1.6.2.** Event creators shall be able to select the type of sports events.<br>
  **1.1.6.3.** Event creators shall be able to specify events in terms of its characteristics.<br>
  **1.1.6.4.** Event creators shall be able to manage location and type of sports events.<br>
  **1.1.6.5.** Event creators shall be able to select participants.<br>
  **1.1.6.6.** All participants shall be informed whether he/she is selected.<br>
  **1.1.6.7.** Event creators shall report game results.<br>

</ul>

</details>

<details>
  <summary><b>1.2. System Requirements</b>
</summary>

<ul>

<details>
  <summary><b>1.2.1 Sign Up</b>
</summary>

<ul>

**1.2.1.1.** System shall provide registration through Google and Facebook besides regular signup.  
**1.2.1.2.** System shall ask for username, email and password for regular signup.  
**1.2.1.3.** System shall send verification mail after regular signup.  
**1.2.1.4.** System shall redirect users to profile creation page immediately after signup.  
**1.2.1.5.** System will not allow to sign up with same e-mail more than once at the same time. 
 
</ul>

</details>

<details>
  <summary><b>1.2.2 Sign In</b>
</summary>

<ul>

**1.2.2.1.** System shall allow users to sign in with Google, Facebook or email/username.  
**1.2.2.2.** System will allow users to logout by clicking a button.  

</ul>

</details>

<details>
  <summary><b>1.2.3 User Types</b>
</summary>

<ul>

**1.2.3.1.** Banned User  
**1.2.3.2.** Regular User  
**1.2.3.3.** Administrator  

</ul>

</details>

<details>
  <summary><b>1.2.4 User Profile</b>
</summary>

<ul>

**1.2.4.1.** System shall ask user their interests and skills while creating profile  
**1.2.4.2.** Interests and skills shall be updated according to games registered to system by admins  
**1.2.4.3.** System should allow users to give point or attributes to each other anonymously, so users can have foreknowledge about other people.  

</ul>

</details>

<details>
  <summary><b>1.2.5 Events</b>
</summary>

<ul>

**1.2.5.1.** System shall notify users for any related event happening around.  
**1.2.5.2.** System should recommend sports events to the users according to their interests.  
**1.2.5.3.** System shall send emails and push notifications when a registered event approaches.  
**1.2.5.4.** System shall allow only event creators to create events.  
**1.2.5.5.** System shall allow event creators to specify needed number of player, location of event,
event time, skills of participants, age of participants.  
**1.2.5.6.** Users shall be notified if some people withdraw from an event after the event is signed as full. (Both registered users and users signed as want to attend but can’t register because of capacity)  
**1.2.5.7** Events with needed users registered shall be signed as full, so other people can filter them.  

</ul>

</details>

<details>
  <summary><b>1.2.6 Searching</b>
</summary>

<ul>

<details>
  <summary><b>1.2.6.1 Event Search</b>
</summary>

<ul>

**1.2.6.1.1.** Events shall be filtered by user according to event type.  
**1.2.6.1.2.** Events shall be filtered by user according to appropriate age range.  
**1.2.6.1.3.** Events shall be filtered by user according to location.  
**1.2.6.1.4.** Events shall be filtered by user according to skill levels of attendees.  
**1.2.6.1.5.** Events shall be filtered by user according to current ratings of events.  
**1.2.6.1.6.** Events shall be filtered by user according to full or searching for player.  
**1.2.6.1.7.** Events shall be sorted with respect to name.  
**1.2.6.1.8.** Events shall be sorted with respect to time.  
**1.2.6.1.9.** Events shall be sorted with respect to location (e.g. from closer events to far away ones)  
**1.2.6.1.10.** Events with needed users registered shall be signed as full, so other people can filter them.  

</ul>

</details>

<details>
  <summary><b>1.2.6.2 User Search</b>
</summary>

<ul>

**1.2.6.2.1.** Users shall be filtered with their ages.  
**1.2.6.2.2.** Users shall be filtered with their skills.  
**1.2.6.2.3.** Users shall be filtered with their interested sports.  
**1.2.6.2.4.** Users shall be filtered with their ratings.  
**1.2.6.2.5.** Users shall be filtered with their locations.  
**1.2.6.2.6.** Users shall be sorted with their names.  
**1.2.6.2.7.** Users shall be sorted with their ages.  
**1.2.6.2.8.** Users shall be sorted with their locations ( from close to far away).  
**1.2.6.2.9.** Users shall be sorted with their ratings.  

</ul>

</details>

</ul>

</details>

<details>
  <summary><b>1.2.7 Sport Equipment Recommendations</b>
</summary>

<ul>

**1.2.7.1.** System shall recommend some websites to the users for their requirement needs.  
**1.2.7.2.** System should allow users to rate sport equipment websites.  
**1.2.7.3.** System shall allow filtering and sorting these equipment websites according to the name of the website.  
**1.2.7.4.** System shall allow filtering and sorting these equipment websites according to name of sport.  
**1.2.7.5.** System shall allow filtering and sorting these equipment websites according to user ratings.  

</ul>

</details>

<details>
  <summary><b>1.2.8 Reporting</b>
</summary>

<ul>

**1.2.8.1.** System shall allow users to report some problems to event creators in the event.  
**1.2.8.2.** System shall allow users to report some bugs to administrators.  
**1.2.8.3.** System shall allow users to report some users for misusage.  

</ul>

</details>

<details>
  <summary><b>1.2.9 GUI</b>
</summary>

<ul>

**1.2.9.1.** System shall allow users to use functionalities by a categorized sub-menu system.  
**1.2.9.2.** System shall provide several subcategories that namely "main page", "events", "solutions", "contact us" and so on.  
**1.2.9.3.** System shall provide minimized icons and small bars leading non-member users to get their login, signup, and pages which is the subset of all the functionalities. Members can reach their own profile by these buttons.  
**1.2.9.4.** System shall theme colors and they are changeable.  
**1.2.9.5.** System shall provide texts and texts are held block by block, and by moving the mouse scroll animations will be provided to have a better vision.  
**1.2.9.6.** System shall let the buttons which are used frequently are placed in more visible places with bigger sizes.  
**1.2.9.7.** System shall allow the play videos, see images and use the functionalities of some other websites like Youtube without visiting that website.  

</ul>

</details>

<details>
  <summary><b>1.2.10 Security</b>
</summary>

<ul>

**1.2.10.1.** System shall not allow any user to change another user's profile.  
**1.2.10.2.** System shall not allow any user to see another user's hidden profile information.  
**1.2.10.3.** System shall not allow users to have weak passwords.  
**1.2.10.4.** System shall only allow predetermined known file types to be uploaded. (e.g. PNG and JPG for images)  
**1.2.10.5.** System shall use CAPTCHA system while logging in after several unsuccessful attempts.  
**1.2.10.6.** System shall request the computer time of the user.  
**1.2.10.7.** System shall count the failed login attempts and those shall be provided to the user.  
**1.2.10.8.** System shall provide the resetting the password facility by sending a verification code via email or SMS.  
**1.2.10.9.** System shall hide the passwords while typing on password bar.  

</ul>

</details>

<details>
  <summary><b>1.2.11 Other Functionalities</b>
</summary>

<ul>

**1.2.11.1.** System shall provide another forum-like page which is a platform that users can write and share their thoughts. Also they can read texts that other users create.  
**1.2.11.2.** System shall redirect the users to the other websites if necessary by clicking links.  

</ul>

</details>

</ul>

</details>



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






































