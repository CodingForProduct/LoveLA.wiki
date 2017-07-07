[react-rails gem](https://rubygems.org/gems/react-rails/versions/1.7.1)

https://www.youtube.com/watch?v=CbdgaHCkfnw


http://www.rubydoc.info/gems/react-rails/1.7.1

### Add react-rails to your gemfile:
`gem 'react-rails'`

### And install:
`bundle install`

### Next, run the installation script:
`rails g react:install`

### This will:
+ create a `components.js` manifest file 
+ create an `app/assets/javascripts/components/` directory, where you will put your components
+ place the following in your `application.js`:
```
//= require react
//= require react_ujs
//= require components
```




