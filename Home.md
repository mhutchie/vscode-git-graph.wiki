# Git Graph extension for Visual Studio Code
View a Git Graph of your repository, and easily perform Git actions from the graph. Configurable to look the way you want!

## Downloading & Installing Releases
### Normal Installation
Releases are published on the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) for normal installation and updates in Visual Studio Code.

### Manual Installation
Releases (both final and pre-release) are also available on GitHub for manual installation. To install a release:
1. Find the desired release on [releases](https://github.com/mhutchie/vscode-git-graph/releases)
2. Download the desired release either from the link in the release, or by substituting the release number `https://github.com/mhutchie/vscode-git-graph/releases/download/v<RELEASE>/git-graph-<RELEASE>.vsix`.
    - For example: `https://github.com/mhutchie/vscode-git-graph/releases/download/v1.3.2/git-graph-1.3.2.vsix`
3. Open a terminal window to the directory of the download vsix file.
4. Run the command `code --install-extension git-graph-<RELEASE>.vsix`.
    - For example: `code --install-extension git-graph-1.3.2.vsix`
5. Open, or close & re-open Visual Studio Code for the update to take effect.
6. Check the version number in the Visual Studio Code extension tab to confirm the installation was successful.