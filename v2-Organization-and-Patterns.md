Note - Ideally these would be followed when possible and any old code not following it should be updated. 

## Changes from sqlpad v1

The expressjs app instance is no longer passed around, with helper functions and modules set to it. Instead modules are just required wherever they are needed. 

With the move towards a single page app, routes for json ajax calls are being separated out, and the ejs views are becoming less important (more on this in routes).


## Routes

Routes for a given resource should be located in a file named after the resource in the routes folder. 

As of writing this page, sqlpad has a mix of new api routes and some old non-api routes that return rendered ejs templates to the browser. 

Routes that handle JSON fetch requests from the front-end application should fall under the /api/ path, and follow the typical restish pattern: 

```
create → POST    /api/resource
read   → GET     /api/resource[/id]
update → PUT     /api/resource/id
delete → DELETE  /api/resource/id
```

This does not need to be strictly followed, but it should be followed where it makes sense. 

JSON api route payloads should put its data in an object corresponding to the resource being requested. If an error or exception occurs on the server, an end-user friendly message should be returned to under the error key. The technical error should be logged to the server console.

For example: 

```js

router.get('/api/users', function (req, res) {
    User.findAll(function (err, users) {
        if (err) {
            console.error(err);
            return res.json({
                error: "Problem querying user database"
            })
        }
        var cleanedUsers = users.map((u) => {
            delete u.password;
            delete u.passhash;
            return u;
        });
        res.json({
            users: cleanedUsers
        });
    })
});

// create/whitelist/invite user
router.post('/api/users', mustBeAdmin, function (req, res) {
    User.findOneByEmail(req.body.email, function (err, user) {
        if (err) {
            console.error(err);
            return res.json({error: "Problem querying user database"});
        }
        if (user) {
            return res.json({error: "User already exists"});
        }
        var newUser = new User({
            email: req.body.email,
            admin: (req.body.admin ? true : false)
        });
        newUser.save(function (err, user) {
            if (err) {
                console.error(err.toString());
                return res.json({
                    error: "Problem saving user to database"
                });
            }
            return res.json({});
        });
    }); 
});
```

## Middleware folder

Middleware related functions and setup should be placed in the middleware folder. Where and how each of them are used will likely depend on the middleware.


## Resources folder

Any text resources that need to be used elsewhere in the application can be put in the resources folder. So far this includes things like cli help text, config-items.toml, and sql files.


## client-js 

As of now all client-side javascript is dumped into this folder. Undecided how best to organize this at this point. Currently react component files may have other react components defined in each file. Whether they were split out depends on their size and if they are used elsewhere in the application.  


## Models

Any interaction with nedb instances now goes through defined models. The models with database access usually follow a pattern inspired by this blog post which in turn is inspired by mongoose models: http://timjrobinson.com/how-to-structure-your-nodejs-models-2/


## lib (misc utility functions)

The lib folder is sort of a junk drawer for functions?
