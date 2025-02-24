# Using PowerShell DSC resources with Ansible

## Prerequisites
    1) Windows PowerShell 5.1 is installed on the node. (Default in Server 2016+)
    2) There is no other source of DSC configuartion (Azure Automation or pull server)
    3) Ensure the resource you intend to use is not a "composite" as these are not supported. This can be verified by running the following on a Windows machine and checking the "ImplementedAs" value returned.
        ```powershell
        $ModuleName = "Module Name"
        $ResourceName = "Resource Name"
        Install-Module -Name $ModuleName
        Import-Module -Name $ModuleName
        Get-DscResource -Name $ModuleName -Module $ModuleName
        ```
        [[https://raw.githubusercontent.com/naps-sled-sas/aap_wiki/refs/heads/main/screenshots/dsc-1.png|alt=octocat]]
