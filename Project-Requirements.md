## Glossary
* **User:** All people who use this app are users. 

  * **Guest:** Non-registered user.
  * **Registered User:** User who is already registered .
* **Profile Page:** A page that corresponds to a user and shows personal information of the user.
* **Interest:** Interest of a user. Interests help users to filter events that they are interested in. 
* **Skills:** Skills of a user. 
* **Event:** A post in the app that is created by users and corresponding to a sports event in real life.
* **Game:** A sports event that participants are competing each other. (e.g., football)
* **Post Creator:** A user who created an event or equipment post.
* **Event Creator:** A user who created an event. 
* **Participant:** User who participates in an event.
* **Applicant:** User who applies for an event.
* **Badge System:** The badge system is used for specifying events and members.
* **Profile:** A page that includes user information.
* **Player:** A registered user who participated in a game.
* **Sports Field:** Location of a sports event.
* **Event Page:** A page that corresponds to an event and shows details of the event.
* **Sports Field Page:** A page that corresponds to sports field and shows details of the sports field.
* **Analytics:** Activity about sports according to age, region and season.
* **Discussion:** A page connected to posts that allows commenting and discussing about that post.
* **Comments and Answers:** Tools that allows users to communicate and answer their questions.
* **Notification:** A tool that notifies user about specified events.



## 1. Functional Requirements

### 1.1. User Requirements

<ul>

<details>

<summary><b>
1.1.1. Sign Up
</b></summary>
<ul>

**1.1.1.1.** Users shall register to be a registered user.<br>
**1.1.1.2.** Users shall specify their email, password and username while registering.<br>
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

  **1.1.2.1.** Registered users shall enter their email or username and password to sign in.

</ul>

</details>

<details>

<summary><b>
1.1.3. Registered Users
</b></summary>
<ul>

  **1.1.3.1.** Registered users shall have a personal profile page.<br>
  **1.1.3.2.** Registered users should edit their profile page according to their interests and skills.<br>
  **1.1.3.3.** Registered users shall be able to edit their profile page and password.  
  **1.1.3.4.** Registered users shall be able to delete their accounts.   
  **1.1.3.5.** Registered users shall be able to block other users.  
  **1.1.3.6.** Registered users shall not be able to view the profile pages of users who blocked them.  
  **1.1.3.7.** Registered users shall be able to follow other users to be notified about the events they create.   
  **1.1.3.8.** Registered users shall be able to list the users they blocked, they follow and those who follow them.   
  **1.1.3.9.** Registered users shall be able to ask and answer questions on the discussion of any post.<br>
  **1.1.3.10.** Registered users shall be able to give badges to post creator.<br>
  **1.1.3.11.** User should be registered in order to write comments under posts.<br>


</ul>

</details>

<details>
<summary><b>
1.1.4. Guests
</b></summary>
<ul>

  **1.1.4.1.** Guests shall be able to view events list and event pages.<br>
  **1.1.4.2.** Guests shall not be able to participate in any event.
  

</ul>

</details>

<details>

<summary><b>
1.1.5. View Events
</b></summary>
<ul>

  **1.1.5.1.** All users shall be able to list all events on the events page.<br>
  **1.1.5.2.** All users shall be able to filter events according to type of sport, location.<br>
  **1.1.5.3.** Registered users shall be able to see the list of events filtered by his/her interests and skills.<br>
  **1.1.5.4.** All users shall be able to see the event pages that include event creator, location, sports field, applicants, participants and spectators.<br>
  **1.1.5.5.** All users shall be able to see the profile pages of the event creator, applicants, participants and spectators.<br>
  **1.1.5.6.** Registered users shall be able to apply to join an event. <br>
  **1.1.5.7.** Registered users shall be able to give badges to players.<br>
  **1.1.5.8.** All users shall be able to see the analytics of any player, event creator or sports field.<br>


</ul>

</details>

<details>

