# How to add a new module into currently CRM Core

Let's say we add a new module `CRMCore.Module.Contact.csproj`
- Add the reference into `CRMCore.Application.Crm.targets.csproj`

 `<ProjectReference Include="..\..\modules\CRMCore.Module.Contact\CRMCore.Module.Contact.csproj" />`

- `CRMCore.Module.Contact.csproj` needs to reference to `CRMCore.Module.Targets.csproj`
