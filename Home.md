Sample code showing how user authentication can be performed by using username/password. Used Koajs as server framework, passport as authentication middleware and mongodb as back-end database.

**Prerequisites:**  
Node 8 or greater (for async/await support)  
Mongodb 3.4 or greater (for advance query support)  

nodemon should be installed globally  
babel-node should be installed globally

**Instructions:**  
npm install (To install all dependencies)  
Add configuration like server port and mongodb url in server/config.js 
npm run start (to run server on configured port)   

On login to http://localhost:<configured port> you would see a login page  
Login with aripra/aripra to see sample home page  
Login with any other username to see login error  

