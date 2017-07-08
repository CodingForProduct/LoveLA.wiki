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

How do I fix these?

---

### Create, migrate, and seed our API's database:
$ `bundle exec rake db:create db:migrate db:seed`

### Boot from the top-level directory
$ `rake start`

Your browser should open localhost:3000 automagically.  
Behold, the most advanced and nutritious interface V8 has ever rendered.

### This is what returned when I ran `rake start`
$ `rake start`
```
20:26:16 web.1  | started with pid 8337
20:26:16 api.1  | started with pid 8338
20:26:18 web.1  | 
20:26:18 web.1  | > lookup-client@0.1.0 start /vagrant/food-lookup/client
20:26:18 web.1  | > react-scripts start
20:26:18 web.1  | 
20:26:18 web.1  | sh: 1: react-scripts: not found
20:26:18 web.1  | npm ERR! file sh
20:26:18 web.1  | npm ERR! code ELIFECYCLE
20:26:18 web.1  | npm ERR! errno ENOENT
20:26:18 web.1  | npm ERR! syscall spawn
20:26:18 web.1  | npm ERR! lookup-client@0.1.0 start: `react-scripts start`
20:26:18 web.1  | npm ERR! spawn ENOENT
20:26:18 web.1  | npm ERR! 
20:26:18 web.1  | npm ERR! Failed at the lookup-client@0.1.0 start script.
20:26:18 web.1  | npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
20:26:18 web.1  | npm WARN Local package.json exists, but node_modules missing, did you mean to install?
20:26:18 web.1  | 
20:26:18 web.1  | npm ERR! A complete log of this run can be found in:
20:26:18 web.1  | npm ERR!     /home/vagrant/.npm/_logs/2017-07-08T20_26_18_644Z-debug.log
20:26:19 web.1  | exited with code 1
20:26:19 system | sending SIGTERM to all processes
20:26:19 api.1  | terminated by SIGTERM
```

---

### [npm man pages](https://github.com/CodingForProduct/LoveLA/wiki/npm-man-page)

### Wrench is a dependency that is messing up the semantic-ui
**`client/package.json`**  
   change `"semantic-ui": "2.2.7"` to `"semantic-ui": "2.2.10"`

```
Wrench Dependency from derekslife was removed in 2.2.8

See: 6fcbf43

Plus there's already a comment regarding this on that commit:  
6fcbf43#commitcomment-22596505

https://github.com/Semantic-Org/Semantic-UI/issues/5479
I urge you to use 2.2.10 instead of 2.2.7
```

# AWESOME!!
I ran $ `rake start` and it ran!

---

## Onward - Understand how this endpoint works
https://www.fullstackreact.com/articles/how-to-get-create-react-app-to-work-with-your-rails-api/#option-1-use-the-starting-point-branch

### $ `bundle exec rails s -p 3001 -b 33.33.33.33`

http://33.33.33.33:3001/api/food?q=hash+browns
```
[{"description":"Fast foods, potatoes, hash browns, rnd pieces or patty","kcal":272.0,"fat_g":16.03,"carbohydrate_g":28.88,"protein_g":2.58},{"description":"Chick-fil-a, hash browns","kcal":301.0,"fat_g":17.36,"carbohydrate_g":30.51,"protein_g":3.0},{"description":"Denny's, hash browns","kcal":197.0,"fat_g":8.75,"carbohydrate_g":26.59,"protein_g":2.49},{"description":"Restaurant, family style, hash browns","kcal":197.0,"fat_g":8.75,"carbohydrate_g":26.59,"protein_g":2.49}]
```

## build the front-end application
https://www.fullstackreact.com/articles/how-to-get-create-react-app-to-work-with-your-rails-api/#here-we-go

### Ensure that you have `create-react-app` installed globally:

#### $ `npm i -g create-react-app`

And then at the top-level directory of the project we'll create our client app.  
We want the React app to be in a folder called client,  
so we'll just use that name in the **create-react-app** command:

#### $ `create-react-app client`  
**When I ran this I received this:**    
`fsevents@1.1.2" The platform "linux" is incompatible with this module`

**I Googled it:**  
https://github.com/yarnpkg/yarn/issues/1285  
**Run:**  
#### $ `yarn install --production`
```
$ yarn install --production
yarn install v0.27.5
info No lockfile found.
[1/4] Resolving packages...
[2/4] Fetching packages...
[3/4] Linking dependencies...
[4/4] Building fresh packages...
success Saved lockfile.
Done in 1.04s.
```

### This creates a new directory with the following file structure:
### $ `ls -1F client`
```
node_modules/
package.json
public/
README.md
src/
yarn.lock
```

Taking a look at client/package.json, we note a single dev dependency and react and react-dom under dependencies
### Mine looks like this (different from the tutorial)
**`client/package.json`**
```
{
  "name": "client",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "react": "^15.6.1",
    "react-dom": "^15.6.1",
    "react-scripts": "1.0.10"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

## What, exactly, is react-scripts?
### react-scripts

**react-scripts** is an NPM package specifically for use with create-react-app.  
It's the "black box" which contains the essentials:

+ Dependencies
    + Like Babel, ESLint, and Webpack.
+ Configuration
    + Config files for Webpack, Babel and ESLint, both for development and production.
+ Scripts
    + For instance, the command react-scripts start runs a script shipped with this package. It's responsible for ultimately booting the Webpack development server.
