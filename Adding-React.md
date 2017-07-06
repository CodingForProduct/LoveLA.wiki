rails new lovela_react --database=postgresql

https://www.pluralsight.com/guides/ruby-ruby-on-rails/building-a-crud-interface-with-react-and-ruby-on-rails

https://learnetto.com/blog/3-ways-to-use-react-with-ruby-on-rails-5
https://learnetto.com/users/hrishio/courses/the-complete-react-on-rails-5-course

https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=10&cad=rja&uact=8&ved=0ahUKEwizurSxye7UAhXo3YMKHST8Cv4QFghiMAk&url=https%3A%2F%2Fshakacode.gitbooks.io%2Freact-on-rails%2Fcontent%2Fdocs%2Ftutorial.html&usg=AFQjCNHK9IXM5DMQ10cVA-smvOO2-PauBg

http://developer.metro.net/introduction/tp-information-feed/overview/
geocode — get lat/long for intersections, addresses and landmarks
proximity — get the distance between two points
shape — get a coordinate list for a given route ID

http://developer.metro.net/introduction/tp-information-feed/overview/

http://webservices.nextbus.com/service/publicXMLFeed?command=routeList&a=lametro
6:43 PM

------------

https://dev.to/rob__race/27-gems-i-use-in-almost-every-project

[YARN](https://yarnpkg.com/en/) FAST, RELIABLE, AND SECURE DEPENDENCY MANAGEMENT  
[Yarn Installation](https://yarnpkg.com/lang/en/docs/install/)  
[Yarn Usage](https://yarnpkg.com/en/docs/usage)

1. How to use Javascript npm
2. How to use Javascript yarn
3. How to use Ruby bundler
4. Workflow Walkthrough - covers the various steps involved with group projects  such as starting a repo, creating tasks, making commits, making pull requests, and merging into master.

Still need to do a video about python pip, walkthrough of the express & flask app, and goals for the week.

https://www.youtube.com/channel/UCwffrMtdUuNBJW2itK2E3jg (edited)

### Webpack
module bundler

### Foreman
Foreman can help manage multiple processes that your Rails app depends upon when running in development. It also provides an export command to move them into production.  
http://railscasts.com/episodes/281-foreman

React Ruby and Webpack on Rails

[The Basics of RVM](https://rvm.io/rvm/basics)  
$ `rvm use ruby-2.1.1`


[RailsConf 2017: React on Rails by Jo Cranford](https://www.youtube.com/watch?v=GW9qgIYfzEI)
Jest for unit test  
Shallow test


### (React On Rails Tutorial Series, Part 1, History and Motivation](https://www.youtube.com/watch?v=F4oymbUHvoY)
### [React On Rails Tutorial Series, Part 2, Basic Tutorial Walkthrough](https://www.youtube.com/watch?v=_bjScw60FBk&feature=youtu.be)
https://shakacode.gitbooks.io/react-on-rails/content/docs/tutorial.html

### Install Node
#### `$ nvm install node`


```
Downloading https://nodejs.org/dist/v8.1.3/node-v8.1.3-linux-x64.tar.xz...
######################################################################## 100.0%
Now using node v8.1.3 (npm v5.0.3)
Creating default alias: default -> node (-> v8.1.3)
```

#### $ `nvm alias default node`
`nvm alias default node`

#### $ `nvm list`
```
         v5.0.0
->       v8.1.3
         system
default -> node (-> v8.1.3)
node -> stable (-> v8.1.3) (default)
stable -> 8.1 (-> v8.1.3) (default)
iojs -> N/A (default)
```

### Install Ruby version 2.4.1
#### $ `rvm install 2.4.1`

#### $ `rvm list rubies`
```
rvm rubies

   ruby-2.1.4 [ x86_64 ]
   ruby-2.2.1 [ x86_64 ]
   ruby-2.2.2 [ x86_64 ]
 * ruby-2.3.0 [ x86_64 ]
   ruby-2.4.0 [ x86_64 ]
=> ruby-2.4.1 [ x86_64 ]

# => - current
# =* - current && default
#  * - default
```
#### $ `rvm use 2.4.1`

### Install Foreman
#### $ `gem install foreman`

### [Add the React on Rails Gem](https://rubygems.org/gems/react_on_rails)
**`Gemfile`**
```
gem 'react_on_rails', '~> 8.0', '>= 8.0.3'
```

#### $ `bundle`
#### $ `rails generate react_on_rails:install`
```
Did not find spec/rails_helper.rb or spec/spec_helper.rb to add
  # Ensure that if we are running js tests, we are using latest webpack assets
  # This will use the defaults of :js and :server_rendering meta tags
  ReactOnRails::TestHelper.configure_rspec_to_compile_assets(config)


What to do next:

  - Include your webpack assets to your application layout.

    <%= javascript_pack_tag 'main' %>

  - Ensure your bundle and yarn installs of dependencies are up to date.

      bundle && yarn

  - Run the foreman command to start the rails server and run webpack in watch mode.

      foreman start -f Procfile.dev

  - Visit  and see your React On Rails app running!

```
#### $ `bundle && yarn`

#### $ `foreman start -f Procfile.dev`

For my application I changed the IP in the Procfile  
`web: rails s -p 3000 -b 33.33.33.33`  
https://bkamau.github.io/2016-04-01-Setting-up-vagrant-in-Ubuntu/

Venetya, when you run it take out the binding.  
I need this to run it on my Virtial Machine/  
Change this:  
**`Procfile`**
```
web: rails s -p 3000 -b 33.33.33.33
client: sh -c 'rm -rf public/webpack/development/* || true && cd client && bundle exec rake react_on_rails:locale && yarn run build:development'
```
To this:  
**`Procfile`**
```
web: rails s -p 3000 
client: sh -c 'rm -rf public/webpack/development/* || true && cd client && bundle exec rake react_on_rails:locale && yarn run build:development'
```















