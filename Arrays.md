# Arrays
Look at http://developer.android.com/guide/topics/resources/string-resource.html#StringArray
In a CSV/XLS(X) square brackets at the end of a name mean that is an array, not a single string. E.g. the following CSV part:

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
