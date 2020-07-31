# security
```
NAME
      security - Security management and utilities.

SYNTAX
      ext.security

DESCRIPTION
      A collection of security management tools and related utilities
```

## methods

### showAuthMethods

Lists all specified authentication method and the
                        amount of users using it.

SYNTAX
      ext.security.showAuthMethods([user][, session])

WHERE
      user: String. User to look for, it allows %%.
      session: Object. The session to be used on the operation.
### showPasswordExpire

### showPasswordExpireSoon