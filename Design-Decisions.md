### Questions for TA
1. Can we assume that there is a set list of community centres (ie. every community center in Edmonton. And should we grant admin the ability to add a new community centre.
2. Can we assume there is a set list of all possible activity types. (ie. an enum) to improve users searching for specific types of activities?
3. How do we set roles, how are we vetting organizers and admin. Our thinking was everyone would be user by default, admins can manage who gets organizer and who gets admin. We would create a "superuser" to be the first admin and set other users privileges. 
4. Can users request a higher privilege within the app. Do we need this functionality?
5. Can we assume that all admins are also users and organizers, and that all organizers are also users.
6. Can we assume that "browsing images" is the same as browsing profiles and events. (ie. when an admin browses profiles they can see all the profiles pics at that time.)
7. Do we need to give the ability to scan a QR code within our app.

### Answers
1. The set list of community centers will equal the set list of facilities, and each facility's profile should be created by its organizer according to US 02.01.03. So if the facility's organizer has not created its profile on the app, I don't think it should appear in the set list of the app. And for the administrator, since in the user stories they didn't ask the administrators to be able to add facilities, it won't be necessary to give them this ability. 
2. It is not part of the requirement, but you can definitely do it if you think it is necessary and if you have enough time since it would certainly make it easier for users to find the activities that they would like to join. 
3. I don't think we have any restrictions regarding how you should set roles. I will take a look into it and get back to you later. 
4. see below
5. Since they are both related to question 3,  please allow me to also look into it and get back to you later. You are also recommended to look into the discussion forum and see if there exists any answer there, and feel free to ask these questions in the discussion forum since it could be a quicker way.
6. Yes I believe so, since I believe the images that they are referring to are mostly the event poster images that organizers posted for the event and possibly the profile pictures. 
7. I don't think it is in the requirements/user stories, but it would certainly make sense to have it since all of those events should have a QR code generated from it, as a result I would suggest you try to implement it once you finished all the other requirements and if you have enough time.

