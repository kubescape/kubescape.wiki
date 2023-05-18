## Prerequisite

1. Setup [Golang compiling environment](https://go.dev/doc/install) (Golang ≥ 1.19)
2. Setup [Git](https://git-scm.com/downloads)
3. Clone this repository

```bash
git clone https://github.com/kubescape/kubescape
cd kubescape
```

## Build on Windows

### Minimum build

1. Install MSYS2 _(needed only for the first time)_

    ```
    build.bat install
    ```

2. Build kubescape

    ```
    go build -tags=static .
    ```

### With git enabled

> **Note**  
> For performance reasons it's better to build with this dependency when **scanning git repos**.

1. Install MSYS2 & build libgit _(needed only for the first time)_
    > **Note**  
    > You can install MSYS2 separately by running `build.bat install` and build libgit2 separately by running `build.bat build`

    ```
    build.bat all
    ```


2. Build kubescape

    ```
    make build
    ```

## Build on Linux/MacOS

### Minimum build

1. Build kubescape

    ```
    go build -tags=static .
    ```

### With git enabled

1. Install libgit2 dependency _(needed only for the first time)_
    > **Note**  
    > 1. For performance reasons it's better to build with this dependency when **scanning git repos**.
    > 2. `cmake` and `pkg-config` is required to build libgit2. You can install it by running `sudo apt-get install cmake pkg-config` (Linux) or `brew install cmake pkg-config` (macOS).

    ```
    make libgit2
    ```

2. Build kubescape

    ```
    make build
    ```

3. Test

    ```
    make test
    ```

## After building

Now the kubescape binary should be available in your current directory and you can interact with it using `./kubescape`.

You can set up [minikube](https://minikube.sigs.k8s.io/docs/start/) locally to test Kubernetes cluster scanning. Check [here](https://github.com/kubescape/kubescape/blob/master/docs/getting-started.md#usage) for usages of kubescape.

## Build Kubescape in a pre-configured playground

We have created a [Killercoda scenario](https://killercoda.com/suhas-gumma/scenario/kubescape-build-for-development) that you can use to experiment building Kubescape from source.

When you start the scenario, a script will clone the Kubescape repository and [execute a Linux build steps](#build-on-linuxmacos).  The entire process executes multiple commands in order: it takes around 5-6 minutes to complete.

How to use the build playground:

* Apply changes you wish to make to the Kubescape source code. 
* [Perform a Linux build](#build-on-linuxmacos)
* Now, you can use Kubescape like normal, but instead of using `kubescape`, use `./kubescape`.

## VS Code configuration samples

You can use the sample files below to setup your VS Code environment for building and debugging purposes.

`.vscode/settings.json`:

```json5
// .vscode/settings.json
{
    "go.testTags": "static",
    "go.buildTags": "static",
    "go.toolsEnvVars": {
        "CGO_ENABLED": "1"
    }
}
```

`.vscode/launch.json`:

```json5
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch Package",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${workspaceFolder}/main.go",
            "args": [
                "scan",
                "--logger",
                "debug"
            ],
            "buildFlags": "-tags=static"
        }
    ]
}
```
