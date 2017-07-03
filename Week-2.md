# [Coding For Product](https://github.com/CodingForProduct/cfp_website)

# Week 2 - July 2 / 8
SUNDAY | MONDAY | TUESDAY | WEDNESDAY | THURSDAY | FRIDAY | SATURDAY
-------|--------|---------|-----------|----------|--------|----------
[2](https://github.com/jendiamond/venjen/wiki/Week-1#sunday-july-7-2017) | [3](https://github.com/jendiamond/venjen/wiki/Week-1#monday-july-3-2017) | [4](https://github.com/jendiamond/venjen/wiki/Week-1#tuesday-july-4-2017) | [5](https://github.com/jendiamond/venjen/wiki/Week-1#wednesday-july-5-2017) | [6](https://github.com/jendiamond/venjen/wiki/Week-1#thursday-july-6-2017) | [7](https://github.com/jendiamond/venjen/wiki/Week-1#friday-july-7-2017) | [8](https://github.com/jendiamond/venjen/wiki/Week-1#saturday-july-8-2017)

---

## SUNDAY, July 2, 2017

---

### Our Tech stack
### Sketches/wireframes for the project
### User test the sketches/wireframes
### Tasks in the backlog
### README

---

## Lectures

1. Tips for searching for answers and debugging
1. Frontend
    + Intro to visual design for developers - Brooke Kao
    + Intro to html and css frameworks - Mallory Reulman
1. Backend
    + Frameworks and libraries
    + Intro to databases

### Goals

- [ ] Start coding
- [ ] Pick a persistence strategy

---

## MONDAY, July 3, 2017
Attempted creation of scaffolding using 

`rails new LoveLA -d postgresql `

The pg gem failed to install. Researching solution.

I was able to resolve the problem using

`brew update; brew install postgresql`

from the command line. Brew reported that postgresql was already installed, it just wasn't linked. To create the symlinks I had to enter this at the command line:

`brew link --overwrite postgresql`

Once the symlinks were successfully created I was able to install the gem.

### Adding a user for our app 
I launched PGAdmin and added a new role (lovela) and a new database (lovela).
The next step was to modify the database.yml file in the Rails project with the appropriate login info under the 'development' area.

`development: `
  `<<: *default `
  `adapter: postgresql `
  `encoding: unicode `
  `database: lovela `
  `pool: `
  `username: lovela `
  `password: lovela `

With these details completed, the web server can now be launched on my local machine.

---

## TUESDAY, July 4, 2017



---

## WEDNESDAY, July 5, 2017



---

## THURSDAY, July 6, 2017



---

## FRIDAY, July 7, 2017



---

## SATURDAY, July 8, 2017



---

