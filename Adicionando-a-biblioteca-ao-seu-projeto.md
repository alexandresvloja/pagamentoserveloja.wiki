Em Project.gradle, deve está assim:
 ```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

Em App.gradle, deve está assim:

```gradle
dependencies {
    ...
    compile 'com.github.alexandresvloja:pagamentoserveloja:1.0.5'
}
```