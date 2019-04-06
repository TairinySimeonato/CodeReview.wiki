# Python

**Unsafe**

```
cmd = "update people set name='%s' where id='%s'" % (name, id)
curs.execute(cmd)
```

```
# This is a login form

txtUserId = getRequestString("UserId");
txtSQL = "SELECT * FROM Users WHERE UserId = " + txtUserId;
```
**Safe**
```
cmd = "update people set name=%s where id=%s"
curs.execute(cmd, (name, id))
```


# References
* http://bobby-tables.com/python