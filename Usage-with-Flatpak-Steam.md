Protontricks can be used with the Flatpak version of Steam.

**NOTE:** Because the Flatpak version of Steam is sandboxed, some functionality may not be available. This includes some Winetricks verbs that require packages such as **cabextract**.

# Installation

Start by entering a new shell by running:

`flatpak run --command=bash com.valvesoftware.Steam`

While you're inside the shell, run the following commands to install Protontricks and Winetricks:

```
python3 -m pip install --user pipx
.local/share/python/bin/pipx install protontricks
curl https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks -o winetricks
chmod +x winetricks
```

Now, exit the shell to return to the normal environment:

```
exit
```

Finally, create an alias for the new Protontricks installation:

```
echo "alias protontricks-flat='flatpak run --env=WINETRICKS=$HOME/winetricks --env=STEAM_RUNTIME=0 --command=.local/bin/protontricks com.valvesoftware.Steam'" >> ~/.bashrc
```

**You will need to restart any terminal emulators you have open for the alias to take effect.**

# Usage

After you've finished the installation, you should be able to use Protontricks using the `protontricks-flat` alias. For example:

```
protontricks-flat -s deus ex
protontricks-flat --gui
```

# Upgrading

You can upgrade Protontricks and Winetricks by running the following commands:

```
flatpak run --command=bash com.valvesoftware.Steam

.local/share/python/bin/pipx upgrade protontricks
curl https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks -o winetricks

# Exit the shell after upgrading
exit
```