# Welcome to the PhpCore wiki!

## Http\Url
Simple incoming URL abstraction

Provides parsed (but not validated) Url object where you can easily access:
* scheme
* user
* pass
* host
* port
* path
* query
* fragment - remember: server can not access url fragments, it is here for future implementations

Once you instantiate a new **Url()** all pieces of your incoming url are accessible by get methods.

The query is a little tricky, when you call ``` $url->getQuery();``` you will get an associative array instead of a string.

```php
// consider http://localhost:5000/path/to/my-index/?query=hello&page=1
$url = new \Core\Http\Url();

echo $url;                   // prints http://localhost:5000/path/to/my-index/?query=hello&page=1
echo $url->__toString();     // prints http://localhost:5000/path/to/my-index/?query=hello&page=1
echo $url->getQuery('page'); // prints 1
echo $url->getQuery('page'); // prints 'hello'
var_dump($url->getQuery());  // prints array(2) { ["query"]=> string(5) "hello" ["page"]=> int(1) } 
```

All others get methods have no tricks, you can call as "dumb gets".

## Http\Request
Designed to abstract incoming requests.

Provides simple access to:
* headers
* url
* method
* body - not full implemented, do not support multipart/form-data yet
* cookies

Try yourself, have fun!

Object simple usage:
```php
// Working with object
$request = new \Core\Http\Request();
echo '<pre>' . __FILE__ . '('.__LINE__.')'
    .  print_r($request, true)
    .  '</pre><hr>';
```

Method by method object usage
```php
echo '<pre>' . __FILE__ . '('.__LINE__.')<br>'
    .  print_r($request->getMethod(), true)  . '<hr>'

    // remember this url is actualy an Url() object =)
    .  print_r($request->getUrl(), true)     . '<hr>'
    .  print_r($request->getUrl()->getHost(), true)     . '<hr>'
    .  print_r($request->getHeaders(), true) . '<hr>'
    .  print_r($request->getBody(), true)    . '<hr>'
    .  print_r($request->getCookies(), true) . '<hr>';
```

Running static way
```php
echo '<pre>' . __FILE__ . '('.__LINE__.')<br>'
    .  print_r(\Core\Http\Request::getMethod(), true)  . '<hr>'
    
    // remember this url is actualy an Url() object =)
    .  print_r(\Core\Http\Request::getUrl(), true)     . '<hr>'
    .  print_r(\Core\Http\Request::getUrl()->getHost(), true) . '<hr>'
    .  print_r(\Core\Http\Request::getHeaders(), true) . '<hr>'
    .  print_r(\Core\Http\Request::getBody(), true)    . '<hr>'
    .  print_r(\Core\Http\Request::getCookies(), true) . '<hr>';
```

Check if is ajax request.

This method checks if the header ```X-Requested-With``` lowercased is equals ```"xmlhttprequest"```

```php
// staticaly
if (\Core\Http\Request::isAjax())
    echo 'It is an ajax request';
else
    echo 'It is not ajax request';

// object
$request = new \Core\Http\Request();
if ($request->isAjax())
    echo 'It is an ajax request';
else
    echo 'It is not ajax request';
```