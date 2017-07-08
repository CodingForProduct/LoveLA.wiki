## [How to get "create-react-app" to work with your Rails API](https://www.fullstackreact.com/articles/how-to-get-create-react-app-to-work-with-your-rails-api/)

### git clone the repository
$ `git clone git@github.com:fullstackreact/food-lookup-demo-rails`

### $ `ls -1F`
```
app/
bin/
client/
config/
config.ru
db/
flow-diagram.png
Gemfile
Gemfile.lock
lib/
log/
node_modules/
package-lock.json
Procfile
public/
Rakefile
README.md
test/
vendor/
```

This is where the server lives (aptly, server.js). 

Inside of the db folder is a sqlite database containing the nutrition data. **`db/development.sqlite3`**

The package.json in this folder specifies the dependencies for the server.
**`client/package.json`**
```
{
  "name": "lookup-client",
  "version": "0.1.0",
  "private": true,
  "proxy": "http://localhost:3001/",
  "devDependencies": {
    "enzyme": "2.4.1",
    "react-addons-test-utils": "15.4.0",
    "react-scripts": "0.8.5"
  },
  "dependencies": {
    "babel-plugin-transform-class-properties": "6.22.0",
    "react": "15.4.0",
    "react-dom": "15.4.0",
    "semantic-ui": "2.2.7"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

## I don't see server.js
Searching 1209 files for "server.js"  
0 matches across 0 files

### $ `ls -1F client`
```
package.json
public/
semantic/
semantic.json
src/
```

We have a Gemfile at the root of our app and a package.json in the client directory.   
The client and the server specify their own dependencies independently.   
For all intents and purposes, they are **two completely separate apps** that could exist in their own discrete git repos.

### Let's install the dependencies for both:
Describe what is this doing
 
#### $ `bundle && cd client && npm i && cd ..`
```
+ npm WARN deprecated gulp-clean-css@2.4.0: breaking changes from clean-css 4.x. Please install gulp-clean-css 3.x
+ npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
+ npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
+ npm WARN deprecated graceful-fs@1.2.3: graceful-fs v3.0.0 and before will fail on node releases >= v7.0. Please update to graceful-fs@^4.0.0 as soon as possible. Use 'npm ls graceful-fs' to find it in the tree.
+ npm ERR! code E404
+ npm ERR! 404 Not Found: wrench@https://github.com/derekslife/wrench-js/tarball/156eaceed68ed31ffe2a3ecfbcb2be6ed1417fb2

+ npm ERR! A complete log of this run can be found in:
+ npm ERR!     /home/vagrant/.npm/_logs/2017-07-08T19_49_45_721Z-debug.log
```

---

### Please install gulp-clean-css 3.x
[gulp-clean-css](https://www.npmjs.com/package/gulp-clean-css)  
$ `npm install gulp-clean-css --save-dev`

$ npm update -g minimatch@3.0.2
$ npm update -g graceful-fs@^4.0.0
