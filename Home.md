Welcome to the SqlPad wiki! Here you'll find notes on SqlPad's vision and roadmap.

## Vision

SqlPad aims to a SQL query environment with a focus on exploring and analyzing data via SQL. The findings should be shareable to others. 

The tool and codebase should strive to be focused and kept simple.

SqlPad will likely not adopt a dashboard use case. If you're looking for open-source dashboard software, check out [Re:dash](http://redash.io/) or [Metabase](http://www.metabase.com/).

## Roadmap

Over Summer 2016 there will be a focused effort on cleaning up SqlPad. This will involve cleaning up the user experience and building out already-requested missing-features (such as sending email, resetting passwords). During this time front-end javascript will be modernized to utilize React. This will be done gradually and primarily involve client-side development.

### Configuration UI

All configurable items in SqlPad should be recorded in a file to be processed programatically. In this file each config item would potentially specify the following: 
- name
- description
- where the config is applied (env, cli parameter, config admin page)
- default value if not applied
- value type
- list of value options if applicable
- example for reference

