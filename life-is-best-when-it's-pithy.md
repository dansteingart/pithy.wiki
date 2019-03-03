# life is best when it's pithy
## what is pithy?
### at its simplest
pithy is python in your browser.  it's not (yet) an interactive shell.  there's code on the left, and there's output on the right.  you write a program. run it.  share the url.  fork the url "with copy to" in the upper right hand.  pithy saves _every_ diff you do, so you can always roll back.  *almost* anything you can do with python you can do with pithy: sudo easy_install/pip/whatever your favorite libraries, and then import them.

how do you get files into the system to analyze?  good question: I'm assuming you've got that covered.  if not I've got that covered for you here:  https://github.com/dansteingart/pyDrop.  

but it's just python, you can use anything. for example drop.io api and urllib(2), or even wgets.  

### digging in a bit more
in pithy, a new script is made by just going to any url after `http://<your address>:<port you spec'd>/<NAME_HERE>`.  if you don't specify a name pithy will generate a random string for you.  this can then be called _from any other script_.  e.g. 

```python
import <NAME_HERE> 
```
off the bat there's a help library called pithy when you install pithy.  like anything in python, just write:

```python
from pithy import *
```
you can view (and edit) the library at any point by going to `http://<your address>:<port you spec'd>/pithy`.

something you'll probably want to use right away is `showme()`.  `showme()` is like `show()` for pylab but enables inline output in your browser.  we'll come back to this later. 

### and little bit more
pithy is to python what google docs is writing.  when you share a url you can code together, and watch analyses together.  why is this useful? do you find yourself

- teaching a class?
- running a lab?
- collaborating on analyses?

there you go.

### and a little bit more

python is great because it just spits out what you want.  If you tell python
```python
 for i in range(10): print i
```
you'll get a out that counts

    0  
    1  
    2  
    3  
    4  
    5  
    6  
    7  
    8  
    9

now, this is useful for outputs: but lets say we want to make (or fake) a dynamic plot: imagine we're measuring something with an arduino?  we'd rather not have 10 plots plotted on a page, that'd be confusing. 

pithy has some tricks for this.  imagine you have a time series, 'ts' and corresponding temperature array that you append to.  you might want code that looks like this:

```python 
from pithy import * 
from temp_sensor import get_temp
import time
    
ts = []
temps = []

while True:
    ts.append(time.time())
    temps.append(get_temp())
    plot(ts,temps)
    showme()
    time.sleep(30)
```
the problem with the above code is that you'll get an infinitely long row of plots and a very slow webpage.  pithy has an automagic way of dealing with this:

swap `showme()` for `showme(kind="temps")`

now that plot will be replaced in kind,  the value of "kind" can be anything, it's just something to tell the pithy server to replace the value.

nifty, right?

### pithy makes everyone's life better

pithy is way to write an application/analysis/whatever in python once, and then have it run as a webpage for all those other people you work with that roll their eyes when you tell them not to use python instead of excel for routine analysis.  

here's how it works.  imagine you have an analysis you want to run.  you right it in pithy, and it works great.  you send the url to someone, and the mere sight of code on the left makes them afraid of hitting "run".  this happens.  here's what you do

on your server, in the pithy directory, run

```
node shower.js <your port here>
```
now, when you send you code out, replace the port for index.js with the port for shower.js.  when your colleague goes to that port, it will just look like a webpage, but it will run the analysis you wrote.  anything you run in pithy will be automatically update to run in shower.  

now, you might ask: this is great, but what about applying the same analysis to different files.  well, in a normal python program we would append arguments to the command line and write code such that arguments were passed in via sys.argv, right?  we're going to do the same thing here.

imagine you've written a program in python named "argtest.py" that looks like this:

```python
import sys

for i in range(1,len(sys.argv)):
    print "Argument ",i,"is '",sys.argv[i],"'"
```

if you ran this in your command line

`python argtest.py the house is great`

you'd get this output:


    Argument 1 is ' the '
    Argument 2 is ' house '
    Argument 3 is ' is '
    Argument 4 is ' great '


in pithy _we use the url like the command line_, so if you have a pithy script called argtest, then going to

`http://<your url>:<your port>/argtest/the/house/is/great`

will also yield:

    Argument 1 is ' the '
    Argument 2 is ' house '
    Argument 3 is ' is '
    Argument 4 is ' great '


the power of this: you can make web pages with auto generating urls that pass information to run scripts.  it's really very powerful.  
