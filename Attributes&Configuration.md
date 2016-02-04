Attribute | Configuration | Doc  
:---- | :---- | :---- 
`app:refresh_enabled="true|false"` | `setRefreshEnabled(true|false)` | `switch refresh function on or off` 
`app:load_more_enabled="true|false"` | `setLoadMoreEnabled(true|false)` | `switch load-more function on or off` 
`app:swipe_style="classic|above|blew|scale"` | `setSwipeStyle(STYLE.CLASSIC|STYLE.ABOVE|STYLE.BLEW|STYLE.SCALE)` | `config the style of refresh header or load-more footer` 
`app:refresh_trigger_offset` | `setRefreshTriggerOffset(int)` | `offset the you can swipe to tigger refresh, default value is header view height, this value must bigger than default value` 
`app:load_more_trigger_offset` | `setLoadMoreTriggerOffset(int)` | `offset the you can swipe to tigger load-more, default value is footer view height, this value must bigger than default value` 
`app:refresh_final_drag_offset` | `setRefreshFinalDragOffset(int)` | 3
`app:load_more_final_drag_offset` | `setLoadMoreFinalDragOffset(int)` | 3
`app:release_to_refreshing_scrolling_duration` | `setReleaseToRefreshingScrollingDuration(int)` | 3
`app:refresh_complete_delay_duration` | `setRefreshCompleteDelayDuration(int)` | 3
`app:refresh_complete_to_default_scrolling_duration` | `setRefreshCompleteToDefaultScrollingDuration(int)` | 3
`app:default_to_refreshing_scrolling_duration` | `setDefaultToRefreshingScrollingDuration(int)` | 3
`app:release_to_loading_more_scrolling_duration` | `setReleaseToLoadingMoreScrollingDuration(int)` | 3
`app:load_more_complete_delay_duration` | `setLoadMoreCompleteDelayDuration(int)` | 3
`app:load_more_complete_to_default_scrolling_duration` | `setLoadMoreCompleteToDefaultScrollingDuration(int)` | 3
`app:default_to_loading_more_scrolling_duration` | `setDefaultToLoadingMoreScrollingDuration(int)` | 3