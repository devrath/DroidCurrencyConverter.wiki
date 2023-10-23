![github-header-image](https://github.com/devrath/Droid-Testing-kit/assets/1456191/078765e7-4163-4dee-9f63-ffab02be8115)


#### Add the plugin in the app-level `build.gradle`
```gradle
plugins {
    id 'de.mannodermaus.android-junit5' version "1.9.3.0"
}
```

### Add the below code in `android` block of app-level `build.gradle`
```gradle
composeOptions {
     kotlinCompilerExtensionVersion '1.4.5'
}
```

#### Add the dependencies in the app-level `build.gradle`
```gradle
testImplementation "org.junit.jupiter:junit-jupiter-api:5.9.3"
testRuntimeOnly "org.junit.jupiter:junit-jupiter-engine:5.9.3"
testImplementation "org.junit.jupiter:junit-jupiter-params:5.9.3"
```