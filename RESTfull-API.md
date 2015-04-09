##Models
###Dashboard
```javascript
{
    "domain": String
  , "title": String
  , "description": String
  , "link": String
  , "open": Boolean
  , "showcase": [String] //User ids
  , "covers": [String] //contained projects cover list
  , "projectsCount": Number
  , "created_at": Date
}
```
###User
```javascript
{
    "provider": String
  , "provider_id": Number
  , "username": String
  , "name": String
  , "email": String
  , "picture": String
  , "admin_in": [String] //subdomains
  , "bio": String
  , "created_at": Date
}
```
###Profile
A User Model plus following info:
```javascript
{
    "collections": [Collection]
  , "dashboards": [Dashboard]
  , "projects": [Project]
  , "contributions": [Project]
  , "likes": [Project]
}
```
###Project
```javascript
{
    "title": String
  , "domain": String
  , "description": String
  , "leader": User
  , "status": String
  , "contributors": [User]
  , "followers": [User]
  , "cover": String
  , "link": String
  , "tags": [String]
  , "active": Boolean
  , "created_at": Date
}
```
###Collection
```javascript
{
    "owner": User
  , "title": String
  , "description": String
  , "dashboards": [Dashboard]
  , "created_at": Date
}
```

##Resources

###Dashboards

* Get a dashboard by subdomain    
  `GET` `/api/v2/dashboards/:dashboard-subdomain`  
  Response: `Dashboard Model`    

* Update a dashboard by subdomain   
  `PUT` `/api/v2/dashboards/:dashboard-subdomain`  
  RequestBody: `Dashboard Model`  
  Response: `Empty`    

* Create a dashboard    
  `POST` `/api/v2/dashboards`   
  RequestBody: `Dashboard Model`   
  Response: `Dashboard Model`    

* Search dashboards by subdomain, title and description   
  `GET` `/api/v2/dashboards?q=[keywords]`   
  Response: `Array: Dashboard Model`   

* Get a dashboard CSV export    
  `GET` `/api/v2/dashboards/:dashboard-subdomain/csv`  
  Response: `CSV file`  

###Projects

* Search projects by title, description and tags   
  `GET` `/api/v2/projects?q=[keywords]`   
  Response: `Array: Project Model`   

* Create a project into a dashboard    
  `POST` `/api/v2/projects`    
  RequestBody: `Project Model`   
  Response: `Project Model`    

* Get a project    
  `GET` `/api/v2/projects/:id`  
  Response: `Project Model`    

* Update a project   
  `PUT` `/api/v2/projects/:id`   
  RequestBody: `Project Model`  
  Response: `Empty`    

* Remove a project    
  `DELETE` `/api/v2/projects/:id`  
  RequestBody: `Empty`     
  Response: `Empty`   

* Add login user as follower to a project   
  `POST` `/api/v2/projects/:pid/followers`  

* Remove login user from follower of a project   
  `DELETE` `/api/v2/projects/:pid/followers`  

* Add login user as contributor to a project   
  `POST` `/api/v2/projects/:pid/contributors`  

* Remove login user from contributor of a project   
  `DELETE` `/api/v2/projects/:pid/contributors`  

###Users

* Search users by name and username   
  `GET` `/api/v2/users?q=[keywords]`   
  Response: `Array: User Model`  

* Get Dashboard Administrators   
  `GET` `/api/v2/:dash-domain/admins`  
  Response: `Array: User Model`   

* Add Dashboard Administrator   
  `POST` `/api/v2/:dash-domain/admins/:user-id`  
  Response: `User Model`  

* Get a user    
  `GET` `/api/v2/users/:id`  
  Response: `User Model`    

* Get a profile    
  `GET` `/api/v2/profiles/:userId`  
  Response: `Profile Model`    

* Get site Team  
  `GET` `/api/v2/users/team`  
  Response: `Profile Model`  

* Update a user   
  `PUT` `/api/v2/profiles/:id`   
  RequestBody: `User Model`  
  Response: `Empty`    

###Collections

* Search collections by title and description   
  `GET` `/api/v2/collections?q=[keywords]`   
  Response: `Array: Collection Model`   

* Create a collection    
  `POST` `/api/v2/collections`     
  RequestBody: `Collection Model`   
  Response: `Collection Model`    

* Get a collection    
  `GET` `/api/v2/collections/:id`  
  Response: `Collection Model`    

* Update a collection   
  `PUT` `/api/v2/collections/:id`   
  RequestBody: `Collection Model`  
  Response: `Empty`    

* Remove a collection    
  `DELETE` `/api/v2/collections/:id`  
  RequestBody: `Empty`     
  Response: `Empty` 

* Add a dashboard to a collection    
  `POST` `/api/v2/collections/:cid/dashboards/:did`  
  RequestBody: `Empty`     
  Response: `Empty` 

* Remove a dashboard to a collection    
  `DELETE` `/api/v2/collections/:cid/dashboards/:did`  
  RequestBody: `Empty`     
  Response: `Empty` 



