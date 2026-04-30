We're making a financial literacy app focused on helping college students plan an economical present and future.

# Sprint 01 Timeline

**New team leader:** Jean

We had two weeks to complete this first sprint. Our chosen feature to complete over the semester was **Track Savings Goals ([Issue #3](https://github.com/J-Souffle/CS321-Group-Project-Spring-2026/issues/3)).** Here are the tasks we focused on:

## Week 1:
1. **Implementation decisions.** We were tasked with building a coded framework quickly, and we needed the right tool for the job. Not many of us have web development experience, so we chose React's Material UI library based on ease of use. 

**Members involved:** Everyone

2. **Teaching ourselves.** We loaded up on tutorials and official documentation that we could reference in our time of need. We had our most experienced member give us a live demo of coding with Material UI directly in our repo.

**Members involved:** Everyone

3. **2 mockups.** We had 4 individual pages planned that the user would see while navigating their savings goal information. We decided that we would finish 2/4 before meeting with our TA to check up on our progress.

**Members involved:** Vianey, Josh

## Week 2:

1. **TA recap.** We met up with our TA to make sure we were on the right track.

**Members involved:** Vianey, Ishita, Taisuke, Josh

2. **UCD revision.** We needed a new use case diagram. Ishita volunteered to design it based on our group discussion.

**Members involved:** Ishita

3. **Our last mockup.** We decided to scrap 1 of the 4 pages due to time constraints. We made a new team to focus on our 3rd and final page mockup that will be used in our final web application.

**Members involved:** Taisuke, Jean

4. **Documenting deliverable progress.** There are certain things we needed to document for our class. This included proper discussions of our plans, timeline, challenges, and use cases. The new team leader, Jean, led discussions with the group to make sure we all understood what we needed for the final deliverable.

**Members involved:** Jean

# Sprint 02 Timeline

**New team leader:** Vianey

## Planning
We discussed our plan as a team during our last meeting. We were able to make two lists: a list of necessary tasks and a list of personal improvements to encourage by the next sprint. Based on this list, we have made a rough timeline.

### Necessary Tasks
* We need to remove all hard-coded elements and make the system interactive. This means:
* Ensuring links are functioning
* Ensuring navigation between pages
* Making data dynamic (e.g., real user savings goals will be displayed based on user data)
* Setting up a basic backend
* Using React to implement interactivity

### Personal Improvements
We want to improve our technical abilities in our chosen framework. That means we want to learn more about React; this will allow frontend interactivity for our application. We also want to learn more about GitHub to allow better collaboration between everyone. We need to make sure that everyone is completely comfortable with the IDE they are working in, whether that is a remotely-connected VS Code or the browser support provided by Codespaces. We should also be clear about how and when we will make commits to the final branch.

We also need to improve our communication. From this point on, the group leader will present an itinerary of the tasks needed at each weekly meeting. The group leader will try to engage everyone and ensure they understand the tasks at hand.

## Schedule

We're still working on the **Track Savings Goals ([Issue #3](https://github.com/J-Souffle/CS321-Group-Project-Spring-2026/issues/3))** feature, but this time we decided to take a more direct approach to our schedule. Our focus now is to make our web application interactive for the user.

### Groups
**Group 1:** Vianey, Ishita, Jean. In charge of the backend. Relevant issues: 
TSG - Store User Data ([Issue #14](https://github.com/J-Souffle/CS321-Group-Project-Spring-2026/issues/14)), TSG - Dynamic Data Display ([Issue #16](https://github.com/J-Souffle/CS321-Group-Project-Spring-2026/issues/16))

**Group 2:** Josh, Taisuke. In charge of fixing interactive elements. Relevant issues: TSG - Add Interactivity ([Issue #15](https://github.com/J-Souffle/CS321-Group-Project-Spring-2026/issues/15)), TSG - Dynamic Data Display ([Issue #16](https://github.com/J-Souffle/CS321-Group-Project-Spring-2026/issues/16))

### Week 1:
**Sunday, April 12th** - Meet and discuss the next week’s plan. Each group creates a list of elements that need to be made interactable for each screen. Two people will be assigned to create the app backend for our user data.

**Monday, April 13th** - Lists of elements that need interaction are due.

**Friday, April 17th** - Broken links, navigation, etc. should be finished. Progress report on the backend is due.

### Week 2:
**Sunday, April 19th** - Discuss needs for the deliverable document and wiki. The group assigned to setting up the backend will stay the same. The other groups will begin using React to display data from the backend.

**Wednesday, April 22nd** - The group leader and two other members will meet to make final project commits.

**Thursday, April 23rd** - Finish deliverable document. Project is due.

# Sprint 02 Details
## Change log
During the first week of sprint 2, changes to be made were discussed.  Throughout the timeline, changes in planning were made due to time constraints and issues with understanding tools. 

**April 11**: Identified and discussed the need to remove hard-coded elements and provide a smoother navigation throughout application pages. Also discussed need for a database to store and retrieve user-provided data. Also discussed need for having separate components based on if they are part of the UI, Application, or Persistence layer, adhering to the layered-software architecture. 

**April 15**: Improvements to navigation, styling, and logic components were completed.  Implementation of database was delayed due to trouble understanding how to connect to application. 

**April 15**: Decided to use Supabase for the database.  Further pushed back deadline to complete implementation. 

**April 20**: Decided to split implementation responsibilities into 3 parts--Inserting, Fetching, and Updating data.  Group 1 would still be responsible for that.  Tables were added to database. 

**April 26**: Discussed any minor details left to implement, such as navigating to a specific page for each goal retrieved from the database. 

**April 29**: Finished implementing database.  Pushed changes made to main branch. 

## Technologies Used
**React** - library
**Material UI** - add-on library, mainly for styling and UI elements
**Supabase** - database framework

**Next.js** - full-stack framework
**Node.js** - runtime environment