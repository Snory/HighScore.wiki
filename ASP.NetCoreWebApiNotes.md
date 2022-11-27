# Adding new entity
## What

Adding new entity to the contex

## Why

To extended capabalities of the API

## How

* Add entity to the project HighScore.Domain
* Add context of newly created entity to Highscore.Data.HighScoreContext
* Run migration
* Add repository class at Highscore.Data.Repositories
* Create DTO (data transfer object) on Highscore.Domain.Model
* Create profiles for automapper

# Connection string in appsetting.json with EF
## What

Using connection string defined in appsetting.json while:
* being able run EF migration from package manager with simple commands rather then links to another project 
* without referencing EF from different project

## Why

In order not to have hardcoded connection string in .cs files

## How