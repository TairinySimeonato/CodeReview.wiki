# Python
Example functions
* exec
* eval
* os.system
* os.popen
* subprocess.popen
* subprocess.call


```
urlpatterns = [
    # Route to code_execution
    url(r'^code-ex1$', code_execution_bad, name='code-execution-bad'),
    url(r'^code-ex2$', code_execution_good, name='code-execution-good')
]

# UNSAFE REQUEST 
 
def code_execution(unsafe_request):
    if unsafe_request.method == 'POST':
        first_name = base64.decodestring(unsafe_request.POST.get('first_name', ''))
        #BAD -- Allow user to define code to be run.
        exec("setname('%s')" % first_name)

# SAFE REQUEST 

def code_execution(safe_request):
    if safe_request.method == 'POST':
        first_name = base64.decodestring(safe_request.POST.get('first_name', ''))
        #GOOD --Call code directly
        setname(first_name)
```
# References
* https://www.hacksplaining.com/prevention/command-execution
* https://www.kevinlondon.com/2015/07/26/dangerous-python-functions.html
* https://help.semmle.com/wiki/display/PYTHON/Code+injection
* https://sethsec.blogspot.com/2016/11/exploiting-python-code-injection-in-web.html