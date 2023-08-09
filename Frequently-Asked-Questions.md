## The App

### Q: The extension doesn't show up in the `Editor` menu.

A: Please make sure `Copilot` is turned on in `System Settings.app > Privacy & Security > Extensions > Xcode Source Editor Extension`.

### Q: The extension says it can't connect to the XPC service/helper or the XPC Service version loading never ends.

A: If you have just updated the app from an old version, make sure you have restarted the XPC Service.

Please make sure you have set up Launch Agents, try running `launchctl list | grep com.intii` from the terminal, and see if `com.intii.CopilotForXcode.ExtensionService` exists. If not, check `~/Library/LaunchAgents` to see if `com.intii.CopilotForXcode.ExtensionService.plist` exists and the program path matches the location of the app. If they don't, and the button in the app fails to create them, please try to do it by hand.

This is an example of the .plist file. Please note that the application path may need to be adjusted based on your installation location.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.intii.CopilotForXcode.ExtensionService</string>
    <key>Program</key>
    <string>/Applications/Copilot for Xcode.app/Contents/Applications/CopilotForXcodeExtensionService.app/Contents/MacOS/CopilotForXcodeExtensionService</string>
    <key>MachServices</key>
    <dict>
        <key>com.intii.CopilotForXcode.ExtensionService</key>
        <true/>
    </dict>
    <key>AssociatedBundleIdentifiers</key>
    <array>
        <string>com.intii.CopilotForXcode</string>
        <string>com.intii.CopilotForXcode.ExtensionService</string>
    </array>
</dict>
</plist>
```

After creating the file, set the proper permissions: `chmod 755 ~/Library/LaunchAgents/com.intii.CopilotForXcode.ExtensionService.plist`.

If you are installing multiple versions of the extension on your machine, it's also possible that Xcode is using the older version of the extension.

### Q: The extension complains that it has no access to the Accessibility API

A: Please check if the [Accessibility API permission](https://github.com/intitni/CopilotForXcode#granting-permissions-to-the-app) is set up correctly.

### Q: I turned on real-time suggestions, but nothing happened

A: Try typing something in the editor and wait for a little while, if you see an animation from the real-time suggestion indicator or the floating widget, that means the real-time suggestion is correctly triggered. 

### Q: I quit the helper app accidentally, how do I restart it?

A: Every time you run a command, open Xcode, open Copilot for Xcode.app, the helper app will be launched.

### Q: How do I remove commands from the KeyBinding settings page if they are no longer available?

A: The key binding configuration is stored at `~/Library/Developer/Xcode/UserData/KeyBindings`. You can open the configuration file in any text editor and remove any item whose `CommandID` contains `com.intii.CopilotForXcode.EditorExtension`.

### Q: The widget says it can't run a command.

A: Some commands require to click on the Xcode menu bar > Editor > Copilot > Command. The app uses the Accessibility API to perform the click. However, in this case, the app may fail to find the menu item.

Please ensure that you have enabled the Source Editor Extension in the System Settings app to avoid this issue.

### Q: The Copilot menu grays out after updating Copilot for Xcode. Or the keybindings stop working.

A: If it only happens after updating Copilot for Xcode, It's an expected behavior, please restart Xcode to to let it reload the extension to finish the update. If it happens in other cases, please open an issue to let me know.

### Q: I clicked the accept button but nothing happens.

A: 1. Make sure you have setup the Xcode source editor extension, as described in README.md.
2. Make sure there is only one Copilot for Xcode.app exists. Xcode is quite stupid in recognizing the correct extension.
3. Make sure the `Copilot` menu is available under Xcode menu - Editor. If it's not there, restart Xcode.
4. If it's not fixed, you can try turning on Always accept suggestions with Accessibility API in advanced settings if you are sure that the app is correctly setup.

## GitHub Copilot

### Q: Host app shows `Server unavailable, please make sure you have installed Node`, or GitHub Copilot not working.

A: Please ensure that the Path to Node correctly points to a valid Node executable. Avoid using `~` in place of `/Users/username`

If you are using Node version `v16` or anything lower, consider updating to a newer version of Node.

If you're using `nodenv`, use the path that points to a specific version of Node, such as `/Users/username/.nodenv/versions/19.8.1/bin/node`.

You can also try setting "run node with" to other options.

**After making changes, be sure to restart both the host app and the helper app.**

If none of the above is working for you, you can observe the logs posted by the language server using the Console.app. 
- Set up the filter to the `process:CopilotForXcodeExtensionService subsystem:com.chimehq.JSONRPC` to show only the logs from the language server. See if there is anything you can do. 
- Set up the filter to `process:CopilotForXcodeExtensionService subsystem:com.intii.CopilotForXcode` to show only logs from the helper app.

You can turn on verbose log and see if anything useful is printing on the console.

### Q: Host app shows `timeout` when signing in to GitHub Copilot.

A: The language server seems to be not working correctly. You can observe the logs posted by the language server using the Console.app. Set up the filter to the process `CopilotForXcodeExtensionService` and subsystem `com.chimehq.JSONRPC` to show only the logs from the language server. See if there is anything you can do.

Also, make sure you are not doing any thing in you hosts file about GitHub.

### Q: I have signed in to my GitHub account, but the app doesn't generate any suggestions.

A: Please make sure the GitHub Copilot status is `OK`. If it's not, it's likely that your GitHub Copilot subscription is not valid. 

If you are new to GitHub Copilot, it's recommended to visit its official website to learn about its behavior.

### Q: The GitHub Copilot status is `Not Authorized`, or anything not `OK`.

A: Please make sure your GitHub Copilot subscription is valid. 

### Q: The widget presents a `LanguageServerError` that has no enough information about what the cause is.

A: The error is posted by the GitHub Copilot language server. Most of the time you can just ignore it. If the error persists, please try:
1. Check you GitHub Copilot settings in the host app, make sure the status is OK.
2. You can observe the logs posted by the language server using the Console.app. Set up the filter to the process `CopilotForXcodeExtensionService`. See if there is anything you can do.

### Q: Can I use the GitHub Copilot Chat

A: No, they don't have any public API for it yet.

## Codeium

### Q: Codeium not generating suggestion.

A: You can turn on the verbose log toggle from the Codeium service settings to view the activity in the Console.app. To see the logs specifically from the Codeium language server, use the filter Codeium. If you see errors like "invalid Metadata.IdeVersion", please make sure you have setup the active Xcode with `sudo xcode-select -s <path/to/>Xcode.app`. (Because we are getting the version number from `/usr/bin/xcodebuild -version`, if you have a better solution, please let me know.)

### Q: Can I use the Codeium Chat

A: No, they don't have any public API for it yet.

## Chat

### Q: When I tried to use gpt-4 models, I got message "The model: gpt-4-xx does not exist".

A: To access GPT-4 models, you must join the waitlist and await approval from OpenAI, even if you've subscribed to ChatGPT Plus. The available models in the app are based on OpenAI's documentation, but not all GPT-4 models are currently available to the public.

## Others

### Q: Will it work in future Xcode updates?

A: I don't know. This extension uses many tricks to do its job, and these tricks can break in the future. 
