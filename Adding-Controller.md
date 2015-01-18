# Problems

In the IndexController there is still function render(). The code of this function is very generic, give it data and tell it which view to use, it will render data using that view. Assume that our application will get bigger very soon and there are 100 controllers, as we can see now, all controllers will repeat this code.

# Solutions

We will just create a core component called Controller to provide the render feature for all controllers in our application.

# Implementation

## Adding Controller component

As it's a core component, we put it in **core** folder.

Our Controller requires views to render data, at this moment, we need PageView so we just include PageView.php file.

## Clean up code

Back to IndexController, now we want to use Controller features so we include Controller.php file and make IndexController extends Controller class.

Remember to remove render() function.