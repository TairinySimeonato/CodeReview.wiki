# Python
Example functions
* exec
* eval
* os.system
* os.popen
* subprocess.popen
* subprocess.call

```
    from subprocess import call

    # An invocation of the call(...) function will ensure only a single
    # command is run.
    call(["ls", "-l"])
```
```
   from subprocess import call

   # shell=True disables command injection checking.
   call("cat " + filename, shell=True)
```
# References
* https://www.hacksplaining.com/prevention/command-execution
* https://www.kevinlondon.com/2015/07/26/dangerous-python-functions.html