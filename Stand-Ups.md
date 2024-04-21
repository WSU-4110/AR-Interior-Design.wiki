# StandUps
<!--- Standups go under here, Goal is to meet twice a week --->
***
## 4/18/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Gave up on Unity integration and third party AR solutions as they were not working and took too much time.
- Prioritized fixing bugs and cleaning up issues within the application and backend.
     
**Jessee Horton**
- Was unable to get LeanTouch integrated into unity project for item rotations and transitions.
  
**Kassem Ataya**
- Finished search/filter bar functionality.
  
**Mohammad Sulaiman**
- Retouched up the UI for item card and shopping cart pages.
    
**Rory Lange**
- Ran a complete testing session on application and was able to point out bugs and flaws within the program which was fixed by Bryan 
    
**16th**
- N/A

***
## 4/11/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Tried to integrate a 3rd party solution `viroAR` into the project but was not able to build onto Android due to a duplicate dependency with google arcore and arcore_client libraries. Researched and was unable to find solutions to the rare error, it is likely that the project configurations are corrupted or not compatible.
- Attempted to build out the unity integration onto Android as well but ran into the same issue with dupllicate google arcore and arcore_client library within Gradle.
     
**Jessee Horton**
- Continued to work on finishing Unity functionality for item transition and rotations.
  
**Kassem Ataya**
- Got an early version of the search/filter bar functionality working but needed more time to fix some bugs with it.
  
**Mohammad Sulaiman**
- Flushed out and fully finished the shopping cart functionality and its backend connectivity. 
- Tried following different documentation on potential fixes for the iOS XCode project deployment errors but was not yet successful.
    
**Rory Lange**
- Prioritized finding compatible unit test frameworks and wrote out unit tests.
    
**16th**
- N/A

***
## 4/4/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Began using alternative react native libaries which ended up failing due to not being compatible with Expo framework.
     
**Jessee Horton**
- Began working on Unity transition and rotations on Android.
- Worked on trying to build the react native unity android version but was unable to configure the files.
  
**Kassem Ataya**
- Began working on the search functionality to filter items within the Catalogs page. Blocked due to the complexity of the backend intertwining the items and store brand databases.
  
**Mohammad Sulaiman**
- Continued to attempt to resolve iOS build errors since we were pretty close to getting the project to run. Was able to resolve internal react native build errors but then xCode build failed when trying to deploy onto his iphone.
    
**Rory Lange**
- Continued to help figure out the iOS build errors alongside mohammad
    
**16th**
- Entire team spent over an hour trying to resolve build errors and integrate unity projecti nto the react native application.

***
## 3/28/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Was unable to build to iOS due to having Windows instead of MacOS.
     
**Jessee Horton**
- Began working on Unity transition and rotations on Android.
- Worked on trying to build the react native unity android version but was unable to configure the files.
  
**Kassem Ataya**
- Began working on the search functionality to filter items within the Catalogs page. Blocked due to the complexity of the backend intertwining the items and store brand databases.
  
**Mohammad Sulaiman**
- Ran into react native build issues related to Cocopods and Pod install when building to iOS on his MacBook Air. 
- Was very close to resolving all errors but ran into a unique issue where a mandatory file had compilation errors from the React Native Unity View library in the build.
    
**Rory Lange**
- Also attempted to run an iOS build and resolve the errors with react native unity on his MacOS.
    
**16th**
- Entire team spent over an hour trying to resolve build errors and integrate unity projecti nto the react native application.


***
## 3/26/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Began testing with alternative Unity integration libraries
     
**Jessee Horton**
- No new updates, was unable to work on project 
  
**Kassem Ataya**
- Began working on item search/filtering functionality
  
**Mohammad Sulaiman**
- Finished items details card page linking with Rory's new changes and the backend
- Was unable to merge branch due to several merge conflict and file changes, did not want to touch Rory's branch so left it alone
    
**Rory Lange**
- Resolved merge conflicts between Mohammads branch and his. Then sent out a PR for the changes to merge into mainline.
    
**16th**
- None


***
## 3/21/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Created and store user values into the database and associated them with Authentication
- Allowed authentication to persist between sessions, meaning you can automatically get logged in upon visiting app
- Finished user item favorites implementation
     
**Jessee Horton**
- Added the ability to place multiple different objects into unity AR project
  
**Kassem Ataya**
- Researched different AR libraries that can be utilized in the project instead of Unity. Not successful
  
**Mohammad Sulaiman**
- Finished items details card page linking with Rory's new changes and the backend
- Finished Shopping Cart functionality
    
**Rory Lange**
- Completed linking the backend with the Catalogs page
- Updated previous code to have light and dark theme support
    
**16th**
- Attempted to build out iOS Unity Integration using Mohammad's MacBook air but ran into Build errors with CocoPods and Pod install.

***
## 3/19/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Ran into issues integrating Unity due to having an iOS phone and a Windows laptop. A macOS laptop is required to develop for iOS phones.
- Began working on user Favorites implimentation
     
**Jessee Horton**
- No current updates, was unable to find time to work on the project
    
**Mohammad Sulaiman**
- Began updating the items details page to work with the backend.
- Picked up the Shopping cart task and started the implementation of that page.
    
