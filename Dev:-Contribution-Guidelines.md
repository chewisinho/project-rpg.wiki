# Contribution Guidelines

## Style

1. Please use four spaces instead of tabs.
2. Restrict the length of lines to 120 characters at most.
3. Every class, method, and instance/class variable should have a docstring which describes the purpose and behavior of the object.
4. Explicitly write out all braces, and leave closing braces on their own lines. Examples:

**Bad**:
```
if (condition) doSomething();
```

**Good**:
```
if (condition) {
    doSomething();
}
```

## Testing

Currently, we do not have any requirements for writing tests. However, you must ensure that your code runs (do `make && make run` and test out the change you have made) before committing.

## Git Practices

Starting from release 2.0.0, we will abide by the following Git guidelines. The most important rule is, of course, **never push directly to the master branch**.

### Versioning

The format of the version numbers is `<release>.<feature>.<patch>`. In summary,

* A **release** is a group of features. At the start of each development cycle, a list of features will be agreed upon for the following release. Once each feature in the list is finished, then the entire update will be released at once, and the release number will be incremented. _Historical Note_: Version 1.0.0 is the text-based pilot of the game, while version 2.0.0 is the first official release.
* A **feature** is an extra addition to gameplay, which can include new content, new locations, etc. Features also include backend developments, such as a change to the database system. Essentially, anything that is not a bug fix or minor reorganization of the code is a feature.
* A **patch** is a bug fix or minor change (e.g. adding a getter method to an existing class).

## 