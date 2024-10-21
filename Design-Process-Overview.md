Conference poster and promotional material: https://github.com/Nidhidass1/DECO3500updated-main/blob/main/Tradeshow%20Promotional%20Materials.zip

Link to prototype: https://deco-3500updated-main.vercel.app/
How to deploy:
In vs code open terminal, write:
npm run dev
or
yarn dev
or
pnpm dev
or
bun dev

Then open the local host link with your browser to see the result












# DESIGN PROCESS OVERVIEW











Team members:

 Luhara Weerawardhane,
Pranav Krishna Biju,
 Xingyu / Sean Fu,
Nidhi Dass,
Mahomed Karimshah


## Introduction
Resist is a mobile app designed to help University of Queensland students quit smoking through goal tracking, social support, a streak system, and location tracking. University students often struggle with smoking due to stress and social pressures, which we aimed to address. Through iterative feedback from user research like interviews and testing, we refined Resist based on user-centred design principles.

## Identifying the Problem and Conducting Research
Early research into apps like Smoke Free and Quit Now! showed they focused on education and reminders, lacking strong social features or customization. Our literature review highlighted the importance of social support and behavioural triggers in quitting smoking.
We found that “providing social support to others is the biggest contributing factor” in quitting (Sweeney 2021), and that “cognitive behavioral therapy” is key to successful smoking cessation (Aigner 2023). These insights shaped our early design decisions. Initially in our sketches we planned on implementing social support using a social feed such as an online forum, where users would be able to post about their journey and their friends and family would be able to like and comment on their posts and gratify them. In our first standup, tutors helped us identify that a social feed didn’t fully leverage social/mobile technology. We also planned to integrate cognitive behavioural therapy through educational courses. See Image 1 below.
 
