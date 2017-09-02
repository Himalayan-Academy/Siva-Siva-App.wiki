You can find the latest version of the script [here](../blob/master/libraries/lib_MobileControls.livecodescript).

This stack has been moved from a frontscript to a library.

The suggestion is to split this into general and more specific libraires - for instance lib_MobileScroller and lib_MobileAdio etc ?

### USAGE:
### Setting Mobile Scrollers
Pass your functions or call commands in
1. lib_MobileControl


behavior_ViewSivaSivaScrolling
# @ David… need to clarify or refactor to one or the other?


For Fields or groups

* create vertical scroller on top of field

**set the mobile_VerticalScroller of fld "quote" to "scrolling gems field"

Or

set the mobile_VerticalScroller of grp "portal" to "portal scroller"
* delete named vertical scroller (often on closeStack)

** **scroller_Delete "scrolling gems field"**

automatically update the formatted rect of the scroller
** **scroller_SetFormattedRect**

You can find “set the mobile_VerticalScroller” on line 35 of the card script of stack Siva-Siva-App


## Handlers

- [G formatted_VerticalRect](../blob/master/libraries/lib_MobileControls.livecodescript#L27-L32)
- [G formatted_Rect](../blob/master/libraries/lib_MobileControls.livecodescript#L34-L41)
- [M scroller_SetFormattedRect](../blob/master/libraries/lib_MobileControls.livecodescript#L43-L58)
- [M scroller_SetRect](../blob/master/libraries/lib_MobileControls.livecodescript#L60-L69)
- [PM displayScroll](../blob/master/libraries/lib_MobileControls.livecodescript#L71-L78)
- [S mobile_VerticalScroller](../blob/master/libraries/lib_MobileControls.livecodescript#L106-L137)
- [G mobile_VerticalScroller](../blob/master/libraries/lib_MobileControls.livecodescript#L139-L144)
- [M scroller_Delete](../blob/master/libraries/lib_MobileControls.livecodescript#L146-L150)
- [M scroller_DeleteAll](../blob/master/libraries/lib_MobileControls.livecodescript#L152-L160)
- [M scroller_Create](../blob/master/libraries/lib_MobileControls.livecodescript#L162-L174)
- [M scroller_ShowVertical](../blob/master/libraries/lib_MobileControls.livecodescript#L176-L182)
- [M createScroller](../blob/master/libraries/lib_MobileControls.livecodescript#L189-L201)
- [M scrollerDidScroll](../blob/master/libraries/lib_MobileControls.livecodescript#L203-L207)
- [M CreateBrowser](../blob/master/libraries/lib_MobileControls.livecodescript#L212-L222)
- [M createMobileAudioPlayer](../blob/master/libraries/lib_MobileControls.livecodescript#L254-L273)
- [M playerPropertyAvailable](../blob/master/libraries/lib_MobileControls.livecodescript#L275-L280)
- [M setMobileAudioPlayer](../blob/master/libraries/lib_MobileControls.livecodescript#L282-L291)
- [M playerFinished](../blob/master/libraries/lib_MobileControls.livecodescript#L293-L296)
- [M showPlayer](../blob/master/libraries/lib_MobileControls.livecodescript#L302-L312)
- [M deleteMobileControl](../blob/master/libraries/lib_MobileControls.livecodescript#L316-L323)
- [M deleteAllMobileControls](../blob/master/libraries/lib_MobileControls.livecodescript#L325-L331)
- [M showBusyIndicator](../blob/master/libraries/lib_MobileControls.livecodescript#L334-L346)