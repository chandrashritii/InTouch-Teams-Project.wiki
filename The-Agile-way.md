# Microsoft Engage 2021

## [InTouch Teams](https://intouch-videocall.herokuapp.com/)

### Why is InTouch Teams different?

- **Extensible** - The chat engine and videocall feature is built from scratch and with minimal dependencies. Additionally, it's database is hosted on Firebase. This makes the application highly extensible, i.e features can easily be integrated without worrying about interdependency between components, customization limits, and server overloading for video calls.
- **Adaptable** - The code is compartmentalized, i.e it is broken into components. Changing any feature is an efficient process with an assurance that no other component will be impacted directly.
- **Easy Integrations** - InTouch, as a platform, can be integrated into any organization's architecture as a microservice. Credits to the agile way of development.
- **Painless UI** - The UI is built with React Suite components, keeping the CSS to minimal which greatly increases site loading time, execution time, memory consumption
- **Hosted Database** - The database for the application is hosted on Firebase, making the application much more efficient and lightweight, decreasing the Database Throughput, and Database Response Time and increasing the Average response time.
- **CI/CD** - Deployed on Heroku with a fully functioning CI/CD pipeline, thus enforcing the Agile Methodology

### Challenge

#### **Build a Microsoft Teams clone**

Your solution should be a fully functional prototype with at least one mandatory functionality - a minimum of two participants should be able connect with each other using your product to have a video conversation.

#### **Adapt Feature**

###### Chat in a Teams Meeting

Include a chat feature in your application where meeting participants can share info without disrupting the flow of the meeting. Through this chat feature, your participants should be able to:

- View & Send messages
- Continue the conversation after the meeting
- Start the conversation before the meeting

### **Developing with Agile Methodology**

- As advised by my mentors, I divided the month long timeline into 4 sprints, spanning over a week each. The sprints were divided based on the envisioned project flow - Research, Basic Functional Prototype development, Feature Integration, and Adopt phase.

#### First Sprint 

- Based on my research in the first week, I decided to implement WebRTC APIs and Socket.io libraries for developing my VideoCall application. I built a basic userflow and wrote down a list of potential features that I wanted to integrate.

#### Second Sprint

- 1.5 weeks into the program, I was ready with a functional prototype built solely with WebRTC, Socket.io in the backend and Javascript, CSS in the frontend. 
- According to my research, using webRTC API's basically created a mesh network of nodes which in why the #1 problem faced with webRTC apps was a limited user intake on the server side, i.e without the use of media servers (eg. Jitsi, MediaSoup) or external hardware to act as a middleman, the video quality would follow a negative tangent as the number of concurrent users on the server grew. 
- To avoid this issue as much as possible, I decided to go with vanilla JS and kept my dependencies and CSS libraries minimal for the frontend to prevent the video call server from overloading, and interfering with video/audio quality. The prototype's functional capabilities included - 
  
     * Peer to Peer Videocall (could support upto 4 members without any loss in Video/Audio quality)
     * Screen Share

- With the basic prototype working, I decided to reconfigure my project in the remaining part of the second week to include more features inherently provided by MS Teams. Having used Microsoft Teams as the sole platform for my college education in the past year, I was well versed with its basic features. We often hold workshops or events for the student body on MS teams, wherein sending anything on the video call chat means that it is sent to the entire group. This feature is sometimes undesirable when the video call users wish to communicate or send files anonymously. This is why I decided to keep the chat function secure and introduced a vanish mode, i.e the chat vanished after the video call.

#### Third Sprint

- In the third sprint, I decided to add User Authentication and Group chats to the application, enabling users to have access to a complete platform which they can use to both, chat and video call with ease. 


     * **Frontend** - Having kept my video call server separate, I was free to build the dashboard with React without worrying about server overloading. To enable code   grouping, I utilized React Suite Components which gave me full leeway to customize my UI with in **limited code** and without **deep nesting**. I worked the agile way and built each feature into separate components which could easily be integrated, edited or reversed as and when needed.
     * **Backend** - I followed the **DRY (Don't repeat yourself)** principle and wrote global React contexts to efficiently store user details, profiles, room and chat history to avoid having to locally regurgitate the same data every time. Post that, I hosted my database on Firebase, making use of its Realtime Database feature to efficiently store user profiles, media files and avatars

- I worked on developing my envisioned list of features to the chat rooms, including but not limited to audio recordings, emojis, file sharing, room information, user profiles, user avatars, unlimited rooms, chat history, admin privileges, browser notifications etc.
- I also added a recording feature to the video call application, wherein a user could record the meeting and save the recording on his local system.

#### Fourth Sprint

- In the fourth sprint, the Microsoft AceHacker Team announced the Adopt Challenge, which went against my initial idea of keeping the chat secure. I adopted the agile hat and spent the first day rethinking my user flow. I decided to split my users into two groups, Guests and Users. Guests would have access to a secure chat whereas Authenticated Users will be able to access chat with persistent history. I ran this past my mentors and after their approval, I started working on the same.
- Introducing the chat component into my Video call feature was easy because of the chat component's independence from the rest of the user dashboard, thanks to the agile way of development. I implemented conditional rendering for the chat component based on the user's authentication status and the application was good to go. Users could now access the chat before, during and after the video call. Additionally, someone who hasn't joined the video call could access the chat as well.