# router

# This plugin is not working for the moment

This router module is different than other modules, it creates a `router` object that has itself some extra methods.

```
NAME
      router - MySQL Router Object

SYNTAX
      ext.router

DESCRIPTION
      MySQL Router Object.

FUNCTIONS
      create(ip, port, user[, password])
            Create the MySQL Router Object
```
The router object uses MySQL Router's REST API to get the needed information.

For more information check:
* https://lefred.be/content/mysqlrouter-8-0-17-and-the-rest-api/
* https://lefred.be/content/mysql-router-8-0-17s-rest-api-mysql-shell-extensions/

## methods

### create

Create the MySQL Router Object

```
ext.router.create(ip, port, user[, password])
```

* ip: String. ip
* port: Integer. port
* user: String. user
* password: String. password


# router object

## methods

