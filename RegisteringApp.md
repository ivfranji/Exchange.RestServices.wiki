In order to interact with Exchange REST API, first thing that needs to be done is registering custom application within Azure and giving application appropriate permissions.

Navigate to https://portal.azure.com and once logged in select "Azure Active Directory" -> "App Registration" -> "New application registration":

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureInitialPage.png|alt=octocat]]

Once "New application registration" is selected, it will prompt you to enter information about application:

1. Name -> Choose name that will identify your application. This value is just used for displaying it in portal.
2. Application type -> Choose "Web app / API". Chosing this type of app will let you use application access (same as "Impersonation" in with Ews).
3. Sign-on URL -> This value will be used while retrieving OAuth token. For this particular case it can be any valid URL.

When values are entered, press 'Create':

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureAppCreation.png|alt=octocat]]

Pressing 'Create' will open new application related settings:

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureAppSettings1.png|alt=octocat]]

In order for application works with Exchange REST Api, several settings have to be adjusted - permission and application manifest.

== Setting up permission ==

Permission page gives ability for adjusting level of access that application can have against mailboxes. Those can be fine scoped as shown below.

Press 'Settings' and choose 'Required permissions' and then press 'Add':

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureAppRequiredIPermissions1.png|alt=octocat]]

Press 'Select an API' and choose 'Office 365 Exchange Online' and press 'Select' and select checkboxes with permission that your application will use (please note, only 'APPLICATION PERMISSIONS' needs to be selected, ignore 'DELEGATED PERMISSIONS' for now):

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureAppRequiredIPermissions2.png|alt=octocat]]

When permission chosen, press 'Select' followed by 'Done'.

Grant consent on behalf of the users for an application by pressing 'Grant permission':

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureAppRequiredIPermissions3.png|alt=octocat]]

From the perspective of the permissions; all set. Please have in mind, if you decide to add more permissions later on, 'Grant permissions' consent will have to be done again.


== Setting up application manifest ==

Application won't use password grant, instead, it will use certificate grant as it will likely run as a background app and / or asp.net app. For this purpose we need to create certificate that application will use for authenticate and for accessing users mailboxes.

Here is simple PowerShell command that will generate certificate and manifest for you:

```powershell

function New-ExchangeServiceCertificate
{
  param
  (
    [Parameter(Mandatory = $true)]
    [ValidateNotNullOrEmpty()]
    [string]
    $Name
  )

  Begin
  {
    $runAsAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator);
    if (-not $runAsAdmin)
    {
      throw "Please run command in elevated prompt.";
    }
  }

  Process
  {
    $exportPath = "C:\Temp";
    $certificateLocation = "Cert:\LocalMachine\My";

    if (-not (Test-Path -Path $exportPath))
    {
      New-Item -ItemType Directory -Path $exportPath | Out-Null;
    }

    $certificate = New-SelfSignedCertificate -CertStoreLocation $certificateLocation -DnsName $Name -Provider "Microsoft Enhanced RSA and AES Cryptographic Provider";

    $certificateThumbprint = $certificate.Thumbprint;  
    $certificateRawData = $certificate.RawData;
    $certificateBase64 = [Convert]::ToBase64String($certificateRawData);
    $certificateHash = [Convert]::ToBase64String($certificate.GetCertHash());

    $manifest = @{
      customKeyIdentifier = $certificateHash
      keyId               = ((New-Guid).ToString())
      type                = "AsymmetricX509Cert"
      usage               = "Verify"
      value               = $certificateBase64
    }

    Write-Host -ForegroundColor Yellow -Object "If neccessary, certificate can be exported as pfx by running following command:"
    Write-Host -ForegroundColor Yellow -Object "`t`t`$certificatePassword = Read-Host -Prompt `"Enter pfx password`" -AsSecureString;"
    Write-Host -ForegroundColor Yellow -Object "`t`tExport-PfxCertificate -Cert `"Cert:\LocalMachine\My\$certificateThumbprint`" -FilePath `"C:\Temp\cert.pfx`" -Password `$certificatePassword;"
    Write-Host;
    Write-Host;

    ConvertTo-Json -InputObject $manifest;
  }

  End
  {

  }
}

New-ExchangeServiceCertificate -Name "ExchangeRestApiAccess"

```

Above command will output key credentials blob which needs to be added in "keyCredentials" under Azure App manifest:

[[https://raw.githubusercontent.com/wiki/ivfranji/Microsoft.RestServices/Images/PortalAzureAppRequiredIManifest.png|alt=octocat]]

Article 