![github-header-image (2)](https://github.com/devrath/Droid-Testing-kit/assets/1456191/c672df2a-142f-47e5-b408-b8751c9cf277)

## `Scenario`
* Sometimes you have a scenario when you have a `suspend` function in the production code.
* This suspend function has two parallel co-routines that spawn independently.
* The enclosing suspend function waits for the two of them to complete, Only then result is returned.

## `Run Blocking Way`
* Here we can use the `runBlockingWay` 