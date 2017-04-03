# Appmenu with Firefox
To make appmenu work with Firefox (patched with Ubuntu patches) you should run it with UBUNTU_MENUPROXY=0 env variable.

    UBUNTU_MENUPROXY=0 firefox

You can modify .desktop files or create copy in your ~/.local/share/applications/

-----------------
# Changing the color of AppMenu text
If you want to change the colour of the menu text in XFCE/Mate, you can edit or create ~/.config/gtk-3.0/gtk.css
adding the following to the end of the file : 

```
.-vala-panel-appmenu-private * {
    color:black;
}
```

------------------

# Compton & Compiz tips
If you're using a compositor like compton, and are getting artifacts, double shadow, or bluring over, around or outside of the menu, you can edit or create ~/.config/gtk-3.0/gtk.css
adding the following to the end of the file : 
```
.-vala-panel-appmenu-private * {
    box-shadow:none;
}
```