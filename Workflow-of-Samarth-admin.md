### How to run Samarth admin console :
1. fork the repo
2. clone repo using **git clone https://github.com/Samagra-Development/x-admin-samarth.git**.
3. In the root directory run the docker **docker-compose up -d --build**.
4. navigate to portal folder **cd portal**.
5. Then run **npm run dev** to run the application .
6. Hit **http://localhost:3000/** in the browser.


### Folder structure
### api - 
It contains backend services.
### portal - It contains frontend  flow. 
       ### Components - This folder contains login ,React-Admin
          ### login- Here we have login form and login config.
          ### react-admin - Here we begins our application app.j.
                      - If we want to add side bar component then we have to add component in to config file under layout folder.
                      - In app.js we have configartions of Hasura, appoloclients
          ### Custom Hasura - Where we are writing custom query with Hasura.
                        - Custom queries are there in side the record folder, and need to call them in to customFeild.js to work with Hasura.
to know more about:
React Admin: https://marmelab.com/react-admin/
Hasura: https://hasura.io/
