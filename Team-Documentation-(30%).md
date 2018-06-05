# Assessment Team Documentation
###### _This part should document the team approach to the case study you are currently undertaking. Each member of the team must contribute at least one section. Team member contributions are to be identified._

## Justification of Agile Approach
###### _A justification of the Agile approach you are using._

In the beginning of this project, we developed an individual agile approach for our group. To be able to refer to our arrangement, I have created a document recording our agile approach and our means to apply this agile approach (see agile concept). In the following, it will be justified what our primary motivations were to choose this approach and how we have come to the decision to use this individual agile approach.

When thinking of possible software development approaches for our student project, we have taken into account the circumstances to which we were subject. These circumstances consisted, among other things, in the fact that we as a group have not met each other before and consist of several different individuals. We faced intercultural differences due to the division of the group in people from the UK and people from Germany leading to the situation that different ways of working and languages within the group exist. Besides, everyone had different technical levels of skills. No transparency about the different technical levels of skills and way of working was given in the beginning of the project. Furthermore, all project members find themselves during their studies in an educational process, which means that in every action we do, gaining new knowledge and experiences are to the fore. Last but not least, we faced a demanding tight time scale defined by the costumer requiring regular and frequent software releases combined with constantly changing customer requirements.

All these circumstances brought us to the decision to use an agile development approach for our student project instead of following a waterfall approach. Since agile development offers a high amount of flexibility giving us the possibility to respond to changing customer´s requirements fast and successfully in contrast to the waterfall model which is not change-friendly due to its static software development phases (Cygnet, 2016). Furthermore, the strong collaboration needed for agile development helped us to overcome intercultural differences, to get to know each other better and to grow as a team. Besides, the cross-functional way of agile working with continuous feedback culture and knowledge sharing enabled us to learn as much as possible throughout the project (Macaulay, 2017). Hence, the agile approach was the approach fitting best to our initial situation.

After the decision to apply an agile approach in general, we had to construct our specific, individual agile concept. Thereby, we considered different agile methodologies like Scrum, Extreme Programming and Kanban and picked different elements of these methodologies to be applied in our project. We chose these elements, which seems to fit best to our individual circumstances and conceptions. This is why we developed kind of a loose mixture of agile methodologies instead of concentrating on one single methodology. For instance, regular SCRUM meetings were considered as important for us to ensure transparency, progress and collaboration and the Kanban board as part of the agile concept including backlogs was chosen to foster transparency, the focus on working software and an effective and efficient workflow. Dangers, which we considered as possible dangers of agile working like for instance the risk of running out of scope or a loss of structure, were also considered in our agile approach. This is why, agile tools and means like the Kanban board and continuous feedback culture were also undertaken to our agile concept to limit these dangers. During the course of the project, we got to know the Extreme Programming methodology. But we decided not to use this approach, as we favoured our former, simple and working individual agile approach with loose restrictions. We agreed on the opinion that a complete new way of working like Extreme Programming would presumably complicate our project work instead of bringing more value fast, because we have already had a working agile approach, which we did not want to change completely according to the motto “never change a running system”. Regular sprint retrospective meetings including critical reflections of our own agile working confirmed our impression that our agile concept developed in the beginning of the project is the best approach for our group. All these mentioned arguments justify the usage of our own individual agile concept.

(I need to clarify with Andrew if this section below is needed)

Concluding this section, it will be explained how our process to come to a software development approach decision looked like. In the first two weeks of this project, we discussed our software development approach (see time overview: meetings Feb 5th until Feb 12th). Face-to-face meetings enabled us to reflect the benefits and also dangers of the agile approach, whereby we considered the agile manifesto as basic source for the concept of agile software development (Beck et al., 2001). In an effective brainstorming process, our group collected ideas how our approach could look like. Due to the benefits of the agile approach mentioned above, we decided to follow an agile approach. To achieve a consensus, we agreed on a basic set of principles which seemed effective and realistic to us to apply within our project. As we placed importance always to consider our own agile principles and saw these principles as single obligatory rules we had to stick to during the project, I was responsible to summarize our face-fo-face meetings results with regard to our agile approach and to formulate these results in a written document, which could always be referred to. By this, we had an official document fostering transparency, an adequate way of collaboration and also a basic structure for our project helping us to keep on the right track.

Beck, K., et al. (2001) Principles behind the Agile Manifesto. [Online] Available from: http://agilemanifesto.org/iso/en/principles.html. [Accessed 16 April 2018].
Cygnet (2016) Agile vs Waterfall – How to Choose between them? [Online] Available from: http://www.cygnet-infotech.com/blog/agile-vs-waterfall. [Accessed 22 April 2018].
Macaulay, T. (2017) Agile project management CIO guide - The pros and cons of Agile methodology. [Online] Available from: https://www.cio.co.uk/it-strategy/cios-guide-agile-project-management-3669399/. [Accessed 22 April 2018].

