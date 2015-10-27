# Arrays
Look at http://developer.android.com/guide/topics/resources/string-resource.html#StringArray
In CSV/XLS(X) square brackets at the end of name mean that is an array, not a single string. Eg. the following CSV part:

```csv
planets_array[]  ,Mercury
planets_array[],Venus
```
Should produce the following XML:
```xml
<string-array name="planets_array">
        <item>Mercury</item>
        <item>Venus</item>
    </string-array>
```
Example of usage:
```java
Resources res = getResources();
String[] planets = res.getStringArray(R.array.planets_array);
```
Note that given array in all translations should be equal-sized.
