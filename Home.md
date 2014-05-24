What is PowerBridge?
--------------------------------
PowerBridge is a build task library that bridges the worlds of MSBuild and PowerShell. PowerBridge's build tasks host the PowerShell runtime and forwards Write-Host, Write-Warning, Write-Verbose and Write-Error messages to MSBuild appropriately, allowing you to call your PowerShell scripts from within your build with deep MSBuild integration.

Why PowerBridge?
--------------------------------
It's often tempting to call powershell.exe directly from within MSBuild via the [Exec task](http://msdn.microsoft.com/en-us/library/x8zx72cd.aspx) to open your build up to the world of possibilities PowerShell has to offer. However doing so is error prone: if the task and PowerShell script aren't written a specific way, PowerShell's terminating errors (forget about non-terminating errors) won't fail the build as expected.

PowerBridge solves this by hosting PowerShell, turning your PowerShell scripts into first-class MSBuild citizens.

Benefits and features:
- The Write-Host, Write-Warning, Write-Verbose and Write-Error cmdlets integrate with MSBuild as expected.
- When invoking a PS1 file that causes a warning or an error, and the PS1 file is part of the solution, double-clicking the corresponding entry in Visual Studio's Error List will take you the file/line that caused the error.
- Write-Warning and Write-Error messages honor the standard custom-build formatted messages (see http://msdn.microsoft.com/en-us/library/yxkt8b26.aspx) so that scripts can write warnings/errors that refer to other files that were the source of the issue.
- The build tasks are loaded into separate AppDomains, allowing you to load and reflect over compiled assemblies without having them locked on subsequent builds.
- Perfect for replacing your build-time T4 code generation...[here-strings](http://blogs.msdn.com/b/powershell/archive/2006/07/15/variable-expansion-in-strings-and-herestrings.aspx), anyone?

How do I get started?
--------------------------------
Check out the [getting started guide](https://github.com/PowerBridge/PowerBridge/wiki/Getting-Started).

Where can I get it?
--------------------------------
PowerBridge is available as a [NuGet package](https://www.nuget.org/packages/PowerBridge/). You can install it from Visual Studio's NuGet Package Manager UI, or from the package manager console:

    PM> Install-Package PowerBridge



