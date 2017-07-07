## [react-rails gem](https://rubygems.org/gems/react-rails/versions/1.7.1)

### Tutorial
[Part2](https://www.youtube.com/watch?v=CbdgaHCkfnw)
[Part3](https://www.youtube.com/watch?v=uIJ3-H2O6HA)

### [Documentation](https://github.com/reactjs/react-rails)

### Add **react-rails** to your `Gemfile`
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





