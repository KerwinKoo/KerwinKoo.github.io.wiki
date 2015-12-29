# android findviewid 模板类

```java
private <T extends View> T findViewId(int resID) {
        return (T) findViewById(resID);
    }
```