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

get npm from (http://github.com/isaacs/npm/downloads)[http://github.com/isaacs/npm/downloads]

unpack and build 

docs: (http://github.com/isaacs/npm)[http://github.com/isaacs/npm]

### express.js

express.js is a web development framework for nodejs 

    $ npm install express
