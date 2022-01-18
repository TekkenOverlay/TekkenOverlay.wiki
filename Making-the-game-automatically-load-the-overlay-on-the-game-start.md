This is a different method to start the overlay: with this one you don't have to manually start the injector every time you start the game and you don't have a whole additional process and window running. It should also help people for whom the default injection method doesn't work.

This one requires you to edit the Tekken executable and make the Overlay a dependency of Tekken, so Tekken will automatically load the Overlay as its dependency each time you run it. You will need to repeat this process once every time game's executable is updated: not every game patch, but almost every.

[Download Explorer Suite](https://ntcore.com/?page_id=388#:~:text=CFF%20Explorer%20was%20designed%20to,environment%20and%20a%20switchable%20interface.).

Install it.

Copy the contents of the Tekken Overlay folder into the folder where `TekkenGame-Win64-Shipping.exe` is located: `...\steamapps\common\TEKKEN 7\TekkenGame\Binaries\Win64`. You can quickly find out this folder if you open Tekken, open Task Manager, find the `TekkenGame-Win64-Shipping.exe` in the `Details` tab, RMB on it and choose the `Open File Location` menu. In the end it should look like this:
![](https://i.imgur.com/45mbBsw.png)

Make a backup of your `TekkenGame-Win64-Shipping.exe` in case something goes wrong and you need to recover the original.

Open the Explorer Suite. Its alternative name is CFF Explorer. Open the `TekkenGame-Win64-Shipping.exe` file in CFF Explorer:

![](https://i.imgur.com/j6dSRqQ.png)

Go to `Import Adder` tab, press on the `Add` button and choose the `tekken-overlay.dll` file:

![](https://i.imgur.com/wpTHiGT.png)

Select DllMain in the `Exported Functions` list and press on the `Import by Ordinal` button:

![](https://i.imgur.com/B7inI3E.png)

Press on the `Rebuild Import Table` button:

![](https://i.imgur.com/rWSJd7D.png)

Open `File` menu and choose `Save` menu:

![](https://i.imgur.com/iKYj23i.png)

Press `Yes` button to confirm overwriting the file:

![](https://i.imgur.com/4wTYQIx.png)

Now Tekken will automatically run the Overlay each time you run the game.

[Video demonstration](https://user-images.githubusercontent.com/16989713/149828698-80798c28-be55-4e31-87be-fa57b1256ff7.mp4) of the process in case anyone is having issues following instructions in text with images.