With version 2.7.0, SQLPad has optional support for ODBC connections. 

To enable this support, your setup must meet the [odbc](https://www.npmjs.com/package/odbc) module requirements, as well as the requirements for building native modules in node.js via [node-gyp](https://github.com/nodejs/node-gyp).

When odbc can successfully build, an odbc option should be available on the connections page. 

An initial default query (using SQL standard INFORMATION_SCHEMA) has been provided to pull the schema from your odbc connection, but it may not work with the database you are using, and you may need to provide an alternate query.