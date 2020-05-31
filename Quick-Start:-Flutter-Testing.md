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

Create a mock

        class MockService extends Mock implements SomeService {}

Use constructor, property, or method injection to inject mocks, e.g.

        test('description', () {
            final mockService = MockService();
            final sut = Sut(service: mockService);
            ...
        });

Verify interactions with a mock

         verify(mockService.someMethod());

         verify(mockService.someMethod()).called(2);

         verifyNever(mockService.someMethod());

Using stubs

        test('description', () {
            final mockService = MockService();            
            when(mockService.someMethod()).thenReturn('foo');
            final sut = Sut(service: mockService);
            ...
        });

Stub exceptions

        when(mockService.someMethod()).thenThrow(RangeError('foo'));

Stub async methods

        when(mockService.someAsyncMethod()).thenAnswer((_) => Future.value('foo'));

Stub with argument matches

        when(mockService.someMethod('foo')).thenReturn('bar');

        when(mockService.someMethod(any)).thenReturn('bar');

        when(mockService.someMethod(argThat(startsWith("foo")))).thenReturn('bar');

### Testing async code

Use `async`/`await` in tests, e.g.

        test('description', () async {
           final result = await someAsyncTask();
           expect(result, isTrue);
        });

### Widget tests

Use `testWidgets` to get access to a `WidgetTester`

        testWidgets('description', (WidgetTester tester) async {
            ...
        }

Use `pumpWidget` to run your widgets build method

        testWidgets('description', (WidgetTester tester) async {
            tester.pumpWidget(MyWidget());
        }

Use finders to locate expected (child) widgets

        find.text('foo');

        find.byKey(Key('foo'));

        find.byType(CupertinoButton);

Use matchers to verify

        findsOneWidget

        findsNWidgets(3)

Example;

        expect(find.byType(CupertinoButton), findsOneWidget);

### Snapshot tests

Use the `matchesGoldenFile` matcher to assert a widget matches a given image

        await expectLater(find.byType(MyWidget), matchesGoldenFile('main.png'));

Create master images with `flutter test --update-goldens`. Run without `--update-goldens` to test for an existing match.

## Running Tests

`flutter test` to run all tests

`flutter test /test/foo_test.dart` to run a single test file

`flutter test --name SomeDescription` to run a named `group` or `test`

Skip tests by adding `skip` to a `group`, `test` or `expect`, e.g.

        test('description', () {
            ...
        }, skip: true);

## Code coverage

To include code coverage, first install `lcov`

    brew install lcov

Then re-run tests and the following to create an HTML report

    flutter test --coverage
    genhtml coverage/lcov.info -o coverage

## Learn more
 - [Testing Flutter Apps (offical docs)](https://flutter.dev/docs/testing)
 - [Dart test package](https://pub.dev/packages/test)