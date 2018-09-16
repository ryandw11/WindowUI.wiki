## API
This is the best way to make it:
```c#
WindowUI wui = new WindowUI(WindowImage w, WindowType a, List<string> s, string title, string errorMessage, bool exitButton, int id, ExitDefault operation);
```
The `s` variable is for the buttons. If it is a yes/no, the string at the index of 0 is the yes button and the string at the index of 1 is the no button. For ok, just the string at index 0 is used.  
The exit button `boolean` is used to describe if there is an exit button on the top right corner.  
The `id` is used to identify the menu within the event script. It is recommended that each dialog box have their own id. (Id is 0 by default).  
The `ExitDefault` describes what happens by default when a button is clicked. Nothing can happen or it will close the window.