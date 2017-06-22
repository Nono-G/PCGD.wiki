The visualizer is a NodeJS local server sending pages to a web browser. NodeJS version 6 at least is required. You can run it with the scripts `v` or `visualizer` in the `visualizer/` directory
***
First you must install NodeJs, version 6.x.x at least (you can not just apt-get it, the version in the standards repos are not up-to-date), go to https://nodejs.org/en/ for installation instruction.

The visualizer has 3 dependencies to NodeJS packages, install them using npm (Node Packets Manager, which comes automatically with NodeJs).

    npm install express
    npm install body-parser
    npm install ejs

