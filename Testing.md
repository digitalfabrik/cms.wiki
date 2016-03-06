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