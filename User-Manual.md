# User Manual
## Table of Content
1. [Getting Started](#getting-started)
2. [How to Use](#how-to-use)
3. [Troubleshooting](#troubleshooting)
4. [FAQ: General](#faq-general)
5. [FAQ: Operational](#faq-operational)
  * [How to run the server locally](#1-how-to-run-the-server-locally)

## Getting Started
ProjectHands is a Web Based system aimed to automate the management of charity Projects that includes managers,volunteers and people who is being helped , To save the time and get better performance of what is being done.

To start please check the Sign-In Process below.
### Sign-In Process
To Sign-In please open the following URL:

http://project-hands.azurewebsites.net/#/home

1. Find join us in the upper right corner then click it 
2. Fill your basic details in the form then click submit
3. Once you submission is reviewed , an agent will call you to give you more details and enable the account
4. An email will be received to verify the registeration email and complete the rest of the details
5-once the account is ready , you can use it to Log-In

### Log-In Process
### Using User Dashboard
### Contacting Team Leader

## How to Use
## Troubleshooting
## FAQ: General
## FAQ: Operational
#### 1. How to run the server locally
1. Install dependencies by running `npm install`
2. Install Karma-cli (for testing): `npm install -g karma-cli`
3. Install [MongoDB](https://www.mongodb.org/) & add `path-to-folder\MongoDB\Server\<verison>\bin` to your PATH
4. Run MongoDB locally by running `mongod` in the CLI (optional: `--dbpath path` to override default path to DB)
5. Seed MongoDB with mock object by running `db-seed/db-seed.bat` (for Windows, `db-seed/db-seed.sh` for Linux)
6. To run tests: `npm test`
7. Run the server: `npm start`
8. Access the server at `localhost:8080`
  
Optional commands
* install gulp globally: `npm install -g gulp`
* `gulp watch` - activate automatic Live Reload & JSHint.
* `gulp css-autoprefixer` - automatically add vendor prefixes to CSS rules