_**Written by [@VFBPower1](https://github.com/VFBPower1) (Jonathan Pacek)**_

## Justification of Quality Assurance
###### _A justification for the quality assurance techniques you are implementing._

We took several measures to assure the quality of code that we produced as a team. Each developer ensured that ambiguous code snippets would contain inline comments explaining the purpose of the function and how it works. This ensured then when other developers added or modified the code, they understood how it worked so they could write correct code themselves. Furthermore, GitHub provides useful tools that help maintain the [quality](https://github.com/TomPlum/highfarmcamping/wiki) of the code. For example, we also added further, more comprehensive documentation on the GitHub Wiki for the repository. Additionally, the VCS (Version Control System) that Git provides ensures that every commit it version controlled. Should a problem or merge conflict occur, we could easily resolve the issue or revert back to an earlier commit.

Each week on a Monday morning we have weekly meetings. One section on this meeting's agenda is testing. As a group, we test each of the pieces of functionality from the 'Testing' section on our [Trello Board](https://trello.com/b/RlJF9PRp/software-engineering-camping). This ensured that the functionality was tested by different people on different operating systems and browsers before it was delivered to the customer. Should a function fail testing, it would be assigned to a developer and moved back to the 'In-Progress' section and assigned to that person. During testing we would also refactor code that performed badly or could possibly fail if certain conditions are met. For example, [TomPlum](https://github.com/TomPlum) refactored the MySQL Query strings in such a way that prevented SQL Injection.

Pair programming is another way we ensured quality code. Our group contains a wide-range of programming experience. We made sure to pair some of the more experienced and familiar developers with the less-experienced people to ensure that everybody learned something, but still maintained good coding convention, syntax and quality.

_**Written by [@TomPlum](https://github.com/TomPlum) (Thomas Plumpton)**_

## Agile Approach Initial Requirements
###### _A statement of initial requirements compatible with the Agile approach your team has chosen_
**Only make sense if Kanban board was explained before, otherwise we have to explain it in this section** 

Since agile approaches allow constant changes in a software development process, our team decided to choose an agile approach similar to scrum. Therefore, the complex initial requirements were separated in detailed user stories. The separation was based on the strategy that each user story stands for a most possible logically independent functionality. Hence, later introduced changes or additional requirements will only affect single user stories. All user stories were added to the project backlog. Thus, the team controlled the customers initial requirements, additional requirements and wishes for change. Furthermore, all user stories the customer wants to be done next, were easily moved to the sprint backlog. There, they were ready to picked and implemented by a team member. After successful testing and integration, the user stories were moved to the “done” column of the Kanban board. This column provides a view on which functionalities of the program have been implemented yet. 

_**Written by [@FlorianNikollbibaj](https://github.com/FlorianNikollbibaj) (Florian Nikollbibaj) and [@vincentheimburg](https://github.com/vincentheimburg) (Vincent Heimburg)**_

## Project Scope & Management
###### _A discussion of the project scope and your scope management strategy._

This project is for the creation of a program for the staff members of the High Farm campsite. The program allows the staff members to book a pitch on the camp ground for customers who either call or turn up themselves on the campsite. The program will be in form of a web application that can be run on any device. The application is expected to include two systems, a booking system and a customer management system, which include at least the following main features: book a pitch for several nights, book multiple pitches in a single booking, delete and edit a booking, see a summary of a booking, see a list of bookings per day, store details of the customer, search for an available pitch, send a booking confirmation, offer the opportunity of overriding prices, as well as add and edit a customer. More functionalities of the web applications will be discussed with the customer during a meeting which is held every second week and the requirements for the web application will be adjusted according to the customer’s wishes. 

In order to fulfill this scope statement, we decided to deliver the functionalities of the program in sprints of two weeks. At the beginning of each sprint, the team sat down together with the customer to show him the finished functionalities of the last sprint and to discuss his requirements for the next one. According to these requirements, we then prioritized the user stories to minimize the risk of not delivering the most important functionalities. Moreover, we estimated the amount of time needed for the sprint and decided if there are user stories that can’t be delivered in that sprint. Following that, we agreed on the user stories we want to implement in the following two weeks and put them into the backlog of our Trello board. Each team member could then pick up a user story he thinks he can implement from the backlog, still keeping in mind its priority. During the sprint, we kept communication via Slack and GitHub and every Monday we met to discuss our progress. During these meetings, everyone could tell his progress on his selected user story and if he will finish it in time or struggles with it and needs help from his team members. This is how we always managed to stay within our scope, especially because at the beginning of the project we clearly stated the ways we wanted to together. At the end of each sprint, each of us had the possibility to tell the groups his thoughts about the finished sprint. These thoughts were all added to our shared “Sprint Retrospective” document giving us the opportunity to see where we might need to change something.

_**Written by [@SvenjaLe](https://github.com/svenjale) (Svenja Lebenhagen)**_

## Team Management Tools & Techniques
###### _A statement detailing the tool and techniques for managing the team and delivering the required outcomes._

When managing our team, we used a few different services and applications that allowed us to stay in contact and to manage our work without having to meet often. Here are the following services and application we used:

**Slack**

Slack is an online communication app that is focused on providing communication between teams and workplaces. This is accomplished by providing the capability to create chat channels that host different topics for groups of users to communicate together. One to one chat channels are also provided for private communication between users. Slack also provides its users with the ability to upload and share files with other users privately or with an entire channel. 
Slack is mostly a free service but it also offers a premium service that allows you to retain access to older conversations. This is due to slack only allowing you to hold a backlog of 60K messages as a free user. A premium user would have access to all messages, have the ability to create guest accounts, group calls, and the ability to request access to all exported all messages.
We used this service as our main means of communication to discuss the project, what times we should meet to discuss the project, and to ask other members for help with any problems during development. The customer also had access to this chat channel providing full transparency of the group's formal communication.
This service was perfect for our needs as it provided us with a constant means of communication with each member of the team and allowed us to share any files necessary to the project. This also helped us with keeping up-to-date with other team members progress.

**Trello**

Trello is a group organisation tool that allows you and your group to collaborate on a project together without having to communicate all the time. This eliminates the need to talk to your team constantly to find out who working on what task and what tasks are completed. This is done by the Trello Board showing the user at first glance what is currently being worked on, what is completed, what needs to be done, etc. (This also provides you with who is working on each task.) 
We used this tool to manage our work by assigning ourselves tasks for each iteration and when our task was completed we would pick another from the backlog. This was extremely useful as not only did it provide the team with a means to communicate what each member of the team was working on, but it also provided us with the ability to continuously progress without needing to meet to assign tasks. The customer also had access to the Trello Board allowing him to view the current progress of the software being produced.

**WhatsApp**

WhatsApp is a messenger app that allows users to message each other privately or to create a group conversation with multiple users. WhatsApp also allows its users to transfer files, images, audio, and video content to other users. 
We used this app to communicate with members of the team informally. This was needed for any conversation that would not be appropriate for the customer to view. Because of this, the customer did not have access to these chat channels.

**OneDrive**

OneDrive is an online storage site that allows the user to store any type of files they wish to store online. This online storage is hosted by Microsoft and is provided for free until the user requires more storage than given. OneDrive also gives its users the ability to share documents with others allowing more than one user to receive and modify documents.
We used OneDrive to store our documents so other members of the group could access and modify when needed. This was perfect for us as it provided us with access to the documents at all times and would automatically update with any changes made by other users, eliminating the need to merge separate documentation.

**GitHub**

Github is an online hosting service for hosting projects. This service is free and its used quite a lot, for projects of open source nature. Users can also purchase the premium version by paying which allows users to be able to host private projects for security reasons. At the moment Github is the most widely used Code-hosting service available amongst programmers and open source developers. The name 'GitHub' is derived from this service being a Git version control system.

We used Github to host our project so each team member was able to access it, this is known as a Repository. The team all made users accounts and subscribed to Tom's Repository, which was set to private so only users who were already subscribed had access to it for collaboration on the project. The software was to be kept up to date by all the contributors in the group by cloning the repository and opening the project on their local computer. this allowed for the team to be able to make changes to the project locally and then what is known as 'Committing to master' which allows all the users send an up to date version of what changes they have made, to the live project in case of having big issues which may not have the option of reverting. GitHub also allows for comments to be made on any updates you make to the final version of the project, so when pushing any version of the project to Github we had the option of briefly describing the changes we made. This then allowed all the team members to be able to 'Pull the Repo' as it is known to pull any updates that were made by any of the contributors to the project. This made tasks run smoother as everyone was connected to one repository rather than having individual areas where the project was kept as this would make working as a group alot more difficult.

This would also show us any changes made and what they were, and in which file these changes where made. If any updates were made they would appear on the 'History' tab showing who the last user was to commit to the project and a description of the changes applies. We were also able to log the issues that may have occurred during this time and any solution that was found to amend this issue.



**SCRUM MEETINGS**

Scrum is known as a framework for Agile development. it is a meeting held generally in the morning for the team to understand what tasks are being set for the coming day. they are generally held at the same time and location every day. SCRUM meetings are generally kept short and quick but relevant.

Our team used SCRUM meetings to set our tasks for the day as they typically occurred just before the lecture every day or two of the week depending on how lengthy or difficult the task was. so each team member had a solid idea of what was to be done and within what time limit. This also had room for any discussions on how to proceed next if all tasks were accomplished by every team member. We were all asked 3 questions each so the rest of the respective group had an understanding of what every participant was contributing:

1. What task was accomplished by the team member since the last meeting
2. What task will they choose from the backlog as their next assignment?
3. Were there any obstacles in their way?

If any of the team members were not able to finish a task within the week then another person was also assigned to pair programme in efforts to make a difficult task easier. This was discussed at the meeting and collectively decided who is the best person for the task or a member would volunteer.


**Skype**

Skype is a Voice Over Internet Protocole (VoIP). This service allows users to make voice and video calls for free without any charge. It also has the option for users to make group calls either for business or informal conversation.

We used this particular service as a means to have group calls, if we were not able to make meet up and have any discussions about the progress that was to made or the obstacles that occurred.


_**Written by [@khubaibshah](https://github.com/khubaibshah) (Khubaib Ul Haque) & [@Phantom-Snake](https://github.com/Phantom-Snake) (Jack Taylor)**_