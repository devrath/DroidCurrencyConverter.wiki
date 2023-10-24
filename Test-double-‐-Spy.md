![github-header-image (1)](https://github.com/devrath/Droid-Testing-kit/assets/1456191/1449287e-7faf-4b6a-afa1-46bbdc7bb98b)
## `Observation`
* `Spy` is like a partial mock meaning, a part of the object will be mocked but part of it will be real implementation.

## **` Comparing mockk with spy `**
* `Mock` is actually trying to be an interface.
  * When you specify a `mock` you are just checking the return method of that mock.
  * `Mock` sees just the method calls and not the structure inside it.
  * Thus `mock` runs the method and ignores the body.
* `Spy` is trying to be the actual class.
  * By using a spy, the entire class is running, the body of the class is running, the entire structure is running.
  * `Spy` sees not just the calls of method but also the body in it. 
  * Thus `spy` runs the method and the body. 