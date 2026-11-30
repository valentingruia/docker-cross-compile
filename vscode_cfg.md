
# Attach to a running container to the vscode
Return to [main page](README.md).<br>
The exemple is using **dev-cortex-111721** development container.

## Configure form interface
1. Open Command Palette (Ctrl+Shift+P)
2. Select **Dev Containers: Open Attached Containers Config**
3. Choose the container configuration **dev-cortex-111721**
4. Edit the config file, add remoteuser etc. The file is already build, view the following note.
``` json
{
	"remoteUser": "valentin",
	"workspaceFolder": "/work"
}
```

> [!NOTE]
> The json is created when a docker container is build, using the 'build_vscode_cfg.sh' scripting file.
> The _Dev Containers_ plugin stores the config file at this location. The config *.json file has the same name as the docker container:<br>
> `~/.config/Code/User/globalStorage/ms-vscode-remote.remote-containers/imageConfigs/dev-cortex-111721.json`
> The helper script is creating this file. Boths parameters are mandatory.<br>
> `build_vscode_cfg.sh [CONTAINER_NAME] [REMOTE_USER]`

