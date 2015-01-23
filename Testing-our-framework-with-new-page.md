For today we will just stop adding components, features into our framework. We will test it in our real application, the Real estate site to see if it is good enough to support the development of our future projects.

As in any specific web application, beside having a well-structure framework, the development need to deal with variety of tasks, for example uploading a file, creating a link, doing form validation,... Our framework may consider to support those tasks as many as possible. At first, we need to get into that specific application to identify what are those tasks, before we know how to support them in the framework.

## Making the Property page

Currently this page (which can be accessed by clicking on a property on homepage) is still handled by file property.php right under `web` folder. This file doesn't use the framework as it's supposed to be.

1. We create a new controller `app/controllers/PropertyController.php`
1. Our framework requires that a request must specify a routing information including the controller path and the action. Here we want the action to be index().
1. In the controller, `function index()`, the code to handle request is pretty self-explanatory. We get the property ID from URL and query database. We then pass the data into view for rendering.
1. Together with the controller, we create view and separate the actual content of the page from the page layout

## Adding queryRow() to the database component

In `function index()` you can see new method `queryRow()`. This method is added into Connection class to support the situation we need only one row from database.

The code in `queryRow()` can explain why we need this function. Without it we will need to use `query()` and try to get the first item from the returned array.

## Testing the page

You can now test the page with URL similar to www.domain.com/web/index.php?r=property/index&id=1

## Creating URL from homepage to property page

To hook up the property page with homepage, we need to change URL of each thumbnail. To form the URL we need the route and parameter to tell which property we will show, the `id` parameter.

Look into propertyList view, you can see that an **utility** (or a helper) function called `url()` is added into the `request` component. This is very useful function as we use it a lot in our views.

## Adding utility methods to Request component

You can see a lot of new methods added into HttpRequest component. Beside methods that provide information about an HTTP request, take a look at `url()` function:

```
    public function url($route, array $params = []) {
        if (strpos($route, '/') === false) {
            /** route is just an action of the current controller */
            $controllerRoute = str_replace('Controller','',\MyMvc::$app->router->getRequestedController());
            $route = $controllerRoute.'/'.$route;
        }

        return $this->getBaseUrl()."?{$this->routeParamName}={$route}&".http_build_query($params);
    }
```

There is a special case this function deals with. It's when you specify the $route param with just the action. The function will consider that the route use the same controller as the current controller. This does help with reducing the hard-coded values in our project. Imagine when you want to change the controller's class name. That will be a big problem to search all the views and change route information in all `url()` calls.