# 1.	Introduction

Representational State Transfer (REST) is a software paradigm describing the mode of interaction between various entities in a distributed environment. Since it’s a paradigm, it is not bound to a specific programing language or implementation. Any application that fulfils the architectural constraints given by REST can be a RESTful application. Those are:

* Client-Server
* Stateless
* Cache
* Uniform Interface
* Layered System
* (Code-On-Demand)

We use the REST paradigm for the backend API. The API allows people to retrieve data from our webserver that is running Wordpress. More particularly, a user sends a specific string to the API, which then parses the string and returns the desired value. A user could be the Integreat smartphone-app requesting the most recent contents for a specific instance like Augsburg.


# 2.	REST
Some more words about the theory. To make it more concrete, the text contains various examples that combine theory and our Integreat REST API.

* Client-Server
 * This basically means, that we have clients demanding a service provided by a server. 
 * In our system Clients are represented by the Integreat smartphone-app, whereas the Server is represented by the webserver hosting Wordpress.
* Stateless
 * The server does not store any state-information about clients. The client itself has to provide all necessary information in order to make her request viable. HTTP itself for example is stateless. HTTP Cookies introduce state to the HTTP protocol.
 * We do not require any state in order to grant service. All we need is a timestamp provided by the client. Every couple of hours the Integreat App queries the server for content. Obviously, the server only transfers which has not been received by the client yet. For this purpose, the client sends date and time of her most current content download.
* Cache
 * The server temporarily stores data of responses to previous requests in order to reuse that data for future. This is especially important if generating data is expensive and future requests are likely to desire the same piece of data and can thus be reused.
 * Since we have no performance issues so far, caching is not involved in our API yet. It however makes sense to introduce caching. This is because gathering the data requires processing various database queries. Furthermore, it is very likely that the information of one response can be reused for future responses. New and fresh content has to be propagated to all clients and it is very likely, that most clients are missing the same piece of information.
* Uniform Interface
 * RESTful applications utilize uniform interfaces to communicate with the clients. Or in other words, clients know how to deal with a REST interface.
   * Resources are uniquely identified by their URI: `HTTP://example.com/cat/lucy` will return the dataset to cat Lucy and `HTTP://example.com/dog/paul` will return information about a dog named Paul.
   * Data is accessed using uniform methods. HTTP already comes up with GET to retrieve content, PUT/POST to push/modify content or DELETE to erase data. In the examples above, we only used GET methods.
   * The representation of a resource (data format) is independent from the resource. Depending on the preceding request, it the data format of the response can be XML, HTML, JSON, …
 * The GET-request 
   `http://vmkrcmar21.informatik.tu-muenchen.de/wordpress/augsburg/de/wp-json/extensions/v0/modified_content/pages?since=2016-02-29` returns a JSON containing all modified content since the 29th of February 2016.
* Layered System



