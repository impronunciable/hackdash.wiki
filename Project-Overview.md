Stable branch `platform`  
Development branch `platform-dev`

ExpressJS WebApplication with [RESTfull API](https://github.com/danzajdband/hackdash/wiki/RESTfull-API) and MongoDB (with Mongoose)  
Client: Backbone application under CommonJS Standards and JSHint. Views with Backbone.Marionette and Handlebars.  
Client compilation with GruntJS [Config and run](https://github.com/danzajdband/hackdash/tree/platform/client)

###Where is the code?

* `/models` Mongoose models
* `/routes` 
  * `site.js` WebSite routes
  * `api/v2` Restfull API routes
* `/views/hackdashApp.jade` Backbone App View (Backbone app initializes from this view)
* `/client`
  * `/app` Backbone application
  * `/vendor` Vendor scripts and styles
  * `/dist` Files compiled by Grunt (`vendor.css`, `vendor.js`, `hackdashApp.js`)

[Restfull API documentation](https://github.com/danzajdband/hackdash/wiki/RESTfull-API)