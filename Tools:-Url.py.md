### Detection of URLs using url.py

Reconcile tries to smartly determine how likely something is an URL with the aid of a complex regular expression and a series of tests being performed on the extractions of the regular expression.

#### Programmatically checking if something is an URL.

To check if something is an URL with Reconcile, you can do this using a very small snippet of code.

```python
from tools import url

urlclass = url.Url("https://google.com")

if urlclass.isUrl():
  print("Yes! {} is an url.".format(urlclass.getUrl())
```

#### The getters of the Url class.
These are the getters of the Url class that you can use.

```
def getCertainty(self)
def getMinCertainty(self)
def getUrl(self)
def getProtocol(self)
def getSubdomains(self)
def getDomain(self)
def getPort(self)
def getTld(self)
def getPath(self)
def getFactors(self)
def getAsDict(self)
```

There are also two static functions you can use to get Url() classes returned to you.

```
def find(string)    # find the first possible URL in a string.
def findAll(string) # find all possible URLs in a string.
```

#### How an URL is detected

Simply put, Reconcile has a lot of if statements that match the current URL with things that urls commonly have, together with the regex.

The more conditions are met, the more confident Reconcile becomes, certainty is not a percentage, but a loose number. It can be negative (very certain it is not an URL) or very high (very certain it is). The default value is set to 50 certainty, which will capture most urls accurately, but may have a few false positives in it. 

You can instantiate the class with a higher minimum requirement for certainty, by calling 
```python
Url('google.com', min_certainty=100)  # will be false, google.com is too ambiguous for such a high certainty rating.
```

The regex looks for 5 components of an URL. An URL matching all (and thus getting a high certainty rating) looks like these examples:
```
https://www.google.com:443/#q=what+to+do
https://maps.google.com:443/the_seven_seas.html
ircs://irc.esper.net:6697/mordor
ftp://publicftp.com
```

The regex looks for five parts, the `protocol`, `(sub)domain`, `top level domain`, `port`, `path`
Not all of them are required to get a high certainty rating, and urls having a few of them will pass.

#### Debugging your URL.

For your convenience, there is a `debug_url.py` module in the `disabled_modules` folder which you can use to get more information about your URLs.

It helps if you call `urlclass.getAsDict()` as well to see where the gaps are, and how the certainty factors are rated. `urlclass.getFactors()` will also help finding out what is causing a high or low certainty rating.