<summary><b>
1.1.6. View Equipment Posts
</b></summary>
<ul>

  **1.1.6.1.** All users shall be able to list all equipment posts on the events page.<br>
  **1.1.6.2.** All users shall be able to filter equipment posts according to type of sport, location.<br>
  **1.1.6.3.** All users shall be able to see the equipment post pages that include post creator, location, title and content.<br>
  **1.1.6.4.** All users shall be able to see the profile page of the post creator.<br>
  **1.1.6.5.** All users shall be able to see the analytics of post creator.<br>


</ul>

</details>

<details>

<summary><b>
1.1.7. Manage Posts
</b></summary>
<ul>

  **1.1.7.1.** Registered users shall be able to create event and equipment posts.<br>
  **1.1.7.2.** Event creators shall be able to select the type of sports events, manage location and type of sports events.<br>
  **1.1.7.3.** Event creators shall be able to select players among the applicants.<br>
  **1.1.7.4.** All participants shall be informed whether he/she is selected.<br>
  **1.1.7.5.** Event creators shall report game results.<br>
  **1.1.7.6.** Equipment post creators shall be able to edit title and content of their posts.<br>


</ul>

</details>

</ul>

### 1.2. System Requirements

<ul>

<details>
  <summary><b>1.2.1 Sign Up</b>
</summary>

<ul>

**1.2.1.1.** System shall provide registration through Google and Facebook besides regular signup.  
**1.2.1.2.** System shall ask for username, email and password for regular signup.  
**1.2.1.3.** System shall send verification mail after regular signup.  
**1.2.1.4.** System shall redirect users to profile creation page immediately after signup.  
**1.2.1.5.** System shall not allow to sign up with same e-mail more than once at the same time. 
 
</ul>

</details>

<details>
  <summary><b>1.2.2 Sign In</b>
</summary>

<ul>

**1.2.2.1.** System shall allow users to sign in with Google, Facebook or email/username.  
**1.2.2.2.** System shall allow users to logout by clicking a button.  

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

**1.2.5.1.** System should recommend sports events to the users according to their interests.  
**1.2.5.2.** System shall send emails and push notifications when a registered event approaches.  
**1.2.5.3.** System shall allow only event creators to create events.  
**1.2.5.4.** System shall allow event creators to specify needed number of player, location of event,
event time, skills of participants, age of participants.  
**1.2.5.5** Events with needed users registered shall be signed as full, so other people can filter them.  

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

**1.2.6.1.1.** Events shall be filtered by user according to event type, appropriate age range, location, skill levels of attendees, current ratings of events and full or searching for player.  
**1.2.6.1.2.** Events shall be sorted with respect to name, time and location (e.g. from closer events to far away ones).  
**1.2.6.1.3.** Events with needed users registered shall be signed as full, so other people can filter them.  

</ul>

</details>

<details>
  <summary><b>1.2.6.2 User Search</b>
</summary>

<ul>

**1.2.6.2.1.** Users shall be filtered according to their ages, skills and interested sports.  
**1.2.6.2.2.** Users shall be sorted with respect to their names and ages.  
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
**1.2.7.3.** System shall allow filtering and sorting these equipment websites according to the name of the website and name of the sport.
</ul>

</details>

<details>
  <summary><b>1.2.8 Reporting</b>
</summary>

<ul>

**1.2.8.1.** System shall allow users to report some problems to event creators in the event.  
**1.2.8.2.** System should allow users to report some bugs to administrators.  
**1.2.8.3.** System should allow users to report some users for misusage.  

</ul>

</details>

<details>
  <summary><b>1.2.9 GUI</b>
</summary>

<ul>

**1.2.9.1.** System shall allow users to use functionalities by a categorized sub-menu system.  
**1.2.9.2.** System shall provide several subcategories that namely "main page", "events", "solutions", "contact us" and so on.  
**1.2.9.3.** System shall provide minimized icons and small bars leading non-member users to get their login, signup, and pages which is the subset of all the functionalities. Members can reach their own profile by these buttons.  
**1.2.9.4.** System should theme colors and they are changeable.  
**1.2.9.5.** System should provide texts and texts are held block by block, and by moving the mouse scroll animations will be provided to have a better vision.  
**1.2.9.6.** System should let the buttons which are used frequently are placed in more visible places with bigger sizes.  
**1.2.9.7.** System should allow the play videos, see images and use the functionalities of some other websites like Youtube without visiting that website.  

