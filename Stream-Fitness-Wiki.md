
# DTH Manual

## Summary

1. Technologies
2. Running Stream Fitness
3. System Resources
4. System Rules
5. Releases
6. Next Steps

## 1. Technologies

Ruby 2.7.4
JavaScript
HTML
CSS

## 2. Running DTH

First, is necessary to clone the project from main branch: `git clone git@github.com:sygnalgroup/dth-api.git`

After clone, got to the project folder and run `bundle` and then `yarn` commands to install all gems of the project.

Run `rails db:create` to create the project database.

Run `rails db:migrate` to apply all Schema alterations.

To use this project properly, is necessary to replace the credential files inside the project. Ask for an administrator the updated credential files, then go to project folder **Config** > **Credentials** and replace the files. With system console, run `EDITOR=nano rails credentials:edit --environment development` command to edit **YOUR** database information access (username and password).



## 3. System Resources

eeee

## 4. System Rules

## 5. Releases

## 6. Next Steps