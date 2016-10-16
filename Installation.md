> [Wiki](Home) ▸ **Installation**

## Eclipse Plugin
1. Download the **[JuliaDT plugin](https://github.com/JuliaComputing/JuliaDT/releases/download/untagged-a737099f18c692a714e3/com.juliacomputing.jldt.eclipse.repository-0.0.3-SNAPSHOT.zip)** for Eclipse
2. In Eclipse, select **Help > Install New Software...**
3. Click the **Add...**
4. Click **Archive** and select the zip file.
6. **Select** JuliaDT
7. Click **Next**
8. Click **Next**, review and accept licenses
9. Click **Finish**
10. Click **Restart**

> Julia Development Tools should appear in the list of installed plugins ...
[[images/eclipse plugins list (post-installation).png]]

## Interpreter Integration

> Assumes the [Julia interpreter](http://julialang.org/downloads/) is pre-installed

1. In Eclipse select Preferences > Julia > Interpreters
2. Click the **Add...**
3. Click the **Browse...**
4. Select the interpreter executable
5. Click **Ok**
6. Click **Ok**

> Executable path is OS-dependent

| Operating System| Sample Path|
| ------------- |:-------------|
| OSX      |`/Applications/Julia-0.4.5.app/Contents/Resources/julia/bin/julia`|
| Windows  |`tbc`|
| Linux    |`tbc`|
> Once selected, the interpreter executable path should appear as follows ...
[[images/interpreter integration.png]]
