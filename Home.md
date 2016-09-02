Welcome to the SqlPad wiki! Here you'll find notes on SqlPad's vision and roadmap.

## Vision

SqlPad aims to a SQL query environment with a focus on exploring and analyzing data via SQL. The findings should be shareable to others. 

The tool and codebase should strive to be focused and kept simple.

Installation should always be as simple as npm install -g. The standard installation should not require anything other than node (meaning no dependencies requiring user compilation). An exception to this are dependencies that provide pre-compiled packages for major platforms. 

SqlPad will likely not adopt a dashboard use case. If you're looking for open-source dashboard software, check out [Re:dash](http://redash.io/) or [Metabase](http://www.metabase.com/).

## v2 Roadmap

What's left before the v2 release? 


### Route cleanup

API routes should strive to follow the convention defined in the patterns page. It's nothing strict, but helps with expectations for future maintenance and feature additions.


### React cleanup

While the front-end has been rewritten with React components, it is somewhat rough. This should be organized and components better defined. 

Not really sure what to do with styling either. 

Plan on this being an iterative process.


### Database Drivers for presto and volt

These databases have pure javascript drivers which is great. 


### Ability to send email & reset password 

Assuming things are configured to allow it.


### User roles (viewer / public)

Instead of just admin and not-admin, users should be given a predefined role. In mind these would be admin, editor, and viewer. 

Admins are like today's admins, and editors are like today's non-admins. Viewers would simply be read-only users that can go in and run a query and view the results. All the inputs would be disabled. 

