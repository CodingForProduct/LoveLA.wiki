## [API Keys and Secrets](https://github.com/CodingForProduct/LoveLA/wiki/API-Keys-and-Secrets)  | [React-on-Rails Gem](https://github.com/CodingForProduct/LoveLA/wiki/React-on-Rails-Gem) | [React-rails gem](https://github.com/CodingForProduct/LoveLA/wiki/react-rails-gem) | [create-react-app](https://github.com/CodingForProduct/LoveLA/wiki/create-react-app)

https://www.fullstackreact.com/articles/how-to-get-create-react-app-to-work-with-your-rails-api/
6:07 PM
 wrench gem is out of date

## Heroku Deployment and Secrets 
#### Problem: How to collaborate
1. cloned using heroku git:clone -a lovela 
1. made sure I was up to date on master branch 
1. deployed updates with git push heroku master 
1. app did not work as expected because of missing environment variables 
1. added env variables from the command line using heroku config:add CLIENT_SECRET=xxxxxx for every variable needed to access yelp api 
1. redeployed using git push heroku master 
1. deployment succeeded! 