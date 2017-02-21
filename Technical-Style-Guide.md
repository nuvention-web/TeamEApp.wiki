Technical Style Guide
=====================

This technical style guide covers the coding convention the our team uses to develop our their software. It covers coding conventions, team norms regarding GitHub behavior, testing and release procedures, and external technical resources to will be useful for people contributing to the project.

The sections are here; depending on the team they may warrant their own pages
# Commenting and naming convention. 

- Name functions and classes using [camel case](https://google.github.io/styleguide/jsguide.html#naming-camel-case-defined)
    * For functions, the first letter of the first word should be lowercase
    * For classes, the first letter of the first word should be uppercase 
- Put each class in its own file and give the file the same name as the class in camel case.
- Our team will be following the [Angular Style Guide](https://angular.io/docs/ts/latest/guide/style-guide.html)
- Our team will also be following the [Angular File Structure](https://angular.io/docs/ts/latest/guide/style-guide.html#!#file-tree) or this [Scalable File Structure](https://github.com/toddmotto/angular-styleguide#scalable-file-structure) 

# Git Norms 
- Our team will create a new branch for each individual bug, enhancement, story, or other issue.
- Branches should be named with the a prefix that specifies the type or issue, the story or issue number, and a brief description. (ex: story1-initial-implementation-of-architecture)
- GitHub Workflow
  1. Assess issue and assign priority and size
  2. Develop
  3. Testing (by individual)
  4. Submit pull request and mark with appropriate status label
  5. Code must be reviewed and tested by a different developer
  6. Repeat Steps 2-5 steps if necessary
  7. Merge branch into master

# Test Framework and Release Procedures
TBD. Speaking of testing, are there tools that you be using (e.g. PHPunit, Jasmine, CURL).  Any proposed Testing Framework and Release Procedures.

# Link to additional technical resources
- [Angular](https://angular.io/docs/js/latest/guide/index.html)
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
- [MongoDB Documentation](https://docs.mongodb.com/manual/meta/style-guide/)