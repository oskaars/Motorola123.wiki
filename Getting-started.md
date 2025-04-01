### Prerequisities
Before running the Gambit+ Project, ensure that you have the following installed:
1. Node.js (Latest LTS version recommended)
2. npm (Node Package Manager)
3. Git

### Cloning the Project
Clone the Project from GitHub repository:
```sh
git clone https://github.com/oskaars/Motorola123
```

### Installing dependencies
Navigate to the Project folder and install dependencies:
```sh
npm install
```

### Running the webapp locally
To start the development server locally, run:
```sh
npm run dev
```
By default, app will run on [http://localhost:3000](http://localhost:3000).

### Running the backend server locally
To run the backend server, in another terminal window run:
```sh
node src/app/api/server.js
```

### Running the chess engine
The chess engine responsible for the AI in mode "Play Computer" can be downloaded from a supplementary repository [https://github.com/ggodpl/mchess-rust](https://github.com/ggodpl/mchess-rust). It is not needed for playing locally and on LAN.