![github-header-image](https://github.com/devrath/Droid-Testing-kit/assets/1456191/d55e6250-b7ee-4a79-b7e2-3c8232baabc6)

<div align="center">

| `Contents` |
| ---------- |
| [What is a test double](https://github.com/devrath/Droid-Testing-kit/wiki/Test-Double#what-is-a-test-double) |
| [What is the need for test double in unit testing](https://github.com/devrath/Droid-Testing-kit/wiki/Test-Double#what-is-the-need-for-test-double-in-unit-testing) |
| [Types of test double](https://github.com/devrath/Droid-Testing-kit/wiki/Test-Double#types-of-test-double) |
| [When to use mocks and when to use fakes](https://github.com/devrath/Droid-Testing-kit/wiki/Test-Double#when-to-use-mocks-and-when-to-use-fakes) |

</div>


## `What is a test double`
A `test double` is a stunt double. It actually stands in the place of a real thing.

<div align="center">

![actors-stunt-doubles-fb110-png__700](https://github.com/devrath/Droid-Testing-kit/assets/1456191/36bb5cad-fd41-4955-afa7-441e5f541512)

</div>

## `What is the need for test double in unit testing`
#### `Scenario`
* We face many problems where a program is dependent on an external program or instance of an external program
* Example your `log-in` screen can be dependent on any eternal service like `google-login`, `facebook-login` etc ..
#### `Problem faced in scenario`
* We want to check scenarios like successful and failure in login and also need to check the login when the services are not available.
* We can't ask the services to behave differently just so that we want to test the test cases. Since it is not our concern how the service works.
#### `Solution for the Problem`
* Using the test doubles we can substitute the `service` with our own and change the behavior of it so that we can test our test cases.


## `Types of test double`

<div align="center">

![screen_flow](https://github.com/devrath/Droid-Testing-kit/assets/1456191/92004b99-ecd9-4594-9af1-0748434cc206)
</div>


## `When to use mocks and when to use fakes`
#### `When Mocks are used`
* They are used when there is no easy way to verify a specific piece of code is executed.
* It is used when we need to test legacy code. Scenarios like when you don't have proper abstraction
* Testing the code that you do not own like third-party code that you cannot access

#### `When Fakes are Used`
* It is used to verify real-world production behavior in a simplified way.
* One example is instead of using persistence storage, We use an in-memory list.

#### `More observations`
* Sometimes when you use mock and write the test cases, the production code gets extended with new functionalities
* The test cases might fail because the new functionalities are not mocked.
* But using a `fake` you are forced to implement all the new implementations since the interface enforces that.
* Overusing the mocks is always not good so just use it absolutely when necessary.
* So if the code is `legacy code` and `code that you do not own` we can use the mocks else always go for `fakes`.