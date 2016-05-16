# Scripting Support

OkSocial builds on the javascript support (jjs) in Java 8 to support interactive scripting (repl) and shell scripts.  

## Bindings



## Interactive Script



## Shell Scripts 

```
#!/usr/bin/env ./okshell

load("classpath:oksocial.js");
var a = query('https://api.uber.com/v1/products?latitude=37.8232347&longitude=-122.237027')

print(a.products[0]);
```