# Problems

1. Hard-coded name of parameter used for route. As in the Application's run() function you can see it use 'r' as the param name.

1. All controllers must be under app/controllers folder and not allowed to be under an sub-directory. As in run() it use the file path app/controllers/<controller class>.php to load controller file. For a large application, it will be hard to manage files.

1. Each controller can only handle **one** request using handleRequest() function

1. We don't have any utility to manage user's request

1. A very weak point in our Application's run() function is it can work **only** as a web base application, where requests are sent via URL. It parse the route from $_GET and therefore won't be able to run as a **console application**

# Solutions

We need to look more generically at the initial process of our application when a request is sent and we parse it to obtain the route information and then create a controller to handle request.

1. There should be a Request component that can translate the request sent to application into routing info and parameters. The routing info tells us what user wants to do. The parameters are data user provides our application.
  * In a web base application, route can be in **r** parameter of the URL. Parameters can be on the querystring or as params in the POST
  * In a console application, route and parameters are all parameters of a command run from command line

1. As the request now becomes generic, there should be a Route component that will deal with that request. As long as Request can provide route information, the Router can parse it into a details that we can then use to create a controller.

1. We want to get rid of the handleRequest() function and make a controller to be able to handle different request. To do so the route must contain not only information of the controller but also what action the controller should run. **This is a new change in our framework architecture**.

1. We want to put our controllers into sub-directory of **app/controllers**, unlimited level of sub-directory. To do so the route has to specify the **path**, not only controller name, to that controller

# Implementation

## Changing the run() method in Application

Note that today's implementation is not very straightforward. We will assume that we have something works already and write the code base on them. Running the site during the implementation process to test might not work. It will only works once we completely finish our changes.

First we change our run() method as planed in the solutions section.

### Loading default components

If you remember in IndexControler we access to the **db** component like this `Application::instance()->db`, within the Application class we are accessing to request and router components in the same way `$this->request` and `$this->router`.

In order to do so, the **db** component is configured in config/main.php. However, request and router is not configured yet. You may want to put the configuration into main.php for them, but it create a new problem. Any time we use this framework to start a project, we need to have configuration for Request and Router components. We don't really want it as the config is the same in most cases. For the **db**, we need it in every project as it has varies DB information.

For our convenience we create a default configuration for the application. This will be used in all projects yet it's customizable by overriding the config in config/main.php

* The file mymvc/config/default.php show the default configuration. Note that here we assume that the Request and Router components are created as in the **class** path in our config.

* We changed __construct() function of Application class to load default configuration

### Run a controller's action

As planed, we want a controller to be able to handle more than one request. We assume that the route information now has controller info **and the action also**. These 2 piece of information are returned from the Router component. In order to run the action, our code is modified to `echo $controller->runAction($action, $request);`. See detailed explanation of this code later.

## Create Router component

For any component that we predict that future development may extend it, change it we will not put them in **core** folder. Here we put Router component in **components** folder.

The `parseRequest($request)` function works as planed. It take a $request parameter to obtain route. If you wonder why it not just taking a $route param, it's because we don't know in future beside the route info do we need the Router to use any other data of a $request for its parsing.

Notice the `routeMap` protected property of Router class. It's not used at this moment but for the future we want to use it to support friendly-url. A very important feature that every website needs, at least for being more friendly with users but at most for SEO and marketing purpose.

Notice also the `controllerMap` protected property. It's not used for now but in future we may want to map one controller to another controller. A sample of this very useful feature is we want to direct users to a 'Page is under construction' page for a feature while it's being developed. We will map a real controller to a controller that serves the Under Construction page.

You can notice that in Router code we do some work to capitalize the first character of controller class and to deal with controllers located in a sub-directory.

## Create Request components

As described in the Solutions section, we have to deal with 2 types of requests you know so far, the web based requests and console requests. Both types of requests has a route and a set of parameters. Therefore we create a base class called **Request**.

In this Request class you can see a very useful utility function `param($name, $default)`. Using this function to get parameter is safer than directly accessing to $_GET[$name] or $_POST[$name].

We don't create a class for console application requests for now. We only create a HttpRequest for, technically speaking, HTTP based requests, as the web environment we usually mention is run on top of HTTP protocol.

As in HttpRequest class you can see we define a property called **routeParamName** and default value is **r**. With this property, we get rid of the hard-coded param **r** in our framework. We also have ability to change it just in case there is any conflict during development or for some security reason we don't want users to guess that parameter.

## Run a controller action

Back to this code `echo $controller->runAction($action, $request);` in function `run()` of Application component. To support this code, we add `runAction` method into our base class Controller.

```
    public function runAction($action, $params) {
        $ref = new ReflectionClass($this);
        if ($ref->hasMethod($action)) {
            $method = $ref->getMethod($action);
            if ($method->isPublic()) {
                return call_user_func(array($this, $action), $params);
            }
        }

        throw new Exception(get_class($this)." needs to define public function {$action}() to handle this request.");
    }
```

In this function you can see a new OOP technique that using Reflection to get information of a class. You can also see the use of `call_user_func()` PHP function.

#### Deficiency notice

The `call_user_func()` allow us to call a callback. If you don't know what a callback is, it's just a function. Because PHP doesn't have a type "function", it defines a callback using an array with two items, the object and the function name.

The limitation of this function is parameters are **NOT** passed as reference. Means if you have a large data in $params, that data is duplicated in memory before passing into the function.

The other limitation of not passing parameters as reference is you cannot modify the parameters and use them as a mean to return data.

Due to these deficiency, our next commit has change the code to:

```
return $this->$action($params);
```

This doesn't look nice, if not weird, but it is more efficient.