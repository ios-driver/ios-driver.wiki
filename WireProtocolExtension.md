* /session/:sessionId/screensize

    GET
    Returns Dimension

* /session/:sessionId/ios-driver/configure/command/:command

    POST { 'nativeEvents': Boolean }

* /session/:sessionId/ios-driver/configure/command/:command

    GET
    Returns Dictionary<String, String>

* /session/:sessionId/element/:reference/tree

    GET
    Returns String (complex json object)

* /session/:sessionId/uiaTarget/:reference/dragfromtoforduration

    POST { 'fromX': Int, 'fromY': Int, 'toX': Int, 'toY': Int, 'duration': Number (seconds) }

* /session/:sessionId/uiaTarget/:reference/pinchclosefromtoforduration

    POST { 'fromX': Int, 'fromY': Int, 'toX': Int, 'toY': Int, 'duration': Number (seconds) }

* /session/:sessionId/uiaTarget/:reference/pinchopenfromtoforduration

    POST { 'fromX': Int, 'fromY': Int, 'toX': Int, 'toY': Int, 'duration': Number (seconds) }

* /session/:sessionId/uiaElement/:reference/touchAndHold

    POST { 'duration': Number (seconds) }



Deprecated
/session/:sessionId/element/:reference/rect
/session/:sessionId/uiaApplication/:reference/keyboard
/session/:sessionId/tap/:reference
/session/:sessionId/uiaElement/:reference/doubleTap
/session/:sessionId/uiaTarget/:reference/rect
/session/:sessionId/element/:reference/cancel
/session/:sessionId/element/:reference/default