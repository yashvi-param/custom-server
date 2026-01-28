<img width="1745" height="858" alt="Screenshot 2026-01-28 184729" src="https://github.com/user-attachments/assets/effb5795-a70e-4640-9fc5-7e6ba1924116" />

Custom Server Using HTTP

📝 Description

This project demonstrates how to create a basic Node.js server using the built-in HTTP core module.
The server listens on a specific port and sends a simple text response to the client.

🛠️ Technologies Used

Node.js

HTTP Core Module

JavaScript (ES Modules)

📂 Project Structure
1.custom-server-using-http/
│── index.js
│── package.json

📦 package.json
{
  "name": "1.custom-server-using-http",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "type": "module",
  "scripts": {
    "start": "node index.js"
  },
  "license": "ISC"
}

📄 Server Code (index.js)
import http from "http";

const server = http.createServer((req, res) => {
  res.end("Hello from node server");
});

const port = 5000;

server.listen(port, (err) => {
  if (err) {
    console.log(err);
  } else {
    console.log("Server running on port", port);
  }
});

▶️ How to Run the Project

Install Node.js
Download from: https://nodejs.org

Install Dependencies
(No external dependencies required)

Start the Server

npm start


Open Browser

http://localhost:5000

📌 Output
Hello from node server

🧠 Learning Objectives

Understanding Node.js core modules

Creating a custom HTTP server

Handling requests and responses

Using ES module syntax (type: module)

Running Node applications with npm scripts

✅ Future Enhancements

Add routing

Send JSON responses

Use Express.js
