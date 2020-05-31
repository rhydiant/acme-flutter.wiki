## Writing Tests

### Test structure

Basic test structure

        void main() {
            test('description', () {
               // setup
               // exercise
               // verify
               // teardown
            });
        }

Using `setup` and `teardown` to execute code before/after _each_ test

        void main() {
            setUp(() {
              ...
            });

            tearDown(() {
              ...
            });

            test('description', () {
               // exercise
               // verify
            });
        }

Use `setUpAll` and `tearDownAll` to execute code before/after _all_ tests.

Use `group`s to organize tests

        void main() {
            group('given some example', () {
                test('description', () {
                   ...
                });
            });
        }

### Writing assertions

Use `expect(actual, matcher)` to assert `actual` expression matches `matcher`, e.g.

        expect('foo', equals('foo'));

        expect('foo', contains('oo'));

        expect(1, greaterThan(0));

        expect('foo,bar,baz', allOf([
            contains('foo'),
            isNot(startsWith('bar')),
            endsWith('baz')
        ]));

Any matcher from the [matcher library](https://pub.dev/documentation/matcher/latest/matcher/matcher-library.html) can be used.

### Using mocks

Use [mockito](https://pub.dev/packages/mockito) to create stubs, mocks, and spies.

Use constructor, property, or method injection to inject mocks.

### Testing async code

Use `async`/`await` in tests, e.g.

        test('description', () async {
           final result = await someAsyncTask();
           expect(result, isTrue);
        });

### Snapshot tests



## Running Tests

`flutter test` to run all tests

`flutter test /test/foo_test.dart` to run a single test file



## Code coverage

To include code coverage, first install `lcov`

    brew install lcov

Then re-run tests and the following to create an HTML report

    flutter test --coverage
    genhtml coverage/lcov.info -o coverage

## Learn more
 - [Testing Flutter Apps (offical docs)](https://flutter.dev/docs/testing)
 - [Dart test package](https://pub.dev/packages/test)