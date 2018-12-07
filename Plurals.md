# Plurals
In CSV/XLS(X) text in square brackets is a quantity. E.g. the following CSV fragment:
```csv
cow[one]  ,cow
cow[other],cows
```
will produce the following XML:
```xml
<plurals name="cow">
        <item quantity="one">cow</item>
        <item quantity="other">cows</item>
</plurals>
```
Then if you use:
```java
String cowsFound = getResources().getQuantityString(R.plurals.cow, count);
```
`cowsFound` will contain `"cow"` if count is 1 or `"cows"` otherwise if locale is English (or other which distinguishes those quantities).
Only quantities [supported by Android](http://developer.android.com/guide/topics/resources/string-resource.html#Plurals) can be used and only that which matches grammar rules from locale's language will be used at runtime (eg. `zero` won't work in English even if `count == 0`). If you place such redundant quantities in languages which don't use them lint will show a warning. On the other hand if you miss some relevant quantity for given language lint will show an error. If that error is ignored (e.g. only `zero` is used in default locale and locale at runtime is English)`Resources$NotFoundException` will be thrown at runtime.