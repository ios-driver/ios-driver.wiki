#### /session/:sessionId/screensize

    GET
    Returns Dimension

#### /session/:sessionId/ios-driver/configure/command/:command

    POST { 'nativeEvents': Boolean }

#### /session/:sessionId/ios-driver/configure/command/:command

    GET
    Returns Dictionary<String, String>

#### /session/:sessionId/element/:reference/tree

    GET
    Returns String (complex json object)

#### /session/:sessionId/uiaTarget/:reference/dragfromtoforduration

    POST { 'fromX': Int, 'fromY': Int, 'toX': Int, 'toY': Int, 'duration': Number (seconds) }

#### /session/:sessionId/uiaTarget/:reference/pinchclosefromtoforduration

    POST { 'fromX': Int, 'fromY': Int, 'toX': Int, 'toY': Int, 'duration': Number (seconds) }

#### /session/:sessionId/uiaTarget/:reference/pinchopenfromtoforduration

    POST { 'fromX': Int, 'fromY': Int, 'toX': Int, 'toY': Int, 'duration': Number (seconds) }

#### /session/:sessionId/uiaElement/:reference/touchAndHold

    POST { 'duration': Number (seconds) }

#### /session/:sessionId/uiaElement/:reference/twoFingerTap

    POST

#### /session/:sessionId/uiaElement/:reference/flickInsideWithOption

    POST { 'xstart': Integer, 'ystart': Integer, 'xend': Integer, 'yend': Integer, 'touchCount': Integer }

#### /session/:sessionId/uiaElement/:reference/scroll

    POST { 'direction':<optional> Enum(up,down,left,right) , 'name': <optional> String ElementWithName, 'predicateString': <optional> String ScrollToElementWithPredicate  }

#### /session/:sessionId/uiaElement/:reference/getWheelValue

    GET
    Returns String

#### /session/:sessionId/uiaElement/:reference/value

    POST {  'value': String }

### Deprecated
* /session/:sessionId/element/:reference/rect
* /session/:sessionId/uiaApplication/:reference/keyboard
* /session/:sessionId/tap/:reference
* /session/:sessionId/uiaElement/:reference/doubleTap
* /session/:sessionId/uiaTarget/:reference/rect
* /session/:sessionId/element/:reference/cancel
* /session/:sessionId/element/:reference/default
* /session/:sessionId/uiaElement/:reference/getGroups
* /session/:sessionId/uiaElement/:reference/getCells
* /session/:sessionId/uiaElement/:reference/getVisibleCells
* /session/:sessionId/uiaElement/:reference/getWheels
* /session/:sessionId/uiaElement/:reference/setSwitchValue