</ul>

</details>

<details>
  <summary><b>1.2.10 Other Functionalities</b>
</summary>

<ul>

**1.2.10.1.** System should provide another forum-like page which is a platform that users can write and share their thoughts. Also they can read texts that other users create.  
**1.2.10.2.** System should redirect the users to the other websites if necessary by clicking links.  

</ul>

</details>


<details>
  <summary><b>1.2.11 Notifications</b>
</summary>

<ul>

**1.2.11.1.** System shall notify users when their player/spectator applications are approved/rejected.  
**1.2.11.2.**  System shall notify users for any related event happening around if they share their locations.   
**1.2.11.3.** Users shall be notified if some people withdraw from an event after the event is signed as full. (Both registered users and users signed as want to attend but can’t register because of capacity)  
**1.2.11.4.** Users shall be notified if the event they applied/selected to be a player/spectator is delayed/cancelled.  
**1.2.11.5.** Users shall be notified when a user follows them.  
**1.2.11.6.** Users shall be notified when a user comments on the discussion page of an event they created.  

</ul>

</details>

<details>
  <summary><b>1.2.12 Badges</b>
</summary>

<ul>

**1.2.12.1.** There shall be badges that are given by the system after some milestones, that are given by the event creators at the end of the event and that are given by the users.   
**1.2.12.2.** There should be badges that indicates bad behavior.  

</ul>

</details>

</ul>

## 2. Non-Functional Requirements

<ul>

<details>
  <summary><b>2.1. Availability</b>
</summary>

<ul>

 **2.1.1.** System shall be available as a web application for modern browsers such as Chrome and Firefox.  
 **2.1.2.** System shall be available for Android based devices.   
 **2.1.3.** English language shall be supported.   

</ul>

</details>

<details>
  <summary><b>2.2. Deployment</b>  
</summary>

<ul>

 **2.2.1.** System should be containerized using [Docker](https://www.docker.com/).  
 **2.2.2.** System should run on an [Amazon EC2](https://aws.amazon.com/tr/ec2/) server.  

</ul>

</details>

<details>
  <summary><b>2.3. Performance</b>
</summary>

<ul>

 **2.3.1.** Response time for any request shall be below 5 seconds.  

</ul>

</details>

<details>
  <summary><b>2.4. Privacy</b>
</summary>

<ul>

 **2.4.1.** All personal data shall be stored and processed according to [KVKK](https://www.kvkk.gov.tr/) and [GDPR](https://gdpr-info.eu/).   
 **2.4.2.** Users shall accept the privacy policy when signing up to the system.  
 **2.4.3.** Users shall be able to choose which of their personal data to be seen publicly.   

</ul>

</details>

<details>
  <summary><b>2.5. Security</b>
</summary>

<ul>

 **2.5.1.** Passwords shall be at least 8 characters long and be a mixture of lowercase characters, uppercase characters and digits.  
 **2.5.2.** Passwords shall be encrypted using [SHA-256](https://en.wikipedia.org/wiki/SHA-2) before storing.  
 **2.5.3.** Users shall verify their login information via email after 3 unsuccessful login attempts.  
 **2.5.4.** All inputs from users shall be checked to prevent SQL injections.  
 **2.5.5.** There shall be a password reset facility that sends a verification code via email or SMS.  
 **2.5.6.** System should only allow predetermined known file types to be uploaded. (e.g. PNG and JPG for images)   
 **2.5.7.** System should hide the passwords while typing on password bar.  

</ul>

</details>

<details>
  <summary><b>2.6. Standards</b>
</summary>

<ul>

 **2.6.1.** System shall follow the standards introduced by [W3C Activity Stream Standard 2.0](https://www.w3.org/TR/activitystreams-core/).  
 **2.6.2.** The semantic taggings should be supported with [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).   

</ul>

</details>

</ul>




