Attribute&Configuration | Doc  
:---- | :---- 
`app:refresh_enabled="true|false"` <br> `setRefreshEnabled(true|false)` | `switch refresh function on or off` 
`app:load_more_enabled="true|false"` <br> `setLoadMoreEnabled(true|false)` | `switch load-more function on or off` 
`app:swipe_style="classic|above|blew|scale"` <br> `setSwipeStyle(STYLE.CLASSIC|STYLE.ABOVE|STYLE.BLEW|STYLE.SCALE)` | `config the style of refresh header or load-more footer` 
`app:refresh_trigger_offset` <br> `setRefreshTriggerOffset(int)` | `offset the you can swipe to tigger refresh, default value is header view height, this value must bigger than default value` 
`app:load_more_trigger_offset` <br> `setLoadMoreTriggerOffset(int)` | `offset the you can swipe to tigger load-more, default value is footer view height, this value must bigger than default value` 
`app:refresh_final_drag_offset` <br> `setRefreshFinalDragOffset(int)` | 3
`app:load_more_final_drag_offset` <br> `setLoadMoreFinalDragOffset(int)` | 3
`app:release_to_refreshing_scrolling_duration` <br> `setReleaseToRefreshingScrollingDuration(int)` | 3
`app:refresh_complete_delay_duration` <br> `setRefreshCompleteDelayDuration(int)` | 3
`app:refresh_complete_to_default_scrolling_duration` <br> `setRefreshCompleteToDefaultScrollingDuration(int)` | 3
`app:default_to_refreshing_scrolling_duration` <br> `setDefaultToRefreshingScrollingDuration(int)` | 3
`app:release_to_loading_more_scrolling_duration` <br> `setReleaseToLoadingMoreScrollingDuration(int)` | 3
`app:load_more_complete_delay_duration` <br> `setLoadMoreCompleteDelayDuration(int)` | 3
`app:load_more_complete_to_default_scrolling_duration` <br> `setLoadMoreCompleteToDefaultScrollingDuration(int)` | 3
`app:default_to_loading_more_scrolling_duration` <br> `setDefaultToLoadingMoreScrollingDuration(int)` | 3