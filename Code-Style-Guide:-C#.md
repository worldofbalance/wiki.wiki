For C# code we will be following Microsofts official style guide which can be found at

https://msdn.microsoft.com/en-us/library/ff926074.aspx

## Indentation settings
* Indent using 4 spaces, convert all tabs to spaces.

## Editor configuration: MonoDevelop

This is what your configuration should look like if you're using MonoDevelop
On Mac, MonoDevelop-Unity > Preferences. Or type `'command'+','`

![MonoDevelop indentation configuration](http://i.imgur.com/QZ2coLo.png)

To visualize line endings and whitespace - enable the following settings

![White space settings Monodevelop](http://i.imgur.com/zQuhB8x.png)


## Editor configuration: Visual Studio

Need some screenshots here.

## Editor configuration: Sublime Text

Goto **Preferences** > **Settings - User** , Sublime will open Preferences.sublime-settings which will most likely contain:

    {
    	"ignored_packages":
    	[
    		"Vintage"
    	]
    }

Add a comma (,) following the closing square bracket (]), then add:

    "tab_size": 4,
    "translate_tabs_to_spaces": true

Preferences.sublime-settings should now look like:

    {
    	"ignored_packages":
    	[
    		"Vintage"
    	],    

    	    // The number of spaces a tab is considered equal to
        "tab_size": 4,    

        // Set to true to insert spaces when tab is pressed
        "translate_tabs_to_spaces": true
    }

**Preferences** > **Settings - Default** contains various options for indentation, copy and paste over any changes you want to make.

Follow this [wiki guide](http://wiki.unity3d.com/index.php/Using_Sublime_Text_as_a_script_editor) from Unity3D's wiki if you'd like to add Unity specific Syntax Highlighting and Autocomplete to Sublime Text