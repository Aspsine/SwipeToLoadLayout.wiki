### SwipeTrigger
* OverView

* Java code:
```java
public interface SwipeTrigger {
    void onPrepare();

    void onMove(int y, boolean isComplete, boolean automatic);

    void onRelease();

    void onComplete();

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