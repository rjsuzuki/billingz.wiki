Note: all examples are using Groovy for gradle, and Kotlin for project classes.

## Use Case 1: I want to integrate this library into a single application project.

### Scenario A: Integrate support for either Amazon or Google marketplace.

project build.gradle
Groovy
```
repositories {
    mavenCentral()
    google()
    maven { url "https://jitpack.io" }
}

```
app/module build.gradle
Groovy
```
repositories {
    // 1. always need to implement the base package
    implementation "com.github.rjsuzuki.billingz:core:v$current_billingz_version"

    // 2a. implement the google package
    implementation "com.github.rjsuzuki.billingz:google:v$current_billingz_version"

    // 2b. Or, implement the amazon package
    implementation "com.github.rjsuzuki.billingz:amazon:v$current_billingz_version"
}

```

activity/fragment
```
class ExampleActivity: AppCompatActivity() {
    
    private lateinit var store: Storez
    private val orderUpdater = object: Salez.OrderUpdaterListener { 
        override fun onComplete(receipt: Receiptz) {
            // grant entitlement of the product to the user
        }
        override fun onFailure(order: Orderz) {
           // respond to failed purchases here
        }
    }
    private val orderValidator = object: Salez.OrderValidatorListener { 
        override fun validate(order: Orderz, callback: Salez.ValidatorCallback) {
            // Add your local and/or backend validation logic here
            if (isOrderValid) {
                callback.validated(order) // this will consume/acknowledge purchase
            } else {
                callback.invalidated(order) // this will cancel the purchase
            }
        }
    }
    
    override fun onCreate(savedInstanceState: Bundle?) {
        store = BillingzStore.Builder()
              .setOrderUpdater(orderUpdater)
              .setOrderValidator(orderValidator)
              .setAccountId(userId)
              .setNewVersion(true) // this will enable the Android Billing Library v5+
              .build(this)
       lifecycle.addObserver(store) 
    }
    override fun onResume() {
        // if there's a use case where you can't use the androidx lifecycle class,
        // you can still manually call resume or the other respective lifecycle callbacks.
        store.resume() 
    }
    override fun onPause() {}
    override fun onDestroy() {}

}
```

### Scenario B: Integrate support for both Amazon and Google marketplaces.

project build.gradle
Groovy
```
repositories {
    mavenCentral()
    google()
    maven { url "https://jitpack.io" }
}
```

In order to support both marketplaces, a single-module project will have two known options with Gradle:
1. Either have both `google` and `amazon` packages implemented and compiled together.
2. Implement both packages, but utilize gradle build Types and/or Flavor variants to selectively compile one or the other. The possible combinations of type and flavors is abundant so please review the [android documentation on build variants](https://developer.android.com/studio/build/build-variants) for more details.

app/module build.gradle
Groovy
```
android {
    ...
    buildTypes {
        debug { ... } 
        release { ... }
    }

    flavorDimensions "app"
    productFlavors {
        google {
            dimension "app"
            applicationIdSuffix ".google"
        }
        amazon {
            dimension "app"
            applicationIdSuffix ".amazon"
        }
    }
}
repositories {
    // 1. always need to implement the base package
    implementation "com.github.rjsuzuki.billingz:core:v$current_billingz_version"

    // 2. implement the google package for the google flavor only
    googleImplementation "com.github.rjsuzuki.billingz:google:v$current_billingz_version"

    // 3. implement the amazon package for the amazon flavor only
    amazonImplementation "com.github.rjsuzuki.billingz:amazon:v$current_billingz_version"
}

```
 
### Best Practices
When integrating support for both `Google` and `Amazon` packages, always use the base classes (interface) provided by the `Core` package so that your project can seamlessly transition to either marketplaces with little to no extra code. The base classes can be easily identified by this library's naming convention of ending the class in the character 'z'. 

For example:
- base: `Productz`
- amazon: `AmazonProduct`
- google: `GoogleProduct`

If there are use cases where you need to rely on data from either marketplaces, you can use casting:
* e.g `order as GoogleOrder` or `order as AmazonOrder`


 