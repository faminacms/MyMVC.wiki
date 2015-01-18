# Problems

1. Our application is now using controller to handle request but then it has to take care of presenting result to users. In the run() method it is including layout file main.php.

1. The layout is hard-coded as main.php. If there is another controller wants to use a different layout to present data, it's not possible.

# Solutions

1. In MVC, handling an user request is actually the responsibility of the controller. The controller should coordinate with view(s) to present final data to user. Controller's handleRequest() function should return the final result that will be sent to users. Application should not need to know anything about how to render data.

1. We need a separated component takes care of rendering data. As in MVC we call it 'View'. Controller will give its data to View to render. How the view renders data is not a business the controller need to know. By doing so, we can have diversified presentations of a data. We can render the final data in many ways by creating many views.

1. Our views can be considered as a system of nested views. There are views to display result of user's request. There are views serve only as the layout of the final HTML page.

# Implementation

## View component

As it's a core component of our framework, we put it in **core** folder. Its features are:

* As it works only with controller to render data, constructing a view always require a controller and some data. See __construct() function
* Give it a view, it will be able to locate the view file. By convention, view file will be located under a folder has the same name with the controller. Sometimes, we can specific an absolute path to the view by adding /.
* By convention, we want the views put under **app/views** folder. Our view component defines this convention in $viewPath property.
* It has a render() function to parse data from $data array into view file and then return the final rendered content.

## PageView component

The basic View component has all the standard features of a view as we want. However, to give users a complete HTML page when users browsing our website using a web browser, the final HTML content is more complicated. PageView extends View to add some features:

* It helps defined the page title
* It helps to render nested views using layout

## Cleaning our code from last day

### Application run()

It's now cleaner by removing the code that includes main.php layout. As you can see now, it just echoes the controller's content to users.

### IndexController

As it is now using View to render data, it include the PageView.php file.

The render() function is now cleaned up. Nothing about locating a view file, parsing data to view file and using output buffer to catch content is in the function any more. As we planed, this complicated process is now moved to our View component.