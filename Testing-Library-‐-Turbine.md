![github-header-image](https://github.com/devrath/Droid-Testing-kit/assets/1456191/152fcc85-068f-432c-8c93-970f472384cd)

## `Scenario`
* When we are testing the `states` in a `view model` or in any other place, There comes a requirement where we need to test the order in which the states are triggered.
* Say for example, loading started state is triggered ----> then ---> API call is successful is triggered ----> then ---> loading successful state is triggered
* Now when we test the state reference, only it holds the last state when testing the states.
* But we might need to check the order of the states triggered and also whether other states are triggered.
* In such a scenario, we can use `turbine`.

## `Library`
* [**Github**](https://github.com/cashapp/turbine)


