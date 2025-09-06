# Notice for Plugin Developers
Before RedPandaIDE v4.0.0 (include its pre-release version), we have added plugin system and basic support of plugin. This passage is a guide to develop plugins for RedPandaIDE.

## 1. Preparation

### 1. Environment:
* Windows 10 or later
* More than 8GB memory
* A C++ Compiler what support ISO C++ 17
* A Suitable C++ IDE

### 2. Download Defines of RedPandaIDE
[Defines of RedPandaIDE](https://github.com/C14147/RedPandaIDE-defs) provides plugin developers the defines and plugin API in the RedPandaIDE.

**Method 1: [Defines of RedPandaIDE](https://github.com/C14147/RedPandaIDE-defs) is a template on GitHub. You can create a new depository (eg. com.redpandaide.xxx) by using it, and then clone this depository and start programming.**

**Method 2: Directly Download [Defines of RedPandaIDE](https://github.com/C14147/RedPandaIDE-defs)**

### 3. Start Programming
Plugin must follow a rule. [See details](about:blank).
### 4. Publish Plugin
If you want to publish your plugin for everyone, you can create a pull request in [RedPandaIDE Extensions depository](https://github.com/C14147/RedPandaIDE-Extensions).
