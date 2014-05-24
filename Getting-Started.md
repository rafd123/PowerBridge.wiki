Installation
--------------------------------
PowerBridge is available as a [NuGet package](https://www.nuget.org/packages/PowerBridge/). You can install it from Visual Studio's NuGet Package Manager UI, or from the package manager console:

    PM> Install-Package PowerBridge

Doing so will automatically import PowerBridge into your *proj file; you'll see something like this towards the top:

    <Import Project="packages\PowerBridge.1.0.5246.36932\build\PowerBridge.props" Condition="Exists('packages\PowerBridge.1.0.5246.36932\build\PowerBridge.props')" />

Note that PowerBridge is a per-project NuGet package, so add it to any projects you wish to call PowerShell from.

Also note that if there are updates to the PowerBridge NuGet package, the NuGet package manager will manage the paths for you as you apply the update. To reap this benefit, avoid manually importing PowerBridge; always add it via the NuGet package manager.

Invoking PowerShell from within Your Project
--------------------------------
Open up your *proj file within a text editor and add something like the following towards the bottom:

    <Target Name="BeforeBuild">
      <InvokePowerShell Expression="Write-Warning 'The following project smells funny: $(ProjectName)'" />
    </Target>

Note that the "BeforeBuild" target name is a pre-defined Visual Studio build target. For more examples, see [How to: Extend the Visual Studio Build Process](http://msdn.microsoft.com/en-us/library/ms366724.aspx).

You aren't limited to one-liners. You can embed non-trivial expressions like so:

    <Target Name="BeforeBuild">
      <PropertyGroup>
        <Script>
        <![CDATA[
          function LostInSpace
          {
              Write-Warning 'Danger, Will Robinson!'
          }
              
          LostInSpace
        ]]>
        </Script>
      </PropertyGroup>
      <InvokePowerShell Expression="$(Script)" />
    </Target>

If you want to invoke a PS1 file, add something similar to the following:

    <Target Name="BeforeBuild">
      <InvokePowerShell File="$(ProjectDir)SomeDirectory\SomeFile.ps1" />
    </Target>

Finally, if you want to pass arguments to a PS1 file, add something similar to the following:

    <Target Name="BeforeBuild">
      <InvokePowerShell File="$(ProjectDir)SomeDirectory\SomeFile.ps1" Arguments="-SomeArg1 Foo -SomeArg2 Bar" />
    </Target>
