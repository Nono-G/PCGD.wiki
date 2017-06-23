
### Clone it all

    sudo apt-get install git
    cd \~
    mkdir git
    git clone ...git

### Install nodejs

You need version 6+. On ubuntu this may be tricky. 
Try [this](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04), and if it does not work, [this](https://askubuntu.com/questions/786272/why-does-installing-node-6-x-on-ubuntu-16-04-actually-install-node-4-2-6). 
Next put the appropriate packages:

    npm express body-parser ejs

You can now test the visualizer:

    cd PCGD/visualizer
    ./v

should give an error about `graph0` missing. 

### Compile the java

The easiest is to open the projet in Eclipse (e.g. eclipse-neon) via `new Java project...`, `Location: ~/git/PCGD` and then run it. 

Finally, place yourself in `~/git/PCGD` and follow running instructions. 


