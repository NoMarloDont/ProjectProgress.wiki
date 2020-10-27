10/26/2020 (Driver: Thomas)
2) Finished implementing UI Context. 

10/21/2020 (Driver: Thomas)
1) Began implementing UI Context.

10/20/2020 (Driver: Charlie)
1) Added edit modal and edit functionality to updates
2) Added delete modal and delete functionality to updates

10/19/2020 (Driver: Thomas)
1) Added delete to project settings, added delete function for firebase
2) Added settings to updates

10/15/2020 (Driver: Charlie, Guest Navigator: Marlo)
1) Map edit button to revamped create project modal
2) Figured out how to close settings project card when editing complete
3) Figured out we are able to set jsx as state

10/13/2020 (Driver: Thomas, Guest Navigator: Marlo)
1) Added settings icon to project card
2) Added state change for displaying settings options

10/12/2020 (Driver: Charlie, Guest Navigator: Marlo)
1) Added username to the signup
2) Added username to intro message for projects and update page
3) Added edit username modal and menu item to navbar
4) Ran into issue of editing username is not triggering function to retrieve new username. Solution for now is prop drilling the function to retrieve username to components that needed it. Alternative solution is global state management ex: redux / context.

10/7/2020 (Driver: Thomas, Guest Navigator: Marlo)
1) Added photo upload to add update modal
2) Added back button to project page

10/3/2020 (Driver: Charlie)
1) Created upload preview on the modal
2) Able to display project cards with image from cloudinary
3) Welcome message with project name in the update page
4) Navigation to update page from create project

10/1/2020 (Driver: Thomas)
1) Created Cloudinary Account (Under Thomas)
2) Created flow for uploading photo to cloudinary from add projects

9/29/2020 (Driver: Charlie)
1) Fixed update card css
2) Created add update function
3) Closed and updated update feed on create update action
4) Changed project and update ids
5) Created add update form

9/28/2020 (Driver: Thomas)
1) Added Project Updates page
2) Added Create Project function, successfully creates projects from create project page
3) Created query for project updates
4) Started work on styling of update cards

9/25/2020 (Driver: Charlie)
1) Fixed projects css (added padding left and changed size of project card)
2) Added add button to project page
3) Created reusable modal component
4) Completed modal ui for creating a project

9/23/2020 (Driver: Thomas)
1) Created Project Card
2) Added mui grid to projects list
3) Started styling
4) Debugged styling issues

9/22/2020 (Driver: Charlie)
1) Added project list call, added projects list

9/21/2020 (Driver: Thomas)
1) Added placeholder Projects list page
2) Researched firebase realtime database api
3) Created test data in firebase realtime database
4) Worked on authentication flow, redirects to and from auth vs other pages when logged in
5) Recruited Marlo to assist in debugging process

9/17/2020 (Driver: Charles)
1) Created navbar with authenticated user icon
2) Created logic to display user icon based on authentication
3) Drop down menu with sign out button from user icon
3) Added clean up on onAuthStateChange to stop listening
4) Completed login logout flow

9/16/2020 (Driver: Thomas)
1) Created SignUp Page, including sign up function from firebase
2) Added React Router to app
3) Added React Router Links to sign in and sign up pages

9/14/2020
1) Styled the SignIn page with material ui input and button
2) Style for format of the page
3) Learned to override material ui component styling with makeStyle from material-ui/core

9/9/2020
1) Created Sign In page
2) Create withFirebase wrapper
3) Validated Sign Up and Sign In flow using the sign in form
4) Stored currently authenticated user in state (app.js)

9/8/2020
1) Played around with context and learned about its use
2) Created a test user in firebase
3) Spend time understanding firebase provider and consumer, particularly implementing consumer
4) Spent time talking about database use. Choose between cloud firestore and real time database. Chose real time database for simplicity and no need for complex queries
5) Thomas got git permission and was able to push
6) Learned more about debugging in react
* Next meeting implementing sign up and sign in also taking a look at setting up database for user info

9/2/2020
1) Troubleshoot discord screensharing
2) Setup firebase project on (hoang.thomas.p@gmail.com)
* Following along with https://www.robinwieruch.de/complete-firebase-authentication-react-tutorial
3) Import firebase settings to index.html
3) Began creation of firebase component
* Put firebase component on react context, making it available through the application

