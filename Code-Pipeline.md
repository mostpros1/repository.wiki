# CI/CD Pipeline

This article details how this project's continuous integration and continuous deployment pipeline, CI/CD for short, is set up.

## Web application

The web application is hosted on Amplify Hosting. This comes with the added benefit that using GitHub branches for different stages of development is made easy. We now have 2 branches in use, which will become 3 branches in the near future. These 3 branches are:

- `main`: The production branch; latest stable version of the web application.
- `testing`: NOT IN USE. The branch tests are ran on; conditions regarding this branch are to be decided.
- `acceptance`: The development branch; the place all changes are merged to and tested before being merged with main.

We currently only have a `staging` backend environment that is used on both `main` and `acceptance`, but this should be changed to have a separate branch for `main` and the other branches. Possible names for the `main` backend include: `main`, `prod`, `production`, `live`, `current`.

## Mobile app

The mobile app has yet to be built and hosted somewhere. These things are in the works and will hopefully be taken care of soon enough.