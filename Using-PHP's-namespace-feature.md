If you downgrade your development environment to PHP 5.3.x, this project will not work. The common error you can see is we are using PHP 5.4 short-hand array feature. We don't use array() any more but [].

There are other PHP 5.4 features we can leverage and one of the most important feature is the namespace.

# Problems

1. There are too many require_one in many files. This is the PHP classical way to loading files.

1. Our class names are very generic, i.e. Component, Controller, Application,... we will soon have the naming conflict problem because in a project other developers and use these name. There is **no way** we can resolve this issue at all unless we clearly list out these names are reserved for the framework.

#Solutions

The simple solutions for our problems is to use PHP's namespace. This new feature in PHP 5.4 was added to help solving the naming conflict problem that PHP projects have for all these years.

With the namespace, PHP did get into a new level where on the Internet people are now able to create their libraries and share with others without worrying about naming. Composer is a large PHP repository of libraries like that. Clearly, our framework needs match this standard and more important, needs to use libraries from Composer (and other repositories) to leverage the power of open sources.

#Implementation

Implementation of namespace is pretty simple yet understanding it could take some time. It's even getting more confused because too many people on the Internet try to explain it and the way it's explained is far from what the readers should need to know. Even in the PHP manual, namespace document create myths unless your are an experienced developer who can link different pieces of information together.

##Namespace explanation

###Namespace concept and basic syntax

You can think about a namespace system as a "virtual" directory system. Namespaces work with classes (and functions but please forget this) like directories work with files. To put a class into a "virtual folder", use syntax:

```
namespace FolderA\FolderB;

class C{}
```

It's weird that class C is in FolderB even when we don't mention about FolderA. But it's like that because it's not physical! We call it "virtual directory" remember ?

Note that the `namespace ...;` line of code must be the first link of PHP code in the file.

In PHP 5.4, if you don't specify a namespace for a class, then that class is under the global namespace called `\`. As you can see, all of the classes PHP has are in the `\` namespace. Clearly the PHP creators need backward compatible yet still need to apply namespace to those classes.

Also, because PHP was not base on OOP since it begin, there are too many functions, such as date() or is_null() you can call without an object. This is why people said "namespaces work with functions".

#### Accessing a class in a namespace

With the virtual directory system applied to our class, accessing a class is not simple as it was before (but don't worry, we will deal with it in the next section). Consider in our PHP code, we always stand at the root directory. There for, to access C class, we need:

```
$c = new FolderA\FolderB\C;
```

This seems to be long when in a real application where we have longer names than FolderA and more levels of folders. In a large projects with hundred of classes, our code will be messed of with all the paths like above.

PHP solves this by using namespace import and alias.

###Import namespaces

Like `include` or `require` directive, PHP 5.4 introduces the `use` directive (clearly there is not use_once) to work with namespace. The `use` directive is used to import a class (how physically does this work is another story) so that in your code you can use the class name only like normal. For example:

```
use FolderA\FolderB\C; // notice the \C here

$c = new C;

// Create an alias

use FolderA\FolderB\C as C1;
$c = new C1;

```

### How exactly do namespace and use work in our code

In fact, understanding the above concept doesn't help you much. If you start jumping into your code and use namespace, you will find out that it's really hard to know where to start. The problem is most of the explanations you may know are missing the whole point: The file contain our class still need to be ... included!

That mean namespace is actually not a replacement for `include` and `require`. Assume that you are trying to match the virtual folder above, FolderA\FolderB, for class C with the physical directory structure on your disk, you still need 

```
require_once path/FolderA/FolderB/C.php;
use FolderA\FolderB\C;

$c = new C;
```

#### __autoload() save our life

To deal with the ugliness of using namespace together with `include` or `require`, we can leverage PHP magic function __autoload($class). This function is called any time PHP see a class and the file contain that class's code is not loaded yet. The implementation of __autoload($class) function is to find and include the file.

This technique is already used from earlier version of PHP 5.4 to get rid of `include` and `required` in code. Each frameworks before the release of PHP 5.4 has its own way to use __autoload(). In our framework, the __autoload() is implemented in /mymvc/mymvc.php file as you can see.

```
    public static function init($config) {
        spl_autoload_register(array(self, '__autoload'));
        ...
    }

    public static function __autoload($class) {
        $file = WEB_ROOT.$class.'.php';
        if (file_exists($file))
            require_once $file;
        else {
            throw new \Exception('Unable to load class '.$class);
        }
    }
```

The code is pretty simple. Only one notice that $class parameter in this case contain what is called the "fully qualified name" of a class. Also, we don't want to mess up the "virtual directory" system with the physical directory structure we have. Our namespace path always reflect the **file** path to our class. Except that we use a relative path to our WEB_ROOT.

### Other notes about namespace

At this point, it's clear how we use namespace :

1. First of all, namespace by itself has only one purpose, preventing the naming conflict issue when your project has 2 classes with the same name.
1. You can define namespace as you like but the best way is to honor the physical path of your directory structure
1. namespace cannot be use alone without `include` or `require`. Therefore, we utilize `__autoload()` magic method to create a consistent way of loading file with `require`.
1. It's too hard and very messy to use namespace without importing. Using the `use` directive make the code cleaner as it was before namespace is introduce, yet no more naming conflict.

Beside the above notes, you should know about:

[PSR-4 standard of __autoload] (http://www.php-fig.org/psr/psr-4/)
[How PHP resolve an unqualified class/function name] (http://php.net/manual/en/language.namespaces.rules.php) which could be a headache for you while migrating a legacy project to PHP 5.4 (or newer) with namespace.