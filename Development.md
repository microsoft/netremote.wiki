<!-- Allow inline html for use of <kbd> tag -->
<!-- markdownlint-disable MD033 -->

# NetRemote Development

The project is structured to allow primary development on multiple platforms/OSes. Hence, [CMake](https://cmake.org/) is used as the build system generator. The source tree is organized into OS-dependent and OS-independent sub-trees. See the [project structure and composition](#project-structure-and-composition) section below for complete details.

Project dependencies are managed by [vcpkg](https://vcpkg.io/) using manifest mode and listed in the project vcpkg manifest file [vcpkg.json](https://github.com/microsoft/netremote/blob/develop/vcpkg.json). All dependencies must be resolved using vcpkg such that the project can be (easily) used in the Windows build system.

## Project Structure and Composition

To support maximal testability and code re-use across all supported platforms, each major software component is divided into two (2) main parts, the _core_, os independent/common part, and the _detail_, os dependent/specific part. The core part includes the interface, logic, and flow-control and must not be aware of any operating system or platform specific dependencies. The detail part includes the implementation details which are necessarily aware of and make use of operating system or platform specific dependencies.

From a code composition point of view, OS-independent parts are collected into static libraries. OS-dependent parts are collected into final link-targets such as binaries (`.exe`) and shared object libraries (`.so`, `.dll`) and link to the OS-independent static libraries. In this way, code duplication is kept to a bare minimum. To achive this, all OS-independent code should be placed in the [`src/common`](https://github.com/microsoft/netremote/tree/develop/src/common) project tree, and all OS-dependent code should be placed in a separate project tree under `src` with the corresponding OS name, for example, [`src/linux`](https://github.com/microsoft/netremote/tree/develop/src/linux) and [`src/windows`](https://github.com/microsoft/netremote/tree/develop/src/windows).

The below diagram shows an example of the `netremote-server` component composition:

![NetRemote Component Composition](./images/NetRemote-Component-Composition.png)

A CMake target naming convention for major components is used where the OS-independent static library is named with the component name, and the corresponding OS-dependent targets are named with the component name suffixed with the OS name, separated by a dash. Eg.

```bash
CMake OS-indepdendent static library target name = <component-name>
CMake OS-dependent binary/shared library target name = <component-name>-<os-name>
```

For example, for the component that produces the gRPC server executable, the following CMake targets are defined:

| Target Name              | Target Type       | Source Location                                                                                                                               |
| :----------------------- | :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| netremote-server         | static library    | [src/common/server](https://github.com/microsoft/netremote/blob/c5e565b52e1195854c6edfe1222bc9769d147bbb/src/common/server/CMakeLists.txt#L2) |
| netremote-server-linux   | executable        | [src/common/linux](https://github.com/microsoft/netremote/blob/c5e565b52e1195854c6edfe1222bc9769d147bbb/src/linux/server/CMakeLists.txt#L2)   |
| netremote-server-windows | executable        | [src/windows/server](https://github.com/microsoft/netremote/blob/develop/src/windows/server/CMakeLists.txt#L2)                                |

CMake's [`OUTPUT_NAME`](https://cmake.org/cmake/help/latest/prop_tgt/OUTPUT_NAME.html) function is used to remove the OS-suffix from the final produced artifact name. So in the example above, the executable binary produced by the `netremote-server-linux` CMake target is `netremote-server` instead of `netremote-server-linux`.

## Project Tree Structure

### `root`

| Directory                                                        | Purpose              | Contents                                               |
| :--------------------------------------------------------------- | :--------------------| :----------------------------------------------------- |
| .devcontainer                                                    | Build Infrastructure | Development container collateral                       |
| .docker                                                          | Build Infrastructure | Docker-based development resources                     |
| .github                                                          | Build Infrastructure | GitHub resources (actions, templates, workflows)       |
| cmake                                                            | Build Infrastructure | Custom CMake build scripts                             |
| doc                                                              | Documentation        | Documentation and resources                            |
| [packaging](#packaging-structure-and-composition-packaging)      | Packaging            | Packaging scripts and tooling (eg. `.deb` creation)    |
| [protocol](#protocol-and-api-structure-and-composition-protocol) | API, Protocol        | API definitions and client bindings                    |  
| [src](#source-code-structure-and-composition-src)                | Source Code          | Source sub-directories                                 |
| tests                                                            | Source Code          | Source code for tests                                  |
| vcpkg                                                            | Source Code          | git sub-module for vcpkg dependency management         |

### Source Code Structure and Composition (`src`)

| Directory         | Contents                               |
| :---------------- | :------------------------------------- |
| [common](#common) | Source that is common to all platforms |
| linux             | Source that is specific to Linux       |
| windows           | Source that is specific to Windows     |

#### `common`

The components in this tree typically define the majority of the core logic needed to implement the component. Thus they are commonly built as static library targets via CMake [`add_library(<name> STATIC)`](https://cmake.org/cmake/help/latest/command/add_library.html#normal-libraries) and then linked into their corresponding component in the OS-dependedent trees.

For example, the [`server`](https://github.com/microsoft/netremote/blob/develop/src/common/server/CMakeLists.txt) component here defines a static library target `netremote-server` which is then listed as a link library via CMake [`target_link_libraries`](https://cmake.org/cmake/help/latest/command/target_link_libraries.html) of its corresponding Linux component which defines the executable target via CMake [`add_executable()`](https://cmake.org/cmake/help/latest/command/add_executable.html) under [`src/linux/server`](https://github.com/microsoft/netremote/blob/develop/src/linux/server/CMakeLists.txt).

| Directory | Contents                                                  |
| :-------- | :-------------------------------------------------------- |
| client    | Client/consumer related code.                             |
| dotnet    | Microsoft .NET projects, mostly for non-C++ sanity checks |
| server    | Server code that exposes the gRPC API services externally |
| service   | Service code that implementes the gRPC API                |
| shared    | Shared utility code for use throughout the project        |
| tools     | Project tools like command-line and dev helper programs   |
| wifi      | Shared Wi-Fi related utility and helper code              |

#### OS Dependent Trees (`linux`, `windows`)

These source trees closely mirror that of the `common` tree and typically define the final output artifact for a particular component, and link corresponding common, OS-independent components.

### Packaging Structure and Composition (`packaging`)

| Directory | Contents                                             |
| :-------- | :--------------------------------------------------- |
| deb       | Scripts to create Linux debian-style package `.deb`. |
| vcpkg     | Scripts to create netremote vcpkg port               |

### Protocol and API Structure and Composition (`protocol`)

| Directory | Contents                                                           |
| :-------- | :----------------------------------------------------------------- |
| protos    | Protocol buffer definitions for the API (`.proto`)                 |
| include   | Headers defining common protocol properties such as ip, port, etc. |

## Coding Guidelines

Where possible, [C++ Standard Library](https://en.cppreference.com/w/cpp/header) primitives should be used for interoperability between common and OS-dependent code. The use of OS-specific primitives and libraries is reserved for scenarios where they are strictly needed (eg. calling an OS/System API), or where the highest possible performance is required and only the OS implementation can provide this.

The coding style is dictated by both [`.clang-format`](https://github.com/microsoft/netremote/blob/develop/.clang-format) and [`.clang-tidy`](https://github.com/microsoft/netremote/blob/develop/.clang-tidy) files at the root of the project. Please configure your editor to format and lint sources accordingly. Above all, __the coding style should be kept as consistent as possible__. The exact style used is not overly important.

To help keep the code consistent, please follow these general guidelines:

* __DO__ use spaces instead of tabs.
* __DON'T__ prefix variable names to describe their type, scope, or visibility.
* __DO__ use `std::filesystem` for storage and UNIX path separators (`/`) where possible.
* __DO__ use `std::format` for string formatting.
* __DO__ use complete words for variable and function names.
* __DO__ use the following table for variable naming:

| Block            | Style                      | Example                                                               |
| :--------------- | :------------------------- | :-------------------------------------------------------------------- |
| Types            | PascalCase                 | `struct AccessPoint {};`                                              |
| Functions        | PascalCase                 | `AccessPoint GetAccessPointById(std::string_view id)`                 |
| Variables        | camelCase                  | `AccessPoint accessPoint{};`                                          |
| Parameters       | camelCase                  | `void registerEventCallback(AccessPointEventCallback& eventCallback)` |
| Namespaces       | Uppercase                  | `namespace Microsoft::Net::Remote`                                    |
| Public Members   | PascalCase                 | `struct AccessPoint { std::string Id; }`                              |
| Private Members  | camelCase with `m_` prefix | `class AccessPoint { uint64_t m_sessionId; }`                         |
| Directory Names  | lowercase                  | `include/microsoft/net/wifi`                                          |
| File Names       | PascalCase                 | `Ieee80211.hxx`                                                       |
| `#include` Paths | lowercase                  | `#include <microsoft/net/wifi/Ieee80211.hxx>`                         |

## Development Environment Setup

Pre-requisities:

* [C++ 23 Compiler](#compiler)
* [CMake](#cmake) version >= 3.25

### Compiler

Both a compiler and standard C++ library supporting C++23 are required. The C++ reference pages for [C++23 core language features](https://en.cppreference.com/w/cpp/compiler_support#cpp23) and [C++23 library features](https://en.cppreference.com/w/cpp/compiler_support#C.2B.2B23_library_features) provide complete details about current compiler and library support.

### CMake

CMake may be installed in any form, as long as the version meets the minimum. One popular way of installing it on Windows is to use [Chocolately](https://chocolatey.org/install) with `choco install -y cmake`. On Linux, all standard package managers provide a cmake package (eg. `apt-get install -y cmake`, `yum install -y cmake`, etc.).

To bootstrap the build environment, instruct CMake to generate the build files. It is strongly recommended to do this in a directory that is separate from the source; this allows one to easily destroy and recreate the build environment without affecting the checked-out source and changes in progress. Typically, a new directory called `build` at the top-level project tree is used for this purpose:

```Shell
git clone git@github.com:microsoft/netremote.git
cd netremote
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=TRUE -Bbuild 
cmake --build build
```

#### CMake with Visual Studio Code

Alternatively, Microsoft provides a [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) Visual Studio Code extension that automates this process. After installing the extension and cloning the repository in VSCode, hit <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> or <kbd>F1</kbd>, then find the command __CMake: Delete Cache and Reconfigure__. This will generate the build configuration in a `build` folder at the top-level of the source tree. Once done, you can build the `ALL` target (default) with the __CMake: Build__ command again (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> or <kbd>F1</kbd>, type cmake, find the command).

In general, you set a build target and variant, then use the __CMake: Build__ command to build incrementally. All build targets can be found in the __CMake: Project Outline__ activity bar, but a list of them will also be shown when invoking actions that involve targets.

You may need to enable unsupported presets versions. To do this, press __File > Preferences__ then search for 'presets' and enable the option __CMake: Allow Unsupported Presets Versions__.

### Development on Linux

As described [above](#development-environment-setup), a C++ 23 compiler and CMake are required. So, any distribution satisfying these requirements may be used. A known working environment for Linux is [Ubuntu 24.04 (noble numbat)](https://releases.ubuntu.com/noble/) with a few development packages. Instructions for setting up this environment are provided below.

1. Install Ubuntu 24.04 (noble)

    If development on Windows is desired, Ubuntu may be installed in WSL using a rootfs image. To install WSL, on newer versions of Windows 11, use the following command: `wsl --install --no-distribution`. For complete instructions, refer to [https://learn.microsoft.com/en-us/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install). Then follow these steps to install Ubuntu 24.04 noble for WSL:

    * Choose a location to store the WSL Ubuntu root filesystem (rootfs) image and switch to this directory. For optimal performance, use a non-system drive and create a top-level folder for all WSL content such as `d:\wsl`:

        ```Powershell
        md d:\wsl
        cd d:\wsl
        ```

    * Download the Ubuntu 24.04 wsl rootfs archive. The development environment has been tested and confirmed to work with the 20240627 image. More recent images may work as well, however, no guarantees are made for such images.

        * Stable: [https://cloud-images.ubuntu.com/wsl/noble/20240627/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz](https://cloud-images.ubuntu.com/wsl/noble/20240627/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz)
        * Current: [https://cloud-images.ubuntu.com/wsl/noble/current/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz](https://cloud-images.ubuntu.com/wsl/noble/current/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz)

        ```Powershell
        Invoke-WebRequest -Uri https://cloud-images.ubuntu.com/wsl/noble/20240627/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz -OutFile .\ 
        ```

    * Import the downloaded rootfs image to create a new WSL distribution for Ubuntu 24.04 noble:

        ```Powershell
        md d:\wsl\noble
        wsl --import noble d:\wsl\noble .\ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz
        wsl -d noble
        ```

    * You are now running in a root shell on a fresh Ubuntu 24.04 installation. The rootfs image has no suitable non-root user accounts, so create one, adding them to the `sudo` and `root` groups to enable privileged execution:

        ```bash
        adduser dev --comment dev
        usermod dev -aG root,sudo
        ```

    * Create a [`/etc/wsl.conf`](https://learn.microsoft.com/en-us/windows/wsl/wsl-config#wslconf) file.

        * Add a `[boot]` section with a `systemd=true` setting to enable systemd.

        * Add a `[user]` section with a `default=username` setting to specify the default logon user to be the one you just created (eg. `dev`).

        ```ini
        [boot]
        systemd=true

        [user]
        default=dev
        ```

        For example, you can create the file with those contents using `echo` in execution mode:

        ```bash
        echo -e '[boot]\nsystemd=true\n\n[user]\ndefault=dev' > /etc/wsl.conf
        ```

    * Exit Ubuntu 24.04 noble:

        ```bash
        exit
        ```

    * Shutdown WSL so it can pick up the new default user changes, and re-run Ubuntu 24.04 noble:

        ```Powershell
        wsl --shutdown
        wsl -d noble 
        ```

    You should now be logged on as the `dev` user.

2. Install Linux Development Dependencies

    Execute the following commands in a shell to install all the tools required to compile, lint, and debug the project:

    * Update the package cache and upgrade to latest packages:

        ```bash
        sudo apt-get update -y && sudo apt-get upgrade -y
        ```

    * Install core build tools and dependencies:

        ```bash
        sudo apt-get install -y autoconf automake autopoint build-essential ca-certificates cmake curl git gnupg libltdl-dev libmount-dev libtool linux-libc-dev libstdc++-14-dev ninja-build pkg-config python3-jinja2 tar unzip zip 
        ```

    * Install LLVM 18 toolchain dependencies:

        ```bash
        sudo apt-get install -y libllvm-18-ocaml-dev libllvm18 llvm-18 llvm-18-dev llvm-18-doc llvm-18-examples llvm-18-runtime clang-18 clang-tools-18 clang-18-doc libclang-common-18-dev libclang-18-dev libclang1-18 clang-format-18 python3-clang-18 clangd-18 clang-tidy-18 libclang-rt-18-dev libpolly-18-dev  libfuzzer-18-dev lldb-18 libc++-18-dev libc++abi-18-dev libomp-18-dev libclc-18-dev libunwind-18-dev libmlir-18-dev mlir-18-tools libbolt-18-dev bolt-18 flang-18 libclang-rt-18-dev-wasm32 libclang-rt-18-dev-wasm64 libc++-18-dev-wasm32 libc++abi-18-dev-wasm32 libclang-rt-18-dev-wasm32 libclang-rt-18-dev-wasm64 libllvmlibc-18-dev
        ```

    * Install other development dependencies and helpful tools:

        ```bash
        sudo apt install -y --no-install-recommends bc bison dwarves flex libelf-dev dos2unix file gnupg2 iproute2 mtools neofetch rsync ssh sudo gdb kmod nano policycoreutils-python-utils python-is-python3 vim debconf-utils iw
        ```

    * Install [hostapd](git://w1.fi/hostap.git) and wpa_supplicant development dependencies:

        ```bash
        sudo apt-get install -y libnl-3-200-dbg libnl-3-dev libssl-dev libnl-genl-3-dev libdbus-c++-dev libnl-route-3-dev
        ```

    > [!NOTE]
    > The source of truth for installing development dependencies is found in the GitHub [build-with-host](/.github/actions/build-with-host/action.yml) host action `Install Linux build dependencies' step. The instructions there __always__ supercede the instructions here as that action is used to build official release packages.

3. Install Docker on Windows (optional)

    Download and install docker from [https://docs.docker.com/desktop/install/windows-install](https://docs.docker.com/desktop/install/windows-install) ([amd64](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)). During the installation, ensure the `Use WSL 2 instead of Hyper-V (recommended)` box is checked.

4. Configure commit-signing (optional)

    * Install [GNU Privacy Guard (GnuPG)](https://gnupg.org/):

        ```bash
        sudo apt install -y --no-install-recommends gnupg2
        ```

    * Follow the common instructions [here](#commit-signing).

### Development on Windows

[Visual Studio 2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Enterprise&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false) generally satisfies the requirements, however, the full integrated development environment (IDE) is not needed. A much leaner alternative for those using other editors such as Visual Studio Code can instead install [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022).

As described [above](#development-environment-setup), a C++ 23 compiler and CMake are required. A known, minimal working environment for Windows is using Visual Studio 2022 Build Tools which provides all of the necessary development requirements. Note that the build tools do not provide the Visual Studio IDE, so if this is desired, the Visual Studio product of choice may be installed instead. Instructions for setting up this environment are provided below:

1. Install the build tools

    Download the latest version of [Visual Studio 2022 Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) or [the full Visual Studio IDE](https://visualstudio.microsoft.com/) and run the installer. Select the following 'Workloads':

    * ASP.NET and web development
    * Desktop development with C++
    * .NET desktop development
    * Windows Universal Platform development

    Select the 'Individual Components' tab at the top, and select the following required components:

    * C++ CMake tools for Windows
    * MSVC v143 - VS 2022 C++ x64/x86 build tools (Latest)
    * MSVC v143 - VS 2022 C++ x64/x86 Spectre-mitigated libs (Latest)
    * Windows 11 SDK (10.0.22621.0)
    * .NET 7.0 Runtime

    Additionally if you are using the Visual Studio 2022 Build Tools install the followng under 'Individual Components'

    * C++ Build Tools core features
    * C++ core features

    The following components are optional, but strongly recommended for a more complete development experience:

    * C++ AddressSanitizer
    * C++ Clang Compiler for Windows (15.0.1)
    * C++ Clang-cl for v143 build tools (x64/x86)

    Once installed, the project can be built using CMake as described [here](#cmake).

2. Configure git commit-signing (optional)

    Prior to following the generic instructions for configuring a git signing key [here](/README.md#commit-signing), the gpg tools must be installed:

    1. Download the latest version of gpg4win from [https://www.gpg4win.org/](https://www.gpg4win.org/).
    2. Run the installer, deselect all optional components, leaving only `GnuPG` selected. Accept all other defaults and complete the installation.
    3. Configure git with the location of the Windows gpg tools:

        ```Powershell
        git config --global gpg.program "C:\Program Files (x86)\GnuPG\bin\gpg.exe"
        ```

    4. Follow the common instructions [here](#commit-signing).

### Commit Signing

While not required, it is strongly recommended to configure git with a [GNU Privacy Guard (GPG)](https://gnupg.org/) signing key. This allows GitHub to verify commits were pushed by a specific user and will show a green `Verified` status beside each verified commit. Follow these steps to configure a signing key for commit verification:

1. Install the gpg tools for the target operating system ([Linux](#development-on-linux), [Windows](#development-on-windows)).
2. [Generate a gpg key](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)
3. [Add the gpg key to your github account](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account)
4. [Configure git to use the gpg key](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key). This link will also tell you how to use gpg signing with an ssh key. Additionally, if you wish tell git to use a type any type of signing by default, be it gpg, ssh or X.509, you need to run the following command ```git config --global commit.gpgsign true```

### Docker-based Environment

A Docker image is available that provides a known working Linux development environment with all of the tools necessary pre-installed:

* [abeltrano/netremote-dev](https://hub.docker.com/r/abeltrano/netremote-dev): A container image for development of the project, including hostapd and building modules for the WSL2 kernel.

To use the Docker container image, [install Docker](https://docs.docker.com/get-docker/) on your development machine, then start an interactive instance, which will bring you to a bash shell:

```Shell
docker run -it abeltrano/netremote-dev
```

![container shell](./images/docker-run-example.png)

This provides the full development environment but does not sync source code. So instead of using the docker image directly, it is recommended to use a development container described in the [Dev Container](#dev-container) section below.

#### Dev Container

The docker images are also configured for use with [dev containers](https://containers.dev/). Many IDEs have built-in support for development containers, including but not limited to VSCode. This method is the easiest and fastest way to get a working development environment, especially if you're already using VSCode.

##### VSCode

Use of dev containers in VSCode is the recommended and officially supported development environment. To use this, [install Docker](https://docs.docker.com/get-docker/) on your development machine and install the [Dev Containers VSCode extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). The Dev Containers extension has two (2) primary ways to use it:

1. __[Recommended]__ Cloning directly into a named volume in the container.

    Clone the repository with the dev containers command to use a named volume: press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> or <kbd>F1</kbd> and select the __Dev Containers: Clone Repository in Named Container Volume__ dev container extension command. A named volume is a persistent filesystem that is mounted in the container and used to store the repository source code. This allows the source code to survive across container stops, removals, and deletions. As part of the command, you will be prompted to select the named volume to use. On first run, no volumes will have been created so select __Create a new volume__ and give it any name you want (eg `source`). In subsequent command invocations to clone the repository, the source volume will exist and you can select it from the list.

    ![VSCode Clone in Named Container Volume](./images/vscode-dev-container-setup.gif)

2. Cloning locally and sharing source workspace with the container.

    Clone the repository as normal. With this method, VSCode will detect a dev container specification and prompt you to open it in a container:

    ![VSCode Open In Dev Container Prompt](./images/vscode-dev-container-prompt.png)

    Alternatively, you can open the project in the container at any time by invoking the __Dev Containers: Open Folder in Container__ dev container extension. Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> or <kbd>F1</kbd> and select __Reopen in Container__.

    A prompt will ask to select a `devcontainer.json` file:

    ![VSCode Select a devcontainer.json file](./images/vscode-dev-container-prompt-select.png)

    Select __NetRemoteDev-Stateless__, which is configured to mount the workspace directory in a bind mount instead of a volume. The __NetRemoteDev__ configuration will not work.

> [!WARNING]
> A major drawback of this method is that the source tree is mounted in the container using a bind mount, which has extremely poor performance to the point where git operations are essentially unusable. Hence, this method typically requires two (2) VSCode windows: one for the repository on the host where git operations are carried out, and one for the container where the source is modified and built. Therefore, this method is strongly discouraged.
