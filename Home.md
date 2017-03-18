* [Introduction](#introduction)
* [Routes config](#routes-config)
* [Supported HTTP methods](#supported-http-methods)
* [Route answer customization](#route-answer-customization)
  * [HTTP code](#http-code)
  * [Headers](#headers)
  * [Cookies](#cookies)
  * [Removing cookies](#removing-cookies)
* [Conditions](#conditions)
  * [@contentLength](#contentlength)
  * [@ip](#ip)
  * [@header](#header)
  * [@cookie](#cookie)
  * [@queryParam](#queryparam)
  * [@pathParam](#pathparam)

## Introduction
FakeRest it is a program that allow you to make fake implementation of third party REST service, on which your application depends, for testing. If you need some special behavior or response from third party REST service you can just replace it with FakeRest.

FakeRest it is a simple java program latest version of which you can [download by this link](https://sourceforge.net/projects/fakerest/files/latest/download?source=navbar). Requirement for running it is you have to have Java 8 on your computer. It is very easy to start that, just type in your console `java -jar fakerest.jar`. But first of all you should describe a request that you want to fake.

## Routes config
Let's call HTTP method which we want to fake like a "route". First, we should describe our route and we will use YAML language for that. Just create `routes.yml` file near `fakerest.jar` and type there next configuration
```
method: get
url: /simple-path
answer:
  body: Hello world!
```

After that rerun fakerest.jar and check your route
```
$ curl -X GET 'http://localhost:4567/simple-path'
Hello world!
```

If your response is bigger than one string you can specify that using `">"` symbol. Also you should use > symbol for answer that have some symbols that can brake yaml configuration (e.g. `:, {, }, [, ], ,, &, *, #, ?, |, -, <, >, =, !, %, @, ``)
```
method: get
url: /another-path
answer:
  body: > 
          Another response
          with many
          lines
```
```
$ curl -X GET 'http://localhost:4567/another-path'
Another response with many lines
```
As you might have noticed there was used 4567 port. It is default port. You can change it by creating `config.properties` file near `fakerest.jar` and specifying there port that you want. For example:
```
port=8080
```

You can describe more than one route, just headline each your route configurations in `routes.yml` by three dashes, for example
```
---
method: get
url: /simple-path
answer:
  body: Hello world!

---  
method: get
url: /another-path
answer:
  body: Another response
```

If you want to keep each route configuration in different files it also is possible. Just create `"routes"` directory near `fakerest.jar` and put there as much `*.yml` files with route configurations as you want.

## Supported HTTP methods
You can fake not only get HTTP methods. Among the supported methods are:
* get
* post
* put
* patch
* head
* trace
* options

## Route answer customization
FakeRest allow you make more complexity responses than we saw above. Further we will see different possibilities for answer. All of them you can combine and use together.

### HTTP code
By default all routes response 200 for HTTP code, but you can specify it.
```
method: get
url: /simple-path
answer:
  status: 201
  body: Hello world!
```
```
$ curl -X GET -I 'http://localhost:4567/simple-path'
HTTP/1.1 201 Created
. . .
```

### Headers
If you want to specify some special returning headers, you can do that. Of course you can note more than one header for route answer.
```
method: get
url: /simple-path
answer:
  status: 200
  body: Hello world!
  headers:
    Content-Type: text/plain
    Another-Http-Header: someHeaderValue
```
```
$ curl -X GET -I 'http://localhost:4567/simple-path'
. . .
Another-Http-Header: someHeaderValue
Content-Type: text/plain
. . .
```

### Cookies
You can return cookies together with response. Please, note that each cookie definition you have to headline like `!cookie`. Cookie definition has five possible parameters, but only `name` parameter is mandatory.
```
method: get
url: /simple-path
answer:
  status: 200
  body: Hello world!
  cookies:
    - !cookie
      name: newCookie1
      value: value1
      path: somePath
      maxAge: 1024
      secure: true
    - !cookie
      name: anotherCookie
      value: anotherValue
```
```
$ curl -X GET -I 'http://localhost:4567/simple-path'
. . .
Set-Cookie: newCookie1=value1;Path=somePath;Expires=Fri, 17-Mar-2017 21:03:59 GMT;Secure
Expires: Thu, 01 Jan 1970 00:00:00 GMT
Set-Cookie: anotherCookie=anotherValue
. . .
```

### Removing cookies
As well as the addition of cookies is available also there is a possibility to their removal
```
method: get
url: /simple-path
answer:
  status: 200
  body: Hello world!
  removeCookies: [newCookie1, anotherCookie]
```
```
$ curl -X GET -I 'http://localhost:4567/simple-path'
. . .
Set-Cookie: newCookie1="";Version=1;Expires=Thu, 01-Jan-1970 00:00:00 GMT;Max-Age=0
Set-Cookie: anotherCookie="";Version=1;Expires=Thu, 01-Jan-1970 00:00:00 GMT;Max-Age=0
. . .
```

## Conditions
FakeRest allow you bring a little smart behaviour in your routes. Route answer might depends on some different conditions that are located in request. A condition is just a string that may have one or combination of the many different stipulations. A condition is a groovy script which must return boolean type (true or false). If this script don't return boolean type, FakeRest will note that in `log.log` file and return another answer whose condition fits. Or, in other case, just will return default answer. Please, note that each condition definition you have to headline like `!condition`.

### @contentLength
One of the many conditions that can affect on the answer is request body content length.
```
method: post
url: /simple-path
answer:
  status: 200
  body: default answer
conditions:
  - !condition
    condition: @contentLength > 10
    answer:
      status: 202
      body: condition answer
```
Example when condition was not worked
```
$ curl -X POST -i "http://localhost:4567/simple-path" -d '123'
HTTP/1.1 200 OK
. . .
default answer
```
Other example where we have fulfilled condition
```
$ curl -X POST -i "http://localhost:4567/simple-path" -d 'there are more than 10 bytes'
HTTP/1.1 202 Accepted
. . .
condition answer
```

### @ip
You can provide different responses for different hosts distinguish them by ip.
```
method: get
url: /simple-path
answer:
  status: 200
  body: answer for all other hosts
conditions:
  - !condition
    condition: @ip == '0:0:0:0:0:0:0:1'
    answer:
      status: 202
      body: answer for my computer
  - !condition
    condition: @ip == "192.168.0.100"
    answer:
      status: 202
      body: answer for my colleague
```
```
$ curl -X GET -i "http://localhost:4567/simple-path"
HTTP/1.1 202 Accepted
...
answer for my computer
```

### @header
Choose your answer based on request headers
```
method: get
url: /simple-path
answer:
  status: 200
  body: default answer
conditions:
  - !condition
    condition: @header(Accept) == "application/json"
    answer:
      status: 202
      body: >
             {"result": "this is our response"}
  - !condition
    condition: @header(Accept).indexOf("text/xml") > 4
    answer:
      status: 202
      body: >
             <result>this is our response</result>
```
```
$ curl -X GET -i --header "Accept: application/json" "http://localhost:4567/simple-path"
HTTP/1.1 202 Accepted
. . .
{"result": "this is our response"}
```
Also you can use groovy possibilities in your condition. That's way this part of condition `@header(Accept).indexOf("text/xml") > 4` is legal. FakeRest will replace `@header(Accept)` with a string value and, as you know, strings in a groovy have `indexOf()` method.
```
$ curl -X GET -i --header "Accept: text/html, text/xml" "http://localhost:4567/simple-path"
HTTP/1.1 202 Accepted
. . .
<result>this is our response</result>
```

### @cookie
As well as @header you can use @cookie for getting value of certain cookie
```
method: get
url: /simple-path
answer:
  status: 200
  body: >
          Hello, user!
conditions:
  - !condition
    condition: @cookie(Username) == "Jack"
    answer:
      status: 200
      body: >
              Hi, Jack!
```
```
$ curl -X GET -i --cookie "Username=Jack" "http://localhost:4567/simple-path"
HTTP/1.1 200 OK
. . .
Hi, Jack!
```

### @queryParam
Of course FakeRest allow you process query params
```
method: get
url: /simple-path
answer:
  status: 403
  body: >
          Go away!
conditions:
  - !condition
    condition: @queryParam(user) == "Admin" && @queryParam(password) == "superpassword"
    answer:
      status: 200
      body: >
              Greetings, my lord
```
```
$ curl -X GET -i "http://localhost:4567/simple-path?user=Admin&password=superpassword"
HTTP/1.1 200 OK
. . .
Greetings, my lord
```

### @pathParam
The same way as processing query params you is able to process path params
```
method: get
url: /simple-path/:user/:password
answer:
  status: 403
  body: >
          Go away!
conditions:
  - !condition
    condition: @pathParam(user) == "Admin" && @pathParam(password) == "superpassword"
    answer:
      status: 200
      body: >
              Greetings, my lord
```
```
$ curl -X GET -i "http://localhost:4567/simple-path/Admin/superpassword"
HTTP/1.1 200 OK
. . .
Greetings, my lord
```