**Rory Lange**
- Began linking the catalogs page with the data from the backend using Kassem's work from Sprint 1.
    
**16th**
- None

***
## 3/1/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Researched ways to integrate Unity into ReactNative and alternative ReactNative AR libraries
     
**Jessee Horton**
- No current updates, was unable to find time to work on project
    
**Mohammad Sulaiman**
- No current updates, was unable to find time to work on project
    
**Rory Lange**
- Attempted to incorporate dark and light themes into project.
    
**16th**
- Bryan mentioned that light and dark themes was already implemented in his changes, Rory can use that as a reference and implement them into his changes.

***
## 2/29/24
##### StandUp - Bryan Lor, Jessee Horton, Kassem Ataya, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Fixed the issue with routing by restructuring the layout of the application and declaring an index for each layout.
     
**Jessee Horton**
- Was able to build out the new Unity AR version onto Android but there are sizing issues.
    
**Mohammad Sulaiman**
- Built out the Unity AR version onto iOS for testing and for Sprint 1 presentation.
    
**Rory Lange**
- Did more PRs and tested all new changes. 
- Helped merge branches together into main.
    
**Kassem Ataya**
- Implemented the Firebase data retrieval logic into the application
    
**16th**
- None

***
## 2/27/24
##### StandUp - Bryan Lor, Jessee Horton, Kassem Ataya, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Finished Configuring and linking Firebasse into project
- Created Authentication system to allow creating users and logging in
     
**Jessee Horton**
- Added plane detection and creation into Unity AR Project to allow items to be placed ontop of real-world objects
    
**Mohammad Sulaiman**
- Finished items details dynamic page but had issues with combining his changes with Rory's item card modifications.
    
**Rory Lange**
- Did some PRs and tested the application, identified a few issues with the page routings throwing a page does not exist error.
    
**Kassem Ataya**
- Began setting up a connection to the database documents to allow data retrieval from Firebase.
    
**16th**
- Mohammad needed help merging his changes with Rory's item card changes since they both are working on related items card functionality. Rory helped and cleared out the merge conflicts by pulling Mohammads changes directly into his branch.



***
## 2/22/24
##### StandUp - Bryan Lor, Jessee Horton, Kassem Ataya, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Began working on setting up Firebase and integrating into the project.
     
**Jessee Horton**
- Was able to build out an early example of the Unity AR project onto Android and showcased to team.
    
**Mohammad Sulaiman**
- Began learning and researching dynamic routes within React Native
- Had an early example of the dynamic item details page loading dummy information upon clicking Item Cards
    
**Rory Lange**
- Flushed out item cards and allowed them to be rendered dynamically
- Created local dummy values for instantiating items in the Catalogs page
    
**Kassem Ataya**
- Facing issues with project setup and was unable to begin working.
    
**16th**
- Kassem needed help setting up projects and dependencies. Other team members needed help with Unity setup as well.


***
## 2/20/24
##### StandUp - Bryan Lor, Jessee Horton, Kassem Ataya, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Began working on setting up Firebase and integrating into the project.
     
**Jessee Horton**
- No current new update, did not have time to work but will begin to implement more functionality when available
    
**Mohammad Sulaiman**
- Dynamic items detail pages is almost finished, just needed minor touch UI touchups.
- Began looking into a review system library to add as a component into the items details.
    
**Rory Lange**
- Fixed some styling inconsistencies within items cards
- Items cards and Catalog page is finished
    
**Kassem Ataya**
- No current new update, did not have time to work
    
**16th**
- None

***
## 2/15/24
##### StandUp - Bryan Lor, Jessee Horton, Kassem Ataya, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Researched on the stack and AR implementation with React-Native.
- Configured the expo routers for all tabs within the project.
- Created a basic unity AR project with a cube but was unable to build it out.
     
**Jessee Horton**
- Imported and configured some assets into unity for AR
    
**Mohammad Sulaiman**
- Ran into issues with github and was unable to properly create a branch
    
**Rory Lange**
- Learned some fundamentals of ReactNative
- Completed an early prototype of item cards that displays on the catalog page.
    
**Kassem Ataya**
- Needed help understanding how our project was configured since we are using Expo-Router 3.
    
**16th**
- Helped Mohammad with GitHub branch merge conflicts. Ended up having to create a new branch that directly cloned Rory's branch in the Github UI.

***
## 2/13/24
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Created mockup UI for the application intro, login, and items catalog tab.
- Configured the Expo project for the group.
     
**Jessee Horton**
- Began Unity AR setup.
    
**Mohammad Sulaiman**
- Began working on dynamic items details page.
    
**Rory Lange**
- Began working on items catalog page.
    
**Kassem Ataya**
- Facing issues with project setup and was unable to begin working.
    
**16th**
- Kassem needed help setting up projects and dependencies. Other team members needed help with Unity setup as well.
    
    
<!--- Template for Standups Below
***
## Date
##### StandUp - Bryan Lor, Jessee Horton, Mohammad Sulaiman, RoryLange
**Bryan Lor**
- Did blah blah 
     
**Jessee Horton**
- 
    
**Mohammad Sulaiman**
- 
    
**Rory Lange**
- 
    
**Kassem Ataya**
- 
     
**Safin Hossain**
- 
    
**16th**
- 
    

 --->