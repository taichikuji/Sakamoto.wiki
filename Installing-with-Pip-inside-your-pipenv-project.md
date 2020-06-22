If I'm not wrong, you can indeed install pip inside your virtual env, but it's usually pointless since you can do it directly with pipenv anyways. 

You have two options;
- Installing it directly using pip outside of pipenv, which defeats the point of having pipenv to begin with.
- Installing it using pipenv directly.

If you want to do the first option, it's simply;

```py
pip install -U git+https://github.com/Rapptz/discord-ext-menus
```

If you want to do it using pipenv ( which installs everything inside the same project file and makes things cleaner ), you go to your project's directory and then execute this;
```py
pipenv install git+https://github.com/Rapptz/discord-ext-menus@master#discord-ext-menus
```