To get this to work, you need to first install Node.js. Instructions here:

https://nodejs.org/en/download/

Open up a command prompt for the rest. You need to install Express, which gives a basic web server. After that, I am not sure; this is what I added for the debvelopment process: nodemon (for development, it reloads when files are changed), serve-favicon (for the favicon), and express-generator (to create the files):

```
npm install express --save
npm install -g nodemon
npm install serve-favicon
npm install express-generator -g
npm init
```

I also installed AVA for testing (and in `ava\lib\concordance-options.js' replaced blue with cyan, so I could read the output).

The next few steps create the framework (using pug as a templating engine), and set stuff up.
```
express --view==pug rpg
cd rpg
npm install
npm audit fix
```
At this point you can copy the files from GitHub.


I am pretty sure there will be an easier way to do it, probably installing Node.js, then cloning the repository, and then at a command prompt typing 'npm init' and/or 'npm install'.