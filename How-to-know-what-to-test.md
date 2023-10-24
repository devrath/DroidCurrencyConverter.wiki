![github-header-image (1)](https://github.com/devrath/Droid-Testing-kit/assets/1456191/ea9ec98f-20a4-45c9-9b93-a0885be0fdfc)

## `How to determine whether to write test cases or not ?`

#### `How critical is the code for the core functionality of the app`
* It makes sense to write tests for the features that are used most in the application.
* If there is a feature that is used by 85% of users of the application and there is a feature that is used by 5% of the users of the application.
* If you write the tests for the feature that is used by just 5% of users and not the feature used by 85% of users. it will be a waste of writing the test cases Since you need to write more tests for features that are used by more users.

#### `What is the business value of the piece of code`
* We need to write tests for business logic that contributes more revenue for the app even if the logic is small.
* If the code fails there, the app will end up making less money and cause a problem for the business.

#### `How complex is the code you are testing`
* If the code is very complex in such a way that looking at the code you cannot determine how to test it. 
* For such a feature it is a must for writing the test cases

#### `How likely the code is going to change`
* If there is a piece of code that keeps changing when more logic gets added to the application.
* In such a scenario, It is logical to write more tests for such a piece of code. 

## `Where not to write the test cases`
* One scenario is where there is a third-party library and there is no need to write tests for the third party because the responsibility for writing the tests lies with the owner of the library and not the developer who uses it.
* But if you use the library and make something, You could write a test for that particular thing.
* For example using `Room` library you don't need to test whether the room does insertion but if you write a complex query that returns something, You can test that.