## Positive Indicators of a Linux compatible build

### Grep

* Check for `#if os(Linux)`

The biggest issue here is that it wouldn't even catch blatantly Linux friendly packages like [vapor core](https://github.com/vapor/core/) because they don't ever do it.

## Parse CircleCI configuration (if it exists)

[Example circle.yml](https://github.com/vapor/core/blob/master/circle.yml)

* Check for anything `linux` in jobs? This is really unreliable as those job names seem completely arbitrary. Ugh.

## Parse Travis configuration (if it exists)

[Example .travis.yml](https://github.com/AlwaysRightInstitute/cows/blob/master/.travis.yml)

* Look for an `os: linux` key? Can it be anywhere? Ugh, again this is pretty awful.