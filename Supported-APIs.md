## API Supported
Below is the table to match with [selenium json wire protocol](https://github.com/SeleniumHQ/selenium/wiki/JsonWireProtocol#command-summary).
Because YWinAppDriver is for desktop application other than browser, `no` below means it's not supported.
`maybe` means it's possible to support it, but I didn't see any value to support it. 

| Dev Status | HTTP Method |	Path	| Summary
|---|---|---|---|
| completed |GET	|/status    |	Query the server's current status.
| completed |POST   |/session   |	Create a new session.
| completed |GET    |/sessions  |	Returns a list of the currently active sessions.
| completed |GET	|/session/:sessionId	|   Retrieve the capabilities of the specified session.
| completed |DELETE |/session/:sessionId	|Delete the session.
|completed  |POST   |	/session/:sessionId/timeouts	|Configure the amount of time that a particular type of operation can execute for before they are aborted and a
| no|POST  |	/session/:sessionId/timeouts/async_script	|Set the amount of time, in milliseconds, that asynchronous scripts executed by /session/:sessionId/execute_async are permitted to run before they are aborted and a
|completed  |POST	|/session/:sessionId/timeouts/implicit_wait	|Set the amount of time the driver should wait when searching for elements.
|completed  |GET	|/session/:sessionId/window_handle	|Retrieve the current window handle.
| completed|GET|	/session/:sessionId/window_handles|	Retrieve the list of all window handles available to the session.
|no|GET    |	/session/:sessionId/url|	Retrieve the URL of the current page.
|no |POST|	/session/:sessionId/url	|Navigate to a new URL.
|maybe  |POST	|/session/:sessionId/forward |	Navigate forwards in the browser history, if possible.
|maybe|POST	|/session/:sessionId/back	|Navigate backwards in the browser history, if possible.
|maybe|POST	|/session/:sessionId/refresh	|Refresh the current page.
|maybe|POST	|/session/:sessionId/execute	|Inject a snippet of JavaScript into the page for execution in the context of the currently selected frame.
|maybe|POST|	/session/:sessionId/execute_async	|Inject a snippet of JavaScript into the page for execution in the context of the currently selected frame.
|complete|GET|	/session/:sessionId/screenshot	|Take a screenshot of the current page
|complete|GET|	/session/:sessionId/element/:elementId/screenshot	|Take a screenshot of the element
|no|GET|	/session/:sessionId/ime/available_engines	|List all available engines on the machine.
|no|GET|	/session/:sessionId/ime/active_engine	|Get the name of the active IME engine.
|no|GET|	/session/:sessionId/ime/activated	|Indicates whether IME input is active at the moment (not if it's available.
|no|POST|	/session/:sessionId/ime/deactivate	|De-activates the currently-active IME engine.
|no|POST|	/session/:sessionId/ime/activate	|Make an engines that is available (appears on the listreturned by getAvailableEngines) active.
|no|POST|	/session/:sessionId/frame	|Change focus to another frame on the page.
|no|POST|	/session/:sessionId/frame/parent	|Change focus to the parent context.
|completed|POST|	/session/:sessionId/window	|Change focus to another window.
|completed|DELETE|	/session/:sessionId/window	|Close the current window.
|completed|POST|	/session/:sessionId/window/:windowHandle/size	|Change the size of the specified window.
|completed|GET|	/session/:sessionId/window/:windowHandle/size	|Get the size of the specified window.
|completed|POST|	/session/:sessionId/window/:windowHandle/position	|Change the position of the specified window.
|completed|GET|	/session/:sessionId/window/:windowHandle/position	|Get the position of the specified window.
|completed|POST|	/session/:sessionId/window/:windowHandle/maximize	|Maximize the specified window if not already maximized.
|no|GET|	/session/:sessionId/cookie	|Retrieve all cookies visible to the current page.
|no|POST|	/session/:sessionId/cookie	|Set a cookie.
|no|DELETE|	/session/:sessionId/cookie	|Delete all cookies visible to the current page.
|no|DELETE|	/session/:sessionId/cookie/:name	|Delete the cookie with the given name.
|completed|GET|	/session/:sessionId/source	|Get the current page source.
|completed|GET|	/session/:sessionId/title	|Get the current page title.
|completed|POST|	/session/:sessionId/element	|Search for an element on the page, starting from the document root.
|completed|POST|	/session/:sessionId/elements	|Search for multiple elements on the page, starting from the document root.
|completed|POST|	/session/:sessionId/element/active	|Get the element on the page that currently has focus.
|completed|GET|	/session/:sessionId/element/:id	|Describe the identified element.
|completed|POST|	/session/:sessionId/element/:id/element	|Search for an element on the page, starting from the identified element.
|completed|POST|	/session/:sessionId/element/:id/elements	|Search for multiple elements on the page, starting from the identified element.
|completed|POST|	/session/:sessionId/element/:id/click	|Click on an element.
|no|POST|	/session/:sessionId/element/:id/submit	|Submit a FORM element.
|completed|GET|	/session/:sessionId/element/:id/text	|Returns the visible text for the element.
|completed|POST|	/session/:sessionId/element/:id/value	|Send a sequence of key strokes to an element.
|completed|POST|	/session/:sessionId/keys	|Send a sequence of key strokes to the active element.
|complented|GET|	/session/:sessionId/element/:id/name	|Query for an element's tag name.
|completed|POST|	/session/:sessionId/element/:id/clear	|Clear a TEXTAREA or text INPUT element's value.
|completed|GET|	/session/:sessionId/element/:id/selected	|Determine if an OPTION element, or an INPUT element of type checkbox or radiobutton is currently selected.
|completed|GET|	/session/:sessionId/element/:id/enabled	|Determine if an element is currently enabled.
|completed|GET|	/session/:sessionId/element/:id/attribute/:name	|Get the value of an element's attribute.
|completed|GET|	/session/:sessionId/element/:id/equals/:other	|Test if two element IDs refer to the same DOM element.
|completed|GET|	/session/:sessionId/element/:id/displayed	|Determine if an element is currently displayed.
|completed|GET|	/session/:sessionId/element/:id/location	|Determine an element's location on the page.
|maybe|GET|	/session/:sessionId/element/:id/location_in_view	|Determine an element's location on the screen once it has been scrolled into view.
|completed|GET|	/session/:sessionId/element/:id/size	|Determine an element's size in pixels.
|no|GET|	/session/:sessionId/element/:id/css/:propertyName	|Query the value of an element's computed CSS property.
|no|GET|	/session/:sessionId/orientation	|Get the current browser orientation.
|no|POST|	/session/:sessionId/orientation	|Set the browser orientation.
|no|GET|	/session/:sessionId/alert_text	|Gets the text of the currently displayed JavaScript alert(), confirm(), or prompt() dialog.
|no|POST|	/session/:sessionId/alert_text	|Sends keystrokes to a JavaScript prompt() dialog.
|no|POST|	/session/:sessionId/accept_alert	|Accepts the currently displayed alert dialog.
|no|POST|	/session/:sessionId/dismiss_alert	|Dismisses the currently displayed alert dialog.
|completed|POST|	/session/:sessionId/moveto	|Move the mouse by an offset of the specificed element.
|completed|POST|	/session/:sessionId/click	|Click any mouse button (at the coordinates set by the last moveto command).
|completed|POST|	/session/:sessionId/buttondown	|Click and hold the left mouse button (at the coordinates set by the last moveto command).
|completed|POST|	/session/:sessionId/buttonup	|Releases the mouse button previously held (where the mouse is currently at).
|completed|POST|	/session/:sessionId/doubleclick	|Double-clicks at the current mouse coordinates (set by moveto).
|completed|POST|	/session/:sessionId/touch/click	|Single tap on the touch enabled device.
|completed|POST|	/session/:sessionId/touch/down	|Finger down on the screen.
|completed|POST|	/session/:sessionId/touch/up	|Finger up on the screen.
|completed|POST|	session/:sessionId/touch/move	|Finger move on the screen.
|in progress|POST|	session/:sessionId/touch/scroll	|Scroll on the touch screen using finger based motion events.
|in progress|POST|	session/:sessionId/touch/scroll	|Scroll on the touch screen using finger based motion events.
|completed|POST|	session/:sessionId/touch/doubleclick	|Double tap on the touch screen using finger motion events.
|completed|POST|	session/:sessionId/touch/longclick	|Long press on the touch screen using finger motion events.
|in progress|POST|	session/:sessionId/touch/flick	|Flick on the touch screen using finger motion events.
|in progress|POST|	session/:sessionId/touch/flick	|Flick on the touch screen using finger motion events.
|no|GET	|/session/:sessionId/location	|Get the current geo location.
|no|POST|	/session/:sessionId/location	|Set the current geo location.
|no|GET|	/session/:sessionId/local_storage	|Get all keys of the storage.
|no|POST|	/session/:sessionId/local_storage	|Set the storage item for the given key.
|no|DELETE|	/session/:sessionId/local_storage	|Clear the storage.
|no|GET|	/session/:sessionId/local_storage/key/:key	|Get the storage item for the given key.
|no|DELETE|	/session/:sessionId/local_storage/key/:key	|Remove the storage item for the given key.
|no|GET|	/session/:sessionId/local_storage/size	|Get the number of items in the storage.
|no|GET|	/session/:sessionId/session_storage	|Get all keys of the storage.
|no|POST|	/session/:sessionId/session_storage	|Set the storage item for the given key.
|no|DELETE|	/session/:sessionId/session_storage	|Clear the storage.
|no|GET|	/session/:sessionId/session_storage/key/:key	|Get the storage item for the given key.
|no|DELETE|	/session/:sessionId/session_storage/key/:key	|Remove the storage item for the given key.
|no|GET|	/session/:sessionId/session_storage/size	|Get the number of items in the storage.
|no|POST|	/session/:sessionId/log	|Get the log for a given log type.
|no|GET|	/session/:sessionId/log/types	|Get available log types.
|no|GET|	/session/:sessionId/application_cache/status	|Get the status of the html5 application cache.