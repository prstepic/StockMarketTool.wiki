1. Install Vue CLI
$ npm install -g @vue/cli

2. Navigate to root of project (stockMarketTool/)

3. Use Vue CLI to set up vue project at a desired folder (in this project: 'client')
$ vue create client
Default ([Vue 2] babel, eslint)

4. Navigate to front-end folder (stockMarketTool/client/)

5. To run the front-end independently using a npm created service
$ npm run serve

6. Add Vue router to the project
(within front-end directory)
$ vue add router


Vue Router
Vue Router will create a "router" and "views" folder directory
"views" will contain files automatically created, these can be removed. The vue files in this directory represent the pages on the web app.
The router folder contains a script file "index.js". The views needs to be imported into this .js file and added to the routes variable.

