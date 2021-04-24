1. Create a server folder in the project's root directory (in this project called ServerSrc)
2. Navigate to the new server folder
$ cd ServerSrc
3. Initialize and set up the Node.js environment using npm
$ npm init
4. Install necessary node modules
$ npm install <node_module>
5. Run the server
$ npx nodemon --exec npx babel-node src/server.js