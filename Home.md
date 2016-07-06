Welcome to the SqlPad wiki! Here you'll find notes on SqlPad's vision and roadmap.

## Vision

SqlPad aims to a SQL query environment with a focus on exploring and analyzing data via SQL. The findings should be shareable to others. 

The tool and codebase should strive to be focused and kept simple.

Installation should always be as simple as npm install -g. The standard installation should not require anything other than node (meaning no dependencies requiring user compilation). An exception to this are dependencies that provide pre-compiled packages for major platforms. 

SqlPad will likely not adopt a dashboard use case. If you're looking for open-source dashboard software, check out [Re:dash](http://redash.io/) or [Metabase](http://www.metabase.com/).

## v2 Roadmap

Over summer 2016 there will be a focused effort on cleaning up SqlPad. This will involve cleaning up the user experience and building out already-requested missing-features (such as sending email, resetting passwords). 


### React

During this time front-end javascript will be modernized to utilize React. This will be done gradually and primarily involve client-side development. The current "components" built with jQuery should be rethought following react convention.

Since the react ecosystem can be quite overwhelming, and SqlPad is focused on simplicity, try to avoid adding extra react-stuff if it isn't entirely necessary. For example, try to make an effort to introduce flux/redux unless it *really* simplifies the underlying code base. 

Community-built react components are okay however, and preferred whenever possible. 


### Configuration UI

All configurable items in SqlPad should be recorded in a file to be processed programatically. In this file each config item would potentially specify the following: 

- name
- description
- where the config is applied (env, cli parameter, config admin page)
- default value if not applied
- value type
- list of value options if applicable
- example for reference

With this information a more formal config admin page can be created. Ideally the application will inform the end user of all config points available and eliminate the need to consult documentation or dig through release notes or commit history.


### Configuration Consolidation 

Currently there are 3 ways of setting config values in Sqlpad - the UI, cli flags, and environment variables.

It'd be great if all 3 methods could accept the same config key/value setting where appropriate.

Env variables would have the format SQLPAD_CONFIGKEYNAME. SqlPad command line flag --CONFIGKEYNAME should be honored as well.

Existing config key/values that don't fit the convention should be honored, with a deprecation warning given to end user.


### User Management

If email is set up, SqlPad should email a user when they have been added to a SqlPad instance. 

Users should be able to reset their password if forgotten. The traditional solution via forgot password email should be supported. A workaround should also be available for those without email setup. 

User access should be driven by role. This should remain simple, but perhaps allow for more distinction beyond admin and not-admin. (Perhaps non-admin is broken up into query-editor and query-viewer, for example).

### Query UIs: Query list and editor

Tighten up UI for listing of queries. Details/mock to be provided at later time.



