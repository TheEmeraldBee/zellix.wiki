# What is a Plugin
In this situation plugin is a loose term. A plugin in zellix is a shell command that uses `zellij` to boot a pane, run a command, and then have a condition to exit back into helix.

# How do I write one?
Ok, lets take the [example](https://github.com/TheEmeraldBee/zellix/tree/master/example) in the main repository, and break it down. First, and most importantly, we have the `init.nu` file. This file must always exist within a zellix configuration. This file should be used to initialize any modules you want to. In this exmample, we are initializing a custom filepicker through `yazi`, and an ai pane through `aichat`.

## Starting a new Plugin
First, lets create a new folder somewhere, and put an `init.nu` file in it. The file should contain the following.
```nu
# The main function that will run apon starting zellix.
def main [] {
   # Add any temporary files here!
   print "Initializing Plugin!"
}
```
Just a quick reminder, you can't initialize any environment variables here, so opt to use files in the folder findable with the `$ZELLIX_TMP` environment variable.

## Creating a runnable script
Next, lets create a simple script that will print Hello Zellix, wait for input, then exit.
```nu
def main [] {
   print "Hello Zellix!"
   print "Push <Enter> To Exit"
   input
}
```

Next, we can run this using the following command. Ensure that zellij is running, and type `zellij run -c -f -- nu {filename}` and replace the filename with the file where the above function is stored. This should pop up a window, and when you press enter, the window should close automatically, and now you are done! You have written a simple plugin. All thats left is making it work with helix!

## Making it work with helix
First and foremost, make sure, when testing this you are running the `run.nu` script that comes with zellix.
Keep track of the folder where both your `init.nu` file is, and any files where your plugins are!

Next up, we need to add a button to helix. Open up your helix config, and add the following.
```toml
[keys.normal.space]
t = ":sh zellij run -c -f -- nu $ZELLIX_MOD/{filepath}.nu"
```
Replace `{filepath}` with the location of the module you want to run.
Next, run zellix with the following `nu run.nu {folder}`, replacing `{folder}` with the folder that contains your `init.nu` file and any modules you have written. Now press `space` and `t`, and you should see your plugin running! If you do, well done, you have created your first zellix plugin, now go mess around and make awesome things!