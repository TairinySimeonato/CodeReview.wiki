# Python

**Unsafe**

```
cmd = "update people set name='%s' where id='%s'" % (name, id)
curs.execute(cmd)
```
**Safe**
```
cmd = "update people set name=%s where id=%s"
curs.execute(cmd, (name, id))
```
