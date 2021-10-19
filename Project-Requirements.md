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
  **1.1.3.2.** Registered users shall not be blocked by the user to view a user's profile page.<br> 
  **1.1.3.3.** User should be registered in order to write comments under posts.<br>


</ul>

</details>

<details>

<summary><b>
1.1.4. Search
</b></summary>
<ul>

  **1.1.4.1** Registered users shall use the search feature to find users or posts.<br>
  
</ul>

</details>

<details>

<summary><b>
1.1.5. Post
</b></summary>
<ul>

<details>

<summary><b>
1.1.5.1 Event Post
</b></summary>
<ul>

**1.1.5.1.1** Registered users shall enter the values of the event to create an event post.<br>
**1.1.5.1.2** Event creators shall specify the type of sports events, manage location and type of sports events.<br>
**1.1.5.1.3** Event creators shall select the participants among the applicants.<br>
**1.1.5.1.4** Event creators shall report game results along with analytics.<br>
**1.1.5.1.5** Users shall indicate the type of sport and location in order to filter events.<br>
**1.1.5.1.6** Registered users shall specify their interests and skills to be able to get event recommendations.<br>

</ul>

</details>

<details>

<summary><b>
1.1.5.2 Equipment Post
</b></summary>
<ul>

**1.1.5.2.1** Registered users shall enter the values of the equipment to create an equipment post.<br>
**1.1.5.2.2** Registered users shall select the proper post and enter the contents of a comment to enter a comment.<br>
**1.1.5.2.3** Users shall indicate the type of sport and location in order to filter equipments.<br>
**1.1.5.2.4** Registered users shall specify their interests and skills to be able to get equipment recommendations.<br>

</ul>

</details>

</ul>

</details>

<details>

<summary><b>
1.1.6. Notification
</b></summary>
<ul>

**1.1.6.1** Registered users shall select which notifications that they will see.<br>
**1.1.6.2** Registered users shall enable or disable all or a subset of notifications.<br>

</ul>

</details>

</ul>


### 1.2. System Requirements

<ul>

<details>
  <summary><b>1.2.1 Sign Up</b>
</summary>

<ul>

**1.2.1.1.** System shall ask for username, email and password for regular signup.  
**1.2.1.2.** System shall send verification mail after regular signup.  
**1.2.1.3.** System shall redirect users to profile creation page immediately after signup.  
**1.2.1.4.** System shall not allow to sign up with same e-mail more than once at the same time. 
 
</ul>

</details>

<details>
  <summary><b>1.2.2 Sign In</b>
</summary>

<ul>

**1.2.2.1.** System shall allow users to sign in with email/username.  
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
**1.2.4.3.** User profile shall display personal information, skills, badges, followers, followings and post history.<br>
**1.2.4.4.** System shall allow users to edit their profile page and password.<br>
**1.2.4.5.** System shall allow users to delete their profiles.  

</ul>

</details>

<details>
  <summary><b>1.2.5 Events</b>
</summary>

<ul>

**1.2.5.1.** System should recommend sports events to the users according to their interests.  
**1.2.5.2.** System shall send emails and push notifications when a registered event approaches.  
**1.2.5.3.** System shall allow event creators to specify event type, needed number of players, location of event, event time, skills of participants, age range of participants.   
**1.2.5.4** Events with needed users registered shall be signed as full, so other people can filter them.<br>
**1.2.5.5** System shall allow guests to view the events list and individual event pages, without participating in them.<br>
**1.2.5.6** All users shall be allowed to list all events on the events page.<br>
**1.2.5.7** Event pages shall display the event creator, event location, sports field, applicants, participants and spectators of the event.<br>
**1.2.5.8** System shall allow all users to view the profile pages of the event creator, any of the applicants, participants and the spectators.<br>
**1.2.5.9** System shall allow only registered users to apply to events.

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

**1.2.6.1.1.**  Events shall be filtered by user according to event type, appropriate age range, location, date, hours, skill levels of attendees and availability (full or player needed).  
**1.2.6.1.2.** Events shall be sorted with respect to name, time and location (e.g. from closer events to far away ones).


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
  <summary><b>1.2.7 Sport Equipment Post </b>
</summary>

<ul>

**1.2.7.1.** System shall recommend some websites to the users for their equipment needs.  
**1.2.7.2.** System shall allow filtering and sorting the equipment websites according to the name of the website and name of the sport.<br>
**1.2.7.3.** System shall allow equipment posts to be edited by their posters.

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
  <summary><b>1.2.9 Discussions</b>
</summary>

<ul>

**1.2.9.1.** System shall allow users to discuss under event or equipment post by writing comments.  
**1.2.9.2.** System shall also allow users to answer/reply discussion comments.  
**1.2.9.3.** Users shall not be able to reply to the answers/replies, thus replies shall be the deepest level of conversations.

</ul>

</details>


<details>
  <summary><b>1.2.10 Notifications</b>
</summary>

<ul>

**1.2.10.1.** System shall notify users when their player/spectator applications are approved/rejected.  
**1.2.10.2.**  System shall notify users for any related event happening around if they share their locations.   
**1.2.10.3.** Users shall be notified if some people withdraw from an event after the event is signed as full. (Both registered users and users signed as want to attend but can’t register because of capacity)  
**1.2.10.4.** Users shall be notified if the event they applied/selected to be a player/spectator is delayed/cancelled.  
**1.2.10.5.** Users shall be notified when a user follows them.  
**1.2.10.6.** Users shall be notified when a user comments on the discussion page of an event they created.  

</ul>

</details>

<details>
  <summary><b>1.2.11 Badges</b>
</summary>

<ul>

**1.2.11.1.** There shall be badges that are given by the system after some milestones, that are given by the event creators at the end of the event and that are given by the users.   
**1.2.11.2.** There should be badges that indicate bad behavior.<br>
**1.2.11.3** Only registered users shall be allowed to give badges to the creator of a post or to fellow players of an event.

</ul>

</details>

<details>
  <summary><b>1.2.12 User Interactions</b>
</summary>

<ul>

**1.2.12.1.** System shall allow registered users to follow other users, so that they can be notified about the events created by the users they follow.<br>
**1.2.12.2.** System shall allow users to block other users.

</ul>
</details>

<details>
  <summary><b>1.2.13 Analytics</b>
</summary>

<ul>

**1.2.13.1.** System shall ask for and store analytics for players, event creators and sports fields after events.<br>
**1.2.13.2.** System shall allow users to see the analytics for players, event creators and sports fields.

</ul>
</details>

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