![image](https://github.com/user-attachments/assets/03b66f46-884e-469d-a0db-c9186a46abb3)

Image 1 – Sketches of initial design

To further explore user needs, we conducted observation and interviews with university students. Our interviews revealed users needed support during moments of temptation, particularly in familiar smoking spots. They also found educational features unengaging, especially for stressed students with limited time. In our first round of interviews, one user expressed discomfort with the public social feed due to privacy concerns (Interview ID  202435001). We adjusted the app to focus more on private support and goal tracking. To do this, we planned on implementing an activity tracker that would track a user’s smoking habits, as well as implementing a mentor program where users would be able to talk to someone if they feel like they needed social support. See Image 2 below.
 
![image](https://github.com/user-attachments/assets/0da0aeb8-66f1-4847-a0b1-a87a63fbaf63)

Image 2 – Initial Wireframe

Another key aspect we found from the user evaluations was that our users needed a way to visualize their progress and feel a sense of reward (Interview ID 202435002). This helped us steer the direction of our goal tracking feature in this way. 
We created a Figma prototype (Image 3) and chose a green colour scheme based on existing applications and research showing its association with health and growth. 

![image](https://github.com/user-attachments/assets/9bccfdfc-702e-446c-8f18-0781542414ef)

Image 3 - First iteration of our Figma Prototype
Then we conducted a second set of interviews and allowed users to interact with our prototype and our key findings were:
-	A motivating streak feature was necessary to provide daily feedback on health improvements and future benefits, and through research, we found that “Streaks can be an important motivator in building habits and maintaining your motivation and momentum.” (Evans, 2024).
-	Users wanted reminders in high-risk areas where they typically smoked at, especially on campus, with social support available if they felt like they wanted to smoke. We were able to use this feedback to implement the location-based feature we have. 
-	Users requested private interaction with those on similar streaks rather than public posts, leading us to prioritize private social support over a public feed.
From the second round of stand-ups, we were asked to think about whether the location feature we wanted to implement might increase anxiety, or if a physical product might be better. However, after speaking to interviewees, we found that this might not be the case, and users would prefer to have the location specific notifications as it would remind them to continue on their journey.
The second iteration of our Figma prototype included these features and can be seen in Image 4 and 5. 
 
![image](https://github.com/user-attachments/assets/a98a41b4-24ef-4188-8ea0-746d91bc3ab4)
![image](https://github.com/user-attachments/assets/21ede9d0-518d-44b6-8bd6-ae0eee4b6285)

Image 4 – Second iteration of our Figma prototype
 
![image](https://github.com/user-attachments/assets/1f303cd7-84f5-47e5-a840-9390be96159d)

Image 5 – User interacting with our system.

Finally, we conducted a final round of interviews, and the key findings led to our final design with three main features:
1.	Goal Tracker: Shows users how much money and time they have saved every week compared to their last week. This feature provides immediate satisfaction to users, helping them see the short- and long-term benefits of quitting. User testing helped us identify that this was a feature that would help users feel motivated, and successful existing applications like Smoke Free use this feature to motivate users.
2.	Streaks System: Users are rewarded for the number of smoke-free days they accumulate. The streaks page initially only showed progress, but now it also highlights more detailed health benefits. 
3.	Location-Based Notifications: When users approach locations they have identified as their usual smoking spots, they receive a notification asking if they need help. If they select “yes,” they are taken to the social support page, where they can choose to speak with friends, family, or a professional from a 24/7 addiction support hotline. Image 6 below shows our final Figma iteration before the inclusion of the streak’s benefits feature. 

![image](https://github.com/user-attachments/assets/3d37adbe-2fac-4a09-af11-0796884495e4)
![image](https://github.com/user-attachments/assets/b73adbcb-a5c4-4b66-b58d-0153f4822593)
![image](https://github.com/user-attachments/assets/7fa766d1-6813-495d-b2bc-50a6a180c8f9)
![image](https://github.com/user-attachments/assets/d640f895-86e8-4758-94f1-0981db7b359a)
![image](https://github.com/user-attachments/assets/3c22d0f3-2986-4f10-b2ff-13676130fa95)


Image 6 – Final iteration.
 
![image](https://github.com/user-attachments/assets/31d6e91e-6cbe-4d9b-8533-394ca726d7ae)

Image 7 – User trying out our location-tracking feature.

Image 8 and 9 below shows the inclusion of the health benefits to the streaks page, as well as an updated layout and design to our goal tracking page to make it more effective.
 
![image](https://github.com/user-attachments/assets/03616418-199e-4c05-b71f-3e3c028a87f9)

Image 8 – Updated goal tracking page
 
![image](https://github.com/user-attachments/assets/d7edec87-e6b5-465d-b528-f958675027dc)

Image 9 – Benefits shown on streak page

Finally, a challenge we faced was how to keep users motivated if they break streaks, so we implemented a feature to save chats with previous people on similar streaks that users have built relationships with to help them feel comfortable to come back to the application to talk to them and start up a new streak. In the future we plan on implementing a more detailed feature such as extra support for streak-breakers and streak-recovery plans to help users come back.

## Social and Mobile Concepts
 Our design integrates key social and mobile computing concepts: Location-awareness via geofencing, collaboration through connections with peers and professionals, location-specific notifications, and activity tracing based on smoking habits.

## Conclusion
The design process of Resist was guided by continuous user engagement and testing, using interviews, observations as well as feedback from the standups. 
In conclusion, Resist is an innovative approach to helping university students quit smoking, combining mobile and social computing technologies. Our user-centred design process ensured that each feature directly addresses the needs and preferences of our target audience, resulting in a solution that is both engaging and effective, by creating what our users want.

























## References 

Sweeney, F., Sharmin, M. (2021). Investigating Electronic Nicotine Delivery System Use Habits and Contexts: Habits, Locations, and Situations from https://dl.acm.org/doi/10.1145/3441000.3441045

Aigner, C. (2023). BreathIn – A Serious Game to Support Patients with Smoking Cessation: Analysis and design study for a mobile serious game to help patients quit smoking from https://dl.acm.org/doi/10.1145/3608298.3608342 

Evans, C. (2024). The Power of Streaks: Use them to maintain and build consistent habits from https://clareevans.co.uk/the-power-of-streaks-use-them-to-maintain-and-build-consistent-habits/

Interview ID  202435001 - https://github.com/Nidhidass1/DECO3500updated-main/wiki/Documentation

Interview ID 202435002 - https://github.com/Nidhidass1/DECO3500updated-main/wiki/Documentation