This page describes & outlines the technical standards and processes (not business processes) that contributors are expected to adhere to.  Rather than having long and opinionated discussions around the right way to do things, we'll adopt some industry best practices and de facto standards as outlined below.  If you have concerns about any of these, please bring them up for discussion.

## Development
### Code Style Guide & Frameworks
* Python: [Google's Python Style Guide](https://google.github.io/styleguide/pyguide.html)
* Javascript: TBD
* HTML: TBD

### Git & Github
* [Swimlane](http://nvie.com/posts/a-successful-git-branching-model/) approach
* For now @benreece will be the gatekeeper to the primary branches `development` and `master`.  Before assigning a pull request to @benreece for merge, the pull request must be reviewed by at least 1 other developer.

### Code Quality
* All submitted code must have 90+% unit test code coverage to be accepted.  The `test.sh` script in the project root directly will run the tests and tell you what the code coverage is.
* All submitted code must have flake8 and pylint run on them, and be clean of any messages related to the submitted code.  The `check.sh` script will run these and provide the output.

### Project/Task Management
* Options:
  * Github tasks?
  * Something else?

## Release
TBD