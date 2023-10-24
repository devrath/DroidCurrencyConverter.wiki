![github-header-image (1)](https://github.com/devrath/Droid-Testing-kit/assets/1456191/de77646c-194d-455c-9542-8f254936d979)

## `Observation`
* What we do here is extend the class and we override the functions and just keep it empty.
* By doing this we can ensure the class uses the the implementation will not fail since this `dummy` essentially does not perform anything.
* By doing so we can test other functionalities of the code.


## `Code`
**`LoginService.kt`** --> This is our service class
```kotlin
interface LoginService {
    fun connectToServer()
    fun makeConnection() : Boolean
    fun disconnectFromServer()
}
```

**`LoginServiceImpl.kt`** --> This is the implementation for the service
```kotlin
open class LoginServiceImpl : LoginService {
    override fun connectToServer() { }
    override fun makeConnection(): Boolean {
        if(someCustomImplementation()){ return true }
        else{ return false }
    }

    override fun disconnectFromServer() { }

    private fun someCustomImplementation(): Boolean {
        // Some implementation logic
        return true;
    }
}
```
**`LoginServiceImplDummy.kt`** --> This is the implementation for the service
```kotlin
class LoginServiceImplDummy : LoginServiceImpl() {
    override fun connectToServer() {
        super.connectToServer()
    }
    override fun makeConnection(): Boolean {
        super.makeConnection()
        return false
    }
    override fun disconnectFromServer() {
        super.disconnectFromServer()
    }
}
```


