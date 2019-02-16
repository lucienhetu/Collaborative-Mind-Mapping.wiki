GETTING STARTED
===========

**Install Homebrew**: /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

**Install RethinkDB using brew**: brew update && brew install rethinkDB

(Don't Run rethinkDB as a service)

**Install Node.js**: brew install node

**Install horizon using Node.js**: npm install -g horizon

**Create a project directory somewhere**: md /path_to/project_dir

Copy all files to project dir

**Start Horizon and RethinkDB server in dev mode**: hz serve app1 --dev

**Look at result**: Browse at the URL shown by the previous command (probably http://localhost:8081)

REFERENCES
* http://horizon.io/docs/getting-started/#start-the-server
*
*
*