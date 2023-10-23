![github-header-image (1)](https://github.com/devrath/Droid-Testing-kit/assets/1456191/da4ec000-14fe-404c-9196-e365114dcdf6)

## `Code`
```kotlin
@RepeatedTest(100)
fun `Add multiple products, total price sum is correct`(){
        val productOne = Product(id = 1, name = "Product-1", price = 1.0)
        val productTwo = Product(id = 2, name = "Product-2", price = 2.0)
        cart.addProduct(productOne,1)
        cart.addProduct(productTwo,1)

        assertThat(cart.getTotalCost()).isEqualTo(3.0)
}
```

## `Why this is useful`
* We can use `@RepeatedTest(100)` for example to run a test 100 times or any number of times needed.
* This ensures that the test is successful all the number of times.
* It is especially useful because it helps to identify the `flaky` tests.
* `Flaky` tests are the tests that run sometimes and fail sometimes.