## overview
You're familiar with pithy now for collaborative coding and data analysis. Once you have an effective analysis, you can run this in place for automatic report generation and/or a  web-api backend. Note that this _not_ a replacement for a hardened 
and optimized production service as it executes a python script on every page load. 

But for quick/dirty/low usage services it requires far less coder time  than spinning up a dedicated service.

## working principles
People like python because on the command line you can quickly run programs as simply as 

`python foo.py arg1 arg2 arg3 arg4`

Since in pithy you're using the web to write the script, the thought here is:

> why not use the URL as a command line?

why not!

So now, to run this command on the url, it's just:
`https://yoururl.org/foo/arg1/arg2/arg3/arg4`


## big warning! 
This is _not safe_ and should be used only for test/internal purposes, as you're effectively exposing your command line naked to the web. 
1. Only use this in a containerized environment that is safely firewalled from anything you care about
2. Think hard on whom you share these URLs with
3. Think about how a passed argument could cause damage and try to mitigate that.

That said, the entire point of this is to make your life easier, so just as your balance security/functionality/convenience in your daily life, do so with this. 

In a future  version I'll add the auth principles of `pithy` to `raw_shower`.

## how it works

All we're doing is passing command line arguments into our python script, so the python code

```python

import sys

args = sys.argv

#use the args for whatever you want!

```

### as a `GET` call

so, to beat a dead horse

`python foo.py arg1 arg2 arg3 arg4`

translates to

`https://yoururl.org/foo/arg1/arg2/arg3/arg4`

### as a `POST` call

`POST` calls are useful for more complex argument passing and interacting with javascript. We've got you covered. `raw_shower.js` has `CORS` on by default, and a javascript post call can be made thusly:

```javascript

payload = {'name':'Ms. Piggy','age':'mind your business'};

$.post("https://yoururl.org/foo",datapayload.done(function(ret){console.log(ret)});
```
when you send this `POST` request,
1. `raw_shower.js` saves it temporarily as a json file of name `foo.json` 
2. `raw_shower.js` runs `foo` with the location of json file as the first argument

so to use it, simply say

```python

import sys
import json

count = 0
for i in sys.argv:
    print count,i
    count +=1


if len(sys.argv)>1:
    if sys.argv[1].find("json")>-1:
        payload = json.load(open(sys.argv[1]))
        print payload

```
And now you're dealing with a `post` request. yay!







