
# Change Log for eventbus-api


# [0.12.0.0](https://github.com/davidsowerby/eventbus-api/tree/) (2018-04-03)

## Summary

- Update Kotlin, Gradle and KayTee


## Issues closed
   None

## Detail

Update Kotlin, Gradle and KayTee


---
---

# [0.11.0.0](https://github.com/davidsowerby/eventbus-api/tree/0.11.0.0) (2018-01-10)

## Summary

- Removed `BusProvider`s - they are unnecessary as the more general Guice Provider<ABus> can be used
- Fix [5](https://github.com/davidsowerby/eventbus-api/issues/5) SubscribeTo javadoc expanded


## Issues closed

### Documentation
- [5](https://github.com/davidsowerby/eventbus-api/issues/5) Behaviour of subscribeTo
 


## Detail

Removed `BusProvider`s - they are unnecessary as the more general Guice Provider<ABus> can be used


---

Fix [5](https://github.com/davidsowerby/eventbus-api/issues/5) SubscribeTo javadoc expanded


---
---

# [0.10.0.1](https://github.com/davidsowerby/eventbus-api/tree/0.10.0.1) (2018-01-09)

## Summary

- See [81](https://github.com/davidsowerby/kaytee-plugin/issues/81) - replaced build.gradle file


## Issues closed
   None

## Detail

See [81](https://github.com/davidsowerby/kaytee-plugin/issues/81) - replaced build.gradle file


---
---

# [0.10.0.0](https://github.com/davidsowerby/eventbus-api/tree/0.10.0.0) (2018-01-08)

## Summary

- Extracted from Krail core and restructured
- Initial commit


## Issues closed
   None

## Detail

Extracted from Krail core and restructured

Represents an implementation independent wrapper interface, providing an EventBus (messages are of type Object) and MessageBus (messages of type BusMessage

Removed any references to bus scope - these are an implementation consideration


---

Initial commit

---
---
