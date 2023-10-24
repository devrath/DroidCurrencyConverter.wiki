![github-header-image](https://github.com/devrath/Droid-Testing-kit/assets/1456191/d55e6250-b7ee-4a79-b7e2-3c8232baabc6)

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




