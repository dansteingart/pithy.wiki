#life is best when its pithy
##what is pithy?

###at its simplest:

pithy is python in your browser.  it's not (yet) an interactive shell.  there's code on the left, and there's output on the right.  you write a program. run it.  share the url.  fork the url "with copy to" in the upper right hand.  pithy saves _every_ diff you do, so you can always roll back.  *almost* anything you can do with python you can do with pithy: sudo easy_install/pip/whatever your favorite libraries, and then import them.

how do you get files into the system to analyze?  good question: I'm assuming you've got that covered.  if not I've got that covered for you here:  https://github.com/dansteingart/pyDrop.  

but it's just python, you can use anything. for example drop.io api and urllib(2), or even wgets.  

###digging in a bit more:
(everything above) + in pithy, a new script is made by just going to any url after http://<your address>:<port you spec'd>/<NAME_HERE>.  if you don't specify a name pithy will generate a random string for you.  this can then be called _from any other script_.  e.g. import <NAME_HERE> 

###and little bit more:
(everything above) + pithy is to python what google docs is writing.  when you share a url you can code together, and watch analyses together.  why is this useful? do you find yourself

- teaching a class?
- running a lab?
- collaborating on analyses?

there you go.

###and a little bit more
(everything above) 

pithy is way to write an application/analysis/whatever in python once, and then have it run as a webpage for all those other people you work with that roll their eyes when you tell them not to use python instead of excel for routine analysis
 

You

1) install python your favorite way.  if you you don't know what this means, install it from here [here](https://www.enthought.com/products/epd/free/)
2) git clone pithy -> git clone https://github.com/dansteingart/pithy.git
3) cd into your pithy directoy
4) type "node index.js