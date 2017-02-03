## Directory Map in development (after npm install)
```
├── app
│   ├── index.html
│   ├── app.js
│   ├── components
│   ├── dist
│   ├── database
│   ├── resources
│   │   ├── images
│   │   ├── style
├── documentation
├── node_modules
├── server.js
├── README.md
```

### app
Development folder. All application scripts are stored here.
#### components: Folder for individual components such as `Events`, `Profile`, etc
#### database: Folder for backend/model
#### resources: All css-related, images, fonts and styling features are stored here

### dist
Production folder. This is where gulp builds, and production files (bundled and minimized) are piped here.

### documentation
Folder for diagrams and important user/developer documents.

### node_modules
Running `npm install` with create this folder with all the necessary dependencies in it.