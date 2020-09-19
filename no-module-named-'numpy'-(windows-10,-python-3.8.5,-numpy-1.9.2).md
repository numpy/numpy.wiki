Was also facing this issue where in I tried using

**>>import numpy**

But it has given me error "ImportError: No module named 'numpy'"

I installed numpy using "C:\user>**python -mpip install numpy**" and it was successfully installed.

However I was again getting the same error

Then I checked that the path where in numpy was intalled was not listed in

**import sys print(sys.path)**

Then I appended my path wherein numpy was installed using 

**>> sys.path.append(r"C:\Users\xxxx\AppData\Roaming\Python\Python38\site-packages").**

Used r here so that it can be understood as raw script by the parser.

The above command worked fine and I restarted my python session again.

Finally it worked..!!!!