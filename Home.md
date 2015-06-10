# JSOQL wiki

## What is it?
*JSOQL* stands for **J**ava**S**cript **O**bject **Q**uery **L**anguage. It's a SQL-like language for querying JSON data.

## Quick start
You can get started with *JSOQL* in various ways:

###[Online demo](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20*%20%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Forders.json'%0A)

### Command-line tool
Install:

`> npm install jsoql -g`

Run a query and save the results as JSON to a new file:

`> jsoql query -q "SELECT * FROM 'file://my-data.json' WHERE Id = 27" -o "record-27.json"`

Show help:

`> jsoql --help`

### *jsoqlPad*
A [node-webkit](http://nwjs.io/) desktop application.

Install:

`> npm install jsoql-pad -g`

Run:

`> jsoql-pad`


## Data sources
*JSOQL* supports two types of datasource in the `FROM` clause: `file://` and `http://`. For both, the shorthand looks like this:
```
SELECT * FROM 'file://path/to/my-file.json'
```
