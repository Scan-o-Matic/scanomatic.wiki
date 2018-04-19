Everyone is more than welcome to report and/or help solve [issues](https://github.com/local-minimum/scanomatic/issues).

# Condensed description

1. Fork the repository, or if you have write access make a branch in the repository for the feature you want to work on.
2. Develop using small commits (not too much code in each, and preferably only one thing per commit)
3. If you are developing new functionality, write tests for the code
3. Check that your changes follow standards and pass the tests:
   * `arc lint`
   * `tox`
4. Make a pull request against `local-minimum/scanomatic:master` as base.
5. Await comments and attend to conflicts.
6. When your branch is accepted. You can start over at step 1 on a new feature branch for the next issue.

# Coding style / linting

## Python

The code should follow python PEP standards and will be tested against `pep8` and `pyflakes`.

## JavaScript

The code should follow [this](https://github.com/airbnb/javascript) standard with the exception of 4 spaces indentation rather than 2. The code is tested by `jshint`.

# Testing

## Python

`tox` performs the testing of python code and tests should be written with `pytest`.

## JavaScript

Testing is run by `jasmine`.


We don't ensure support for IE, but code should be working on current versions of FireFox, Chrome and Edge. Preferably there's a good support on mobile. Check with [https://caniuse.com](https://caniuse.com)

### React UI

`npm run storybook` (you might need `npm install` first) and then [http://localhost:9001](http://localhost:9001) to inspect designed components. Intro here: [https://storybook.js.org/basics/writing-stories/](https://storybook.js.org/basics/writing-stories/)
