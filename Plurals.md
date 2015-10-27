# Plurals
Look at http://developer.android.com/guide/topics/resources/string-resource.html#Plurals
In CSV/XLS(X) text in square brackets is a quantity. Eg the following CSV part:
```csv
cow[one]  ,cow
cow[other],cows
```
should produce something like this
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
`cowsFound` will contain `"cow"` if count is 1 or `"cows"` otherwise if locale is English (or other which distinguishes that quantities).
Only quantities listed in mentioned link are supported and only that which matches grammar rules from locale's language will be used at runtime (eg. `zero` won't work in English even if `count==0`). If you place such redundant quantities in languages which don't use them lint will show a warning. On the other hand if you miss some relevant quantity for given language lint will show an error. If ignore that error (eg. use only `zero` in default locale and locale at runtime is English)`Resources$NotFoundException` will be thrown at runtime.