# Setup howto
## Ubuntu Server 10.04

### g++

Required to compile stuff

```apt get install g++```

### openssh-server

Access the server from port 22 

      $ apt-get install openssh-server

### nodejs

nonblocking webserver

      $ wget http://nodejs.org/dist/node-v0.2.0.tar.gz
      $ tar -xvf node-v0.2.0.tar.gz
      $ cd node-v0.2.0
      $ ./configure && make && sudo make install

### npm
npm is a apt-get like tool to get nodejs packages

    $ curl http://npmjs.org/install.sh | sh

docs: [http://github.com/isaacs/npm](http://github.com/isaacs/npm)

### express.js

express.js is a web development framework for nodejs 

    $ npm install express

## Windows

### node.js

* Download the Windows node executable at <http://nodejs.org/#download>.

* Put the executable in a folder somewhere (let us say the "node" folder).

### express.js

Windows has no npm to help you get express or its dependencies.  Don't fret, you can do it manually.

* Create a subfolder in the "node" folder called "node_modules".

* Get "express" by visiting <https://github.com/visionmedia/express>.  Download, extract the .zip file to your "node_modules" folder.  It probably now has a name like "visionmedia-express-2.4.3-0-gc72abc5-1".  Rename it just "express".  It is now available in node.js through `var express = require('express')`.

* Get the dependencies of "express" and put them in the "node_modules" folder in the same way.  You can check "express/package.json" to see what the dependencies are, but as of this writing they are:

    connect:  Get it from <https://github.com/senchalabs/connect>.

    commander:  Get it from <https://github.com/visionmedia/commander.js>.

    mime:  Get it from <https://github.com/bentomas/node-mime>.

    qs:  Get it from <https://github.com/visionmedia/node-querystring>.

### Running node

Open a command prompt, navigate to your "node" folder, and type `node`.  You are now in the node environment.

To run a script (say "script.js"), place the script in the "node" folder, navigate to the "node" folder, and type `node script`.  It's that easy.