This is a toy web app that uses Fullstory, React, Firebase (Auth, Firestore, Cloud Functions, Hosting) and GitHub.

It's an experiment in how to track user activities in an interactive SPA while allowing the user some involvement when it comes to filing issues. The idea is to create a closer association with the user activities and the user filed issues which capture the active session urls that the user perceives the issue took place in. This could offer better customer support in certian situations.

Workflow:
1. Visit the demo: [https://fsghfb-example.firebaseapp.com/](https://fsghfb-example.firebaseapp.com/)
2. You will be redirected to Github to login (uses Firebase Auth - with redirect)
3. Once you sign in with github you will be returned to the application
4. You can click the plus and minus buttons to move the value of the counter
5. Lets say you have an issue with the app - "Hey the font for the counter is too small!" - click the "File an issue" button and you can submit an issue. But wait! there's more! When the dialog appears there is a list of time deltas and a question of when you observed the issue you are filing. Check the boxes for the FullStory sessions in which you observed the issue. Fill in the subject and body and click submit
6. Once the issue is filed you will get another dialog telling you it was successful and it will provide you a link to the github issue that was created when you submitted the form.

Looking at the github issue you can add comments etc. If you try to follow the FullStory URLs though... well you need to be a project collaborator under the FullStory account to see those.

## The plumbing

Firebase Hosting is used to serve the built react application
The react application has integrated the FullStory JS Lib
When you sign in with github an auth association is created against your github credentials - this is stored in Firestore (it's locked down and only the firebase functions can access it).
When you file an issue, it is sent to the firebase functions backend (which is wrapping an express application which then talks to Firestore). The Function implemented exposes a few endpoints:

### /issueFiler/github/webhook

A github webhook has been setup in this project to call this endpoint. Any github operation on issues will call this endpoint. I did not implement any real logic here but as noted in the comments there are some interesting things that could be done (time permitting)

### /issueFiler/user/githubtoken

This is called from the client (using an auth bearer token to protect the endpoint) to store the GitHub Token Credential of the user. The endpoint stores this in firestore for retrieval later when an issue gets filed.

### /issueFiler/submitIssue

This is the meat of the logic. This endpoint takes a submitted issue and creates a github issue for this project. The result of creating the issue with the GitHub REST api is that GitHub then triggers a webhook call (see above for the webhook info). The function endpoint also stores a copy of the information submitted in case more processing needs to be done in the future (eg. some sort of admin or manager dashboard maybe?)

### /issueFiler/getSessonList

This endpoint uses the FullStory REST api to get a list of recorded session urls attached to the current app user. This data is used by the client app to help render part of the form when filing an issue.

### /issueFiler/alive

Sanity check endpoint - no auth needed - lets you check that the firebase function is alive and well.