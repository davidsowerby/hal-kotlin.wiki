
# Change Log for hal-kotlin


# [0.5.3.2.a87244c](https://github.com/davidsowerby/hal-kotlin/tree/0.5.3.2.a87244c) (2017-07-25)

## Summary

- Removed all Kotlin based tests, reverted to Spock.  Kotlin test classes moved to src
- Replaced a Spock test with Spek to overcome Groovy-Kotlin gap
- kaytee-plugin applied
- Additional tests for Java 8 Optional and dates
- Added Java 8 modules to HalMapper


## Issues closed
   None

## Detail

Removed all Kotlin based tests, reverted to Spock.  Kotlin test classes moved to src

Spock tests do not see Kotlin tests classes in the test folder


---

Replaced a Spock test with Spek to overcome Groovy-Kotlin gap


---

kaytee-plugin applied


---

Additional tests for Java 8 Optional and dates


---

Added Java 8 modules to HalMapper


---
---

# [0.5.1.12](https://github.com/davidsowerby/hal-kotlin/tree/0.5.1.12) (2017-03-10)

## Summary

- Fix [1](https://github.com/davidsowerby/hal-kotlin/issues/1) HalResource.href() added.  Rewrote Links to reconstruct HalLink instances as they are read back from JSON


## Issues closed

### Enhancements
- [1](https://github.com/davidsowerby/hal-kotlin/issues/1) HalResource.href()
 


## Detail

Fix [1](https://github.com/davidsowerby/hal-kotlin/issues/1) HalResource.href() added.  Rewrote Links to reconstruct HalLink instances as they are read back from JSON


---
---

# [0.5.0.11](https://github.com/davidsowerby/hal-kotlin/tree/0.5.0.11) (2017-03-02)

## Summary

- Core functionality complete, but missing Functional Test and handling of invalid Json
- Initial commit


## Issues closed
   None

## Detail

Core functionality complete, but missing Functional Test and handling of invalid Json


---

Initial commit

---
---