_Travis CI_ provides a [web interface](https://travis-ci.org/Integreat/cms/jobs/), where you can inspect the steps taken in order to build and test your `git commit`.

Example:

[`Commit 4b810f0`](https://travis-ci.org/Integreat/cms/jobs/121155490)

Viewing the website, you’ll see a log of what has happened:


* `worker information` and `build system information` provides details about the system and its pre-installed software.
* `git clone --depth=50 https://github.com/Integreat/cms.git Integreat/cms` , our git repository is cloned
* Next, _PHP_ version 5.5 is installed
* Line 178 to 627 are the execution results of the commands given by our `.travis.yml`

The majority of the log is self-explaining. However, the _Composer_ part isn’t and this is why we dive a bit deeper here.

# 3.	_Composer_

This section is not necessarily required for testing. However, reading it provides a better overall understanding of the subject.
As your _PHP_ applications become larger and more complex, managing dependencies via a list of includes becomes a chore, and it's also seen as bad practice today. The _Composer_ manages packages on a per-project basis, installing them inside of a project. Thus, it is a dependency manager.

Example:

* You have a project that depends on a number of libraries.
* Some of those libraries depend on other libraries.
* _Composer_ enables you to declare the libraries you depend on.
* _Composer_ finds out which versions of which packages can and need to be installed, and installs them (including the packages your required package depend on)

To start using _Composer_ in a project, all we need is a `composer.json` file, like the one we have.

        {
            "require-dev": {
            "10up/wp_mock": "dev-master",
            "phpunit/phpunit": "4.8.*",
            "mockery/mockery": "^0.9.4",
            "guzzlehttp/guzzle": "^6.1"
        },
        "require": {
            "wp-cli/wp-cli": "^0.22.0"
        }
    }

This file describes dependencies of a project. The first (and often only) term specified within the `composer.json` is the `require` key, telling _Composer_ which packages the project depends on. The `require-dev` packages are packages that aren't necessary for our project to work and that shouldn't be included in the production version of it (like _PHPUnit_).

By running the command `composer install` (see _Travis CI_ log, line 178) all the dependencies are downloaded from the _**Packagist**_ repository and installed locally (which you can view within the log file, too, when expanding line 178) within the `vendor` directory. The downloaded packages very often utilize additional packages, too. The _WP-CLI_ application for instance requires various _Symphony_ packages (see the `composer.json` of `wp-cli` within the `vendor/wp-cli/wp-cli/` directory). _Composer_ of course takes care of those dependencies by downloading them for us.

Finally, we have all required packages and their dependencies installed within the `vendor` directory. But how can we use them?
Without _Composer_, we would still have to `include`/`require` all the classes of the projects needed for our project. _Composer_ however provides a feature called **Autoloading**. Basically, all we have to do – in order to be able to use all the classes right away – is to include one tiny piece of code within some central bootstrap file:

    require_once __DIR__ . '/../vendor/autoload.php';

This is just a fake loader for `vendor/composer/autoload_real.php`, which in turn generates a couple of `autoload` files within the `vendor/composer` directory. As a result, an `autoload_classmap.php` file is generated, which contains a key-value map. With the key being the name abstraction of the class, the value represents the absolute path of that class. 

Example entry:

    'File_Iterator' => $vendorDir.'/phpunit/php-file-iterator/src/Iterator.php'

Now we can easily instantiate the `Iterator`-class, within our code, without the need for further includes:

    $iterator = new File_Iterator();

In the background, _Composer_ now scans `autoload_classmap.php` for the key `File_iterator` and automatically includes `'path/to/vendor/vendor/phpunit/php-file-iterator/src/Iterator.php'` one line above, internally using _PHP_’s `spl_autoload_register()` function. 

# 4.	_PHPUnit_

You have pulled and installed the _**Integreat**_ project as described, and thus you should have _PHPUnit_ installed already. _Composer_ did everything for you. _PHPUnit_ has a central configuration file, `phpunit.xml`. As you have pulled this file from `github/Integreat`, it comes preconfigured and should look like this:

    <phpunit bootstrap="tests/bootstrap.php">
	    <testsuites>
		    <testsuite name="Unit">
			    <directory>tests/unit</directory>
		    </testsuite>
	    	    <testsuite name="Integration">
		    	    <directory>tests/integration</directory>
		    </testsuite>
	    </testsuites>
    </phpunit>

The XML-file specifies the bootstrap file (to launch `vendor/autoload.php`) and the location for test cases. As you can see, we have two directories for test cases. One is for unit-tests and the other is for integration tests. 

As for the directory structure within the `tests/unit/` folder, we suggest that it should match the codebase directory structure. Example:
Your root directory (`wordpress`) looks somewhat like this: 
	
    ./wordpress/.git/
…
    ./wordpress/tests/
    ./wordpress/wp-admin/`
    ./wordpress/wp-content/
…

Now imagine, you want to test your new plugin `ig-my-new-plugin` (this is by the way our naming convention for self-written plugins: '`ig`' prefix and dashes in between), which is located at

    ./wordpress/wp-content/plugins/ig-my-new-plugin/my_new_plugin.php

The corresponding test case should be located at: 

    ./wordpress/tests/unit/wp-content/plugins/ig-my-new-plugin/my_new_pluginTest.php

As for the naming convention for unit tests, we suggest '`filenameTest`'.

Now that we finally decided on where to store the file and how its name should be, it’s time to write a first test. We want to write a very simple unit test for our new plugin.

For the test case, we need to create a class a name equal to the filename. Furthermore, that class has to extend the `PHPUnit_Framework_TestCase`.

    class my-new-pluginTest extends PHPUnit_Framework_TestCase{
    	   public function testTrueIsTrue() {
       		   $this->assertTrue(true);
    	   }
    } 

Within the test case, we only have one statement:

    $this->assertTrue(true);

which is semantically equal to:

    if (true == true)  return test passed
    else 		   return test failed

Similarly, there’s an `assertFalse()` function. _PHPUnit_ provides a whole bunch of different assert functions. `assertArrayHasKey()`, `assertEquals()`, `assertFalse()`, `assertSame()` and `assertTrue()` are the most common ones.

For further information I recommend the tutorial of [Juan Treminio](https://jtreminio.com/2013/03/unit-testing-tutorial-part-2-assertions-writing-a-useful-test-and-dataprovider/) or the [official documentation](https://phpunit.de/documentation.html).

But before we leave this chapter, I would like to address the concept of **Mocking**. Modelling the expected behaviour is easy if the code you want to test is transparent, meaning that it is comprehensible, not too extensive, independent from inaccessible 3rd party code, …

Imagine, within your code you utilize a 3rd party web API. Testing your code, everything could happen. Your request could be invalid or the servers providing the API could be temporarily inaccessible. What if the interface changes? All those cases makes test fail, although it’s actually not your code that’s wrong.

Mocking (Mock: Ger. “Attrappe”) is a technique, used in software testing to get rid of the problems stated above. You basically replace those complicated, opaque parts of the code with simple fake code, modelling the expected behaviour. For further information, I recommend the tutorial of [Juan Treminio](https://jtreminio.com/2013/03/unit-testing-tutorial-part-4-mock-objects-stub-methods-dependency-injection/) or the documentation of the [_PHPUnit_ mocking framework](https://phpunit.de/manual/current/en/test-doubles.html ).

There are various mocking Frameworks that ease the use of mocks a lot. _PHPunit_ comes up with one as well as _Wordpress_ does. The mocking Framework of _Wordpress_ is called _**WP_Mock**_ and it is utilized to mock _Wordpress_ behaviour.
A good starting point here is provided by the _Github_ site of the [_WP_Mock_ project](https://github.com/10up/wp_mock/blob/master/README.md).

# 5.	Summary

The `composer.json` defines dependencies on [`phpunit`](https://phpunit.de/) for the actual unit tests, [`wp_mock`](https://github.com/10up/wp_mock) for mocking WordPress functionality and [`mockery`](http://docs.mockery.io/en/latest/) to mock classes (e.g. from other plugins).
There is also a dependency on [`guzzle`](http://docs.guzzlephp.org/en/latest/) to send HTTP requests.

Every test class should then extend `TestCase` from `WP_Mock\Tools\TestCase` so that the testing framework is properly set up.
Note that unit tests as of now only work for plugins that do not have any dependencies on the WordPress core or other plugins since these are only partially or not at all loaded.
At test case could then look like this:

    <?php

    use WP_Mock\Tools\TestCase;

    class DummyTest extends TestCase {
    	public function testTrueIsTrue() {
    		$this->assertTrue(true);
    	}
    }


To run the tests, run `phpunit` in your WordPress directory.