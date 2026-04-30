For sprint 2, two groups were made to implement the remaining pertaining to the Layered Software Architecture. 

# Contributions

## Group 1
**Members**: Josh, Taisuke

**Layers**: User Interface & Application Layer

Were able to connect all components to have a user flow with navigation capabilities.  Updates were also made with logic components to reflect goal completion.  Reusability was also ensured with regards to components and styling was improved 

### Specifics:

Taisuke was able to implement the navigation capabilities and connect all the pages together ensuring a flow from the main page to every other page. Also worked on the breadcrumbs, making sure they take the user back to the page they clicked on. 

Joshua was able to create the individual goals and sub goals from scratch. He also created a home page for users to land on once they first visit the web app. Lastly, he combed through the rest of the pages and made minor updates with navigation and styling.

## Group 2
**Members**: Ishita, Jean, Vianey

**Layers**: Persistence Layer

Implemented a database using Supabase.  Code was split between adding, fetching, and updating data from the application. 

### Specifics

Ishita worked on creating the database tables in supabase. Also worked on inserting data for the transaction page to the database, which is found in the InsertTransaction.tsx file. 

Vianey worked on both the starting components for adding and inserting data on the savings goal summary page. The component files are called InsertData.tsx and GetData.tsx. Also worked on the screen-1 code, which consists of the graphical user interface for the savings goal list of a specified user.

Jean worked on allowing the user to view data saved in our database, in which its implementation is in GetSelectedGoal.tsx and GetContributionData.tsx.  Also worked on minimizing errors. 

Both Jean and Ishita worked towards removing any hard coded elements and updating the Transaction page to ensure it works with their respective code implementations. 



# Design Decisions
We attempted to enforce the Single Responsibility and Separation of Concerns design principles. React components enable the use of simple, reusable code. As a result, we tried to create a component for each simple task our application would handle. For example, a unique component was made for adding data to the database, and is isolated in its own component file. Whenever the user would input data to our application, the component would then be called, helping keep the user interface component simple and readable. Similar principles were designed for the component responsible for retrieving data. 

## Design Diagrams
Josh provided design diagrams for the overall application flow and architecture

1. Information Architecture
<img width="331" height="512" alt="j1" src="https://github.com/user-attachments/assets/d554c01c-9368-4687-a2ea-b1b10fe44fac" />

2. Interaction & Flow
<img width="335" height="512" alt="j2" src="https://github.com/user-attachments/assets/03238de3-18a5-4d1d-bf69-6565b4a1853e" />

3. Component Sequence
<img width="512" height="349" alt="j3" src="https://github.com/user-attachments/assets/e2cb760b-acb6-409e-9eb9-77281c59ade1" />

4. Database Design
<img width="510" height="512" alt="j4" src="https://github.com/user-attachments/assets/eaa92122-b80d-41c3-9c83-ad0635bda764" />

***


Taisuke provided diagrams depicting the user flow and class diagrams for certain components

1. User interaction with breadcrumbs
<img width="452" height="512" alt="t1" src="https://github.com/user-attachments/assets/1fa5b998-c63e-45be-a984-6621f290a818" />

2. User flow
<img width="512" height="448" alt="t2" src="https://github.com/user-attachments/assets/7bade24e-cb22-482a-8130-b869a7e41472" />

3. Detailed Class Diagram for Savings Goals
<img width="254" height="512" alt="t3" src="https://github.com/user-attachments/assets/4a8b5129-4a14-4971-b456-6678d67cd60c" />

4. Sequence Diagram for Savings Goals
<img width="167" height="512" alt="t4" src="https://github.com/user-attachments/assets/15841673-6464-4e89-9b6f-2e942b0fde5e" />

***


Vianey provided the overall architecture design model and class diagrams for updating user data

1. Layered Architecture Model
<img width="935" height="749" alt="CS321 Layered Architecture diagram Final" src="https://github.com/user-attachments/assets/5545a718-796b-4a6f-9c0f-5995f393ba44" />

2. Conceptual Class Diagram for updating user data
3. Detailed Class Diagram for updating user data
4. Sequence Diagram for updating user data

<img width="433" height="512" alt="v2" src="https://github.com/user-attachments/assets/14c97925-bb5a-4fd5-a42c-6c3ee4fa7af8" />

***


Ishita provided class and sequence diagrams for user inserting data

1. Conceptual class diagram for inserting savings goal data
<img width="512" height="239" alt="i1" src="https://github.com/user-attachments/assets/415c1176-1160-44b1-9026-79b4f466a312" />

2. Detailed Class diagram for inserting savings goal data
<img width="512" height="242" alt="i2" src="https://github.com/user-attachments/assets/44072a0c-73ca-4174-9699-a69f2e4a252f" />

3. Sequence Diagram showing flow of insert component
<img width="512" height="292" alt="i3" src="https://github.com/user-attachments/assets/056bc46d-8c27-423d-aacc-0fdd6e058486" />

4. ER Diagram
<img width="512" height="177" alt="i4" src="https://github.com/user-attachments/assets/da6054b6-21ae-4a8d-b3aa-33a5902752f1" />

***


Jean provided Use Case and Sequence Diagrams for displaying user data

1. Use Case Design for Displaying Savings Goals
<img width="512" height="408" alt="je1" src="https://github.com/user-attachments/assets/8e91435a-8ec6-4f5c-b057-00a7e5ff71e9" />

2. Use Case Diagram for displaying Transaction History
<img width="388" height="512" alt="je2" src="https://github.com/user-attachments/assets/8574b60a-688a-4b83-95cd-00a33898be2c" />

3. Sequence Diagram for Transaction/Contribution Page
<img width="512" height="426" alt="je3" src="https://github.com/user-attachments/assets/b42cebc3-2322-441d-8744-b654cabdb4c3" />

4. Savings Goal Sequence Diagram
<img width="489" height="512" alt="je4" src="https://github.com/user-attachments/assets/435fa6cc-e8b8-4529-b901-e12dfa500d08" />
