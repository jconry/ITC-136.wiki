**Creating Desktop Icons in Ubuntu**

* In terminal type these 2 commands:

_cd Desktop_
_vim Stats.desktop_

* Then type _i_ for insert

* Then:

_[Desktop Entry]_
_Version=0.1_
_Name=Stats_
_Comment=Hello ITC 136_
_Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"_
_Icon=/home/jennifer/Desktop/open_source.png_
_Terminal=false_
_Type=Application_
_Categories=Utility;Application;_

* Then:

_Esc : wq_ (this will save the above script)

* Save an image from Ubuntu via Firefox to your desktop
Go back to above script and update the image file to the name you named your photo
Right click on properties on the terminal icon (not sure if this is correct??) and check the box at the end (this may be an unnecessary step??)

* Then:

_chmod +x stats.desktop_

* Then:

Go to your github and clone your git repository then paste it

* Then:

_cd ITC-136_

* Then:

_sudo cp stats.sh /usr/local/bin/stats_

(if above command doesn’t work try the below command)

_sudo chmod +x /usr/local/bin/stats_

* Then:

Add Stats file and Desktop Icon from Ubuntu to your GitHub (open GitHub in Firefox in Ubuntu, then upload files by dragging and dropping those 2 files in. You can also do git push, etc, but I don’t remember how to do that.)


* The stats.desktop file must be placed in /usr/local/bin/stats and be executable.
* The redrose.jpeg file must be placed in /home/jencon/Desktop/redrose.jpeg and doesn't need to be executable.

[stats.desktop](https://github.com/jconry/ITC-136/blob/master/stats.desktop)
[redrose.jpg](https://github.com/jconry/ITC-136/blob/master/redrose.jpeg)
[stats.sh](https://github.com/jconry/ITC-136/blob/master/stats.sh)