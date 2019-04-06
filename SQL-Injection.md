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

```
# Safe login form
txtUserId = getRequestString("UserId");
txtSQL = "SELECT * FROM Users WHERE UserId = @0";
db.Execute(txtSQL,txtUserId);
```

# References
* http://bobby-tables.com/python
* https://www.w3schools.com/sql/sql_injection.asp