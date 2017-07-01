# SonarQube 

We will track [issues on SonarQube](http://kapalex.ddns.net:9000/issues#resolved=false) as a measurement of code quality.

## Code Smells

Code smells should be removed, set as a low priority task

## Bug

All bugs will be set as high priority

## Vulnerability

All vulnerabilities will be set as high priority

# Testing

## Minimum Coverage

Passing coverage is 65% 

## Test categories

We will split tests into the following categories 
- Unit tests
- Integration tests
- Gui Tests
- _insert more_

### Unit Tests

Will cover tests of basic functionality of a single class
Should not include any gui elements, no database calls (if those are needed DI and Mocking should be used).
Timeout for unit tests is 10 seconds
- [x] Run under Jenkins

### Integration tests 

Testing multiple classes and their interaction
- [x] Run under Jenkins

### Network Tests

Require network connectivity, thus are generally longer than unit tests
- [x] Run under Jenkins

### Long Tests

Have no time limit, and are just long
- [x] Run under Jenkins

### Manual Tests

Require human interaction
- [ ] Run under Jenkins

# Warnings 

No warnings are to be entered in code within the repository.
Warning that cannot be avoided should be suppressed with a thorough explanation in a comment next to the suppression as to why this warning should stay.
Feature branches may include warning, but those warning need to be handled before merging to the master branch.