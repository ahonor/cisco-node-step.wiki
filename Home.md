This Rundeck plugin example demonstrates how to use the CODE displayType rendering option to execute a batch of commands (in this case to a Cisco device).

Here is an example execution of the plugin in a "dry run" mode:

[[job-run.png]]

The plugin uses the `CODE` displayType to present a multi-line code editor so the job writer can declare multiple lines of IOS commands. 

Here is a YAML fragment from the plugin.yaml file to turn on this so called rendering option:

        - name: ios_script
          title: IOS Commands
          type: String
          required: true
          description: the IOS commands to execute
          renderingOptions:
            displayType: CODE

The screenshot below shows the code editor and some example IOS commands. 
Note how you can embed Rundeck context variables. In this case option variables are referenced but you can reference node and job variables, too.

[[job-def.png]]

Sometimes it's desirable to group plugin properties by concern. You can name the group using the `groupName` attribute.
In this example the SSH configuration
is grouped under the groupName, "SSH". Here are the SSH configuration properties:

        - name: ssh-key-storage-path
          title: SSH Keyfile
          type: String
          required: false
          description: "Storage path for ssh password."
          renderingOptions:
            groupName: SSH
            selectionAccessor: "STORAGE_PATH"
            valueConversion: "STORAGE_PATH_AUTOMATIC_READ"
            storage-path-root: "keys"
            instance-scope-node-attribute: "ssh-key-storage-path"
        - name: ssh-options
          title: SSH Options
          type: String
          required: false
          description: "Extra ssh options"
          default: "-tt -o StrictHostKeyChecking=no"
          renderingOptions:
            groupName: SSH

It's also interesting to note how the SSH key data can be accessed from the Keystore using the "STORAGE_PATH" slectionAccessor. The `valueConversion` attribute tells rundeck to give the plugin the key data.

[[plugin-config-props.png]]
