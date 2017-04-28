Formide Drivers is the software used by Formide to connect with a 3D printer and interact with it.

It is built in C++, and it needs to be compiled as an add-on for NodeJS, which means it can be used as an external library for NodeJS, and will provide the necessary functions to control your printer from your NodeJS application.

To compile Formide-drivers on a device, you will need the following programs: terminal, node js, node-gyp (You can also use node-pre-gyp).

Instructions:

1. Go to the map `cd /path/to/formide-drivers`
2. Install dependencies: `npm install --save nan`
3. Clean and build using `node-gyp rebuild` or `node-pre-gyp rebuild`
4. The output is a binary called `Formidriver.node` located at `./build/Release`. You can import it an include it in your application.

Note: In case you use node-pre-gyp, the binary will be located at `./lib/binding`
