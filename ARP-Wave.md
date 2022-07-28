# ARP Wave Manual

## Summary
### 1. What is ARP Wave?
### 2. Technologies
### 3. Running Stream Fitness
### 4. System Resources
**4.1 Dashboard**

**4.2 Devices**

**4.3 Categories**

**4.4 Users**

**4.5 Protocols**

**4.6 Library**

**4.7 Payments**

**4.8 Support**

**4.9 Terms of use**
### 5. System Rules
### 6. Releases
### 7. Next Steps

## 1. What is ARP Wave?

ARP Wave is basically a system to manage a routine of exercises.  :grimacing:

## 2. Technologies

Ruby v2.7.4

Rails v6.1.4

Mysql2 v0.5.3

## 3. Running ARP Wave

First, is necessary to clone the project from main branch: `git@github.com:sygnalgroup/arp-wave-api.git`

After clone, got to the project folder and run `bundle` and then `yarn` commands to install all gems of the project.

Run `rails db:create` to create the project database.

Run `rails db:migrate` to apply all Schema alterations.

To use this project properly, is necessary to replace the credential files inside the project. Ask for an administrator the updated credential files, then go to project folder **Config** > **Credentials** and replace the files. With system console, run `EDITOR=nano rails credentials:edit --environment development` command to edit **YOUR** database information access (username and password).

On terminal, run `rails s` and in another terminal tab run `./bin/webpack-dev-server` and the system should be able to be used at any navigator with the link `http://localhost:3000/`. Another way to execute this project is running `foreman start -f Procfile.dev`, then will not be necessary use two different terminals.