### SwipeTrigger
* OverView

* Java code:
```java
public interface SwipeTrigger {
    void onPrepare();

    void onSwipe(int y, boolean isComplete);

    void onRelease();

    void complete();

    void onReset();
}
```
### SwipeRefreshTrigger
* OverView

* Java code:
```java
public interface SwipeRefreshTrigger {

    void onRefresh();

}
```
### SwipeLoadMoreTrigger
* OverView

* Java code:
```java
public interface SwipeLoadMoreTrigger {
    
    void onLoadMore();

}
```