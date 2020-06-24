***Disclaimer***: This page is a work in progress.

# Frontend discussion
While the backend architecture has been thoroughly discussed, there still remain many questions on the frontend.  This wiki will serve as a place to establish standards for the frontend of the project. 
## Architecture
### Discussion
The current architecture calls for the client(react app) to be deeply nested into the folder structure of the backend, and tightly coupled with the backend. 
#### Decoupling 
I propose that we look at the client server relationship in a way that they are separated.  We could possible treat the backend as a blackbox api to be consumed by the different clients.  The mobile client would be taken out of the backend project along with the web client. This would enable all of the parts to be worked on separately. Decoupling would enable a less complicated build and testing pipeline for each piece of the project. 
#### Developer freedom
Having things decoupled gives developers options on which tools they want to use.  Like Vim? So be it.  Can't live without VScode? That's all you!
#### Folder structure
We could enclose the entire project in a new structure to make it easier to navigate and onboard contributors. The structure I see is having a Client and Server folder as the top level folders of the project.  The Server or Api folder would consist of the C# backend while the Client folder would consist of the frontend.
#### Deployment
With the frontend and backend separate, we increase the ways in which we can deploy the application. The backend API (api.paintedprosthetics.com for example) could be hosted in any way, as long as it is accessible by the client.  On the client side, this leaves us options such as deploying the frontend on netlify and placing it behind a cdn. 
## Styling