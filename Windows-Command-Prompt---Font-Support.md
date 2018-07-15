The default font of Windows Command Prompt does not have some unicode characters unlike Linux and OSX.
If you run with the default font `Consolas`, you will get a result like this:

![Image-1](https://raw.githubusercontent.com/gurayyarar/smterminal/master/documentation/for-windows/1.jpg)

Please follow these instructions;

## 1) Install Iosevka Font
* Download [Iosevka font (01-iosevka-1.13.2.zip)](https://github.com/be5invis/Iosevka/releases/download/v1.13.2/01-iosevka-1.13.2.zip)
* Double click the `ttf\iosevka-regular.ttf` and click the **Install**

![Image-2](https://raw.githubusercontent.com/gurayyarar/smterminal/master/documentation/for-windows/2.jpg)

## 2) Add Iosevka to Command Prompt
* Open **Regedit** (`Win+R` type `regedit`)
* Open `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Console\TrueTypeFont`
* Add a new `String value` named zeros (if there is already **00**, new one should be **000**), and data `Iosevka`:

![Image-3](https://raw.githubusercontent.com/gurayyarar/smterminal/master/documentation/for-windows/3.jpg)

## 3) Change Command Prompt Font
* Right click to Command Prompt's bar, go to **Properties**
* Select font as **Iosevka** then click **OK** button.

![Image-4](https://raw.githubusercontent.com/gurayyarar/smterminal/master/documentation/for-windows/4.jpg)

## The Result
![Image-5](https://raw.githubusercontent.com/gurayyarar/smterminal/master/documentation/for-windows/5.jpg)