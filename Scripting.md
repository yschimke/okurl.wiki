# Scripting Support

OkSocial builds on the javascript support (jjs) in Java 8 to support interactive scripting (repl) and shell scripts.  

## Bindings

As well as existing functionality https://wiki.openjdk.java.net/display/Nashorn/Nashorn+extensions, https://docs.oracle.com/javase/8/docs/technotes/guides/scripting/nashorn/shell.html

Additions bindings are exposed

- **readParam(name)** - performs standard param handling, currently '@path/filename.txt' is read and replaces the param.
- **query(url)** - query a webservice and parse JSON response
- **location()** - reads OSX Core Location.  This requires https://github.com/fulldecent/corelocationcli installed to /Applications

## Interactive Script

```
$ ./okshell

jjs> load("classpath:oksocial.js");
jjs> var ab = query("https://api.twitter.com/1.1/statuses/home_timeline.json");
jjs> ab.filter(function(tweet) { 
  return tweet.user.screen_name == 'GuardianAus'; 
}).map(function(tweet) { 
  return tweet.text; 
});
My husband never pays me compliments – it upsets me a lot but he won’t change his ways https://t.co/Ec5qBoTcXb
```

## Shell Scripts 

```
#!/usr/bin/env ./okshell

load("classpath:oksocial.js");
var a = query('https://api.uber.com/v1/products?latitude=37.8232347&longitude=-122.237027')

print(a.products[0]);
```