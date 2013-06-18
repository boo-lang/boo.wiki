Added by Rodrigo B. de Oliveira

Yes,[ JEdit](http://www.jedit.org/)! What's wrong with that? ![smile](http://docs.codehaus.org/s/en_GB/3278/15/_/images/icons/emoticons/smile.png)

**extras/boo.xml** is the syntax mode, just copy it to your <JEdit installation folder>/modes directory and include the following line in your CATALOG file:
```
<MODE NAME="boo" FILE="boo.xml" FILE_NAME_GLOB="*.boo" />
```