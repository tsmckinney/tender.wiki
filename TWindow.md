# TWindow
This is how Tender controls the game window.

## `function TWindow:new(name)`
Sets up the window. By default, the window name is "Tender_App," but you can change it to something else using the `name` variable. It sets the window size to about half of your desktop's dimensions.

## `function TWindow:setMode(w,h,s)`
Changes the window mode. Updates the mode if the window is open, but otherwise reopens the window and sets the mode.

## `function TWindow:setTitle(t)`
Sets the name of the window.

## `function TWindow:close()`
Closes the window until you set the window mode again.