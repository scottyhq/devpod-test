# Try out devpod as a way to easily launch VMs on the cloud

https://devpod.sh

## Quickstart:

```
curl -L -o devpod "https://github.com/loft-sh/devpod/releases/latest/download/devpod-darwin-arm64" && sudo install -c -m 0755 devpod /usr/local/bin && rm -f devpod
```

```
devpod provider add docker
```

```
devpod up github.com/microsoft/vscode-remote-try-node --ide openvscode
```

## Azure

https://github.com/loft-sh/devpod-provider-azure

```
export AZURE_REGION=WestUS2
export AZURE_RESOURCE_GROUP="devpod"

az group create --name $AZURE_RESOURCE_GROUP --location $AZURE_REGION
```

```
devpod provider add azure
```

default VM = Standard_D11_v2
default disk = 40GB

tries basic IP, which apparently doesn exist in westus1
