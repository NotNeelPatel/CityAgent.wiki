## Getting Started
Navigate to the CityAgent website. A staging environment has been set up at https://notneelpatel.xyz/CityAgent for testing purposes. Note that there are some quirks to the staging environment which is documented in [Staging Environment](Staging-Environment).

### Logging In
User accounts ensure valid individuals can access CityAgent. The default “employee” role is assigned to users, but their role can be upgraded to “admin” which allows them to upload and delete documents for the system.

To login, sign up with the “Sign Up” button or use either Google or Microsoft (currently disabled) login methods. Once logged in, you will be directed to the main search page.

### Search Page
The search page is the main page for CityAgent. You can use the search bar to ask questions or click on any of the sample questions to receive a response.
On the left, there is a sidebar that provides multiple functions. From top to bottom, the features include:

- **New Search**:
Stops any current searches. Allows you to start a new conversation with CityAgent. This is navigable either by pressing the “+ New Search” button or the CityAgent logo.

- **History**:
Allows you to see previous conversations

- **Dark/Light Mode**:
Changes the theme

- **Dashboard**:
If you are an admin, this button is accessible. It navigates you to the dashboard

- **Sign Out**:
Signs out of the session and returns you to the login page

### Dashboard
The dashboard (only accessible by users with the “admin” role) consists of files that are stored in the system. These files are referenced by CityAgent when questions are asked. Features on the dashboard include:
- **Upload Files**:
Allows admins to upload files. This stores the files in the database as well as vectorizes them (so that the AI can access the files more efficiently)

- **Delete Files**:
Deletes the file along with its vectorized data

- **Search Files**:
The search bar at the top allows you to search through files by name or when it was last updated

## Usage

### Searching
CityAgent generates responses to questions relating to City of Ottawa’s asset management. Tools are given to the AI model to help it answer questions. When these tools are used, or if an agent is being transferred to, it is listed in the steps.

### Response
The response takes your question into consideration and generates an appropriate response, citing its sources on the right side of the screen. Follow-up questions are possible after asking questions, and CityAgent can keep track of the conversation as it goes on. 

### Source Viewer
Any source mentioned by CityAgent is accessible via the source viewer, where the entire file can be viewed. This can be used to fact-check the system or to download the file and further inspect the data. Alternatively, this information can be used to ask further questions to CityAgent as it has the capability of comprehending tables and columns of spreadsheets and pages and paragraphs of documents.

### Steps
These are the steps taken by CityAgent to generate the response. It shows what tools and agents were used and is helpful to track its progress in generating its response. You can view the exact data that the agent receives when pressing on the "Response" dropdown.
