# Why would you use Device Code Flow?

Interactive authentication with Azure AD requires a web browser (for details see Usage of web browsers). However, in the case of devices and operating systems that do not provide a Web browser, Device code flow lets the user use another device (for instance another HoloLens or phone) to sign-in interactively. By using the device code flow, the application obtains tokens through a two-step process especially designed for these devices/OS. Examples of such applications are applications running on HoloLens, iOT, or Command-Line tools (CLI). The idea is that:

Whenever user authentication is required, the app provides a code and asks the user to use another device (such as an internet-connected HoloLens) to navigate to a URL (for instance, http://microsoft.com/devicelogin), where the user will be prompted to enter the code. That done, the web page will lead the user through a normal authentication experience, including consent prompts and multi-factor authentication if necessary.

Upon successful authentication, the Unity based app will receive the required tokens through a back channel and will use it to perform the web API calls it needs.

Device Code Flow is only available on public client applications

The authority passed in the PublicClientApplicationBuilder needs to be:
tenanted (of the form https://login.microsoftonline.com/{tenant}/ where tenant is either the guid representing the tenant ID or a domain associated with the tenant.


# Azure Active Directory: Setting up Device code flow with MSA Personal work account. 

1. Create/Register Azure Active Directory with the option #3. 
    _>> Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)_
            _(All users with a work or school, or personal Microsoft account can use your application or API. This includes Office 365 subscribers.)_

    >> Allow public client flows (Enable the following mobile and desktop flows) - and make it yes.

    >> Add permission and grant permission e.g. mail.read, openid, offline_access, profile, and user.read

    >> Redirect URIs( https://login.microsoftonline.com/common/oauth2/nativeclient (native client) , https://login.live.com/oauth20_desktop.srf (LiveSDK) and msale15d19af-29f4-4b32-b5f3-865c5b26f0ab://auth (MSAL only))

    >> Copy the Application or client id (e.g. xxxxx)

2. Create a C# based on Visual studio 2019.
   >> Add Microsoft.Identity.Client package 
   >> Add below code to access the Device code flow - AAD
                 
                 IPublicClientApplication pubClient = PublicClientApplicationBuilder.Create(sClientID)

                 .WithAuthority("https://login.microsoftonline.com/common")

                 .WithRedirectUri("https://login.microsoftonline.com/common/oauth2/nativeclient")

                 .Build();

3. Add below code to get the token from AAD
            
                 List<string> Scopes = new List<string> { "User.Read", "Mail.Read" };

            AuthenticationResult? r = await pubClient
                    .AcquireTokenWithDeviceCode(
                    Scopes,
                    deviceCodeResult =>
                    {
                        Console.WriteLine($"Device code message: ~{deviceCodeResult.Message}~ with scopes ~{string.Join(",", deviceCodeResult.Scopes)}~");
                        return Task.CompletedTask;
                    })
                    .ExecuteAsync();

   
4. Add below code to display the token information.

           if (r is null)
            {
                Console.WriteLine("null :-(");
                return 1;
            }

            Console.WriteLine($"AccessToken={r.AccessToken}");
            Console.WriteLine($"IdToken={r.IdToken}");
            Console.WriteLine($"Account={r.Account}");
            Console.WriteLine($"ExpiresOn={r.ExpiresOn}");
            Console.WriteLine($"Metadata={r.AuthenticationResultMetadata}");
            Console.WriteLine($"Scopes={string.Join(';', r.Scopes)}");
            Console.WriteLine($"Tenant={r.TenantId}");
            Console.WriteLine($"UniqueId={r.UniqueId}");

5. Compile the code and run using Visual Studio 2019.

         Open the Browser and type https://microsoft.com/devicelogin and paste the device code provided by AAD - Device code flow method.
         After successful validation of code, enter MSA account such as hotmail.com or outlook.com or live.com
         Enter the valid password 
         Validate the consent 
         and Close the browser.

***
6. After successful validation of the MSA account and you can able to see the token information.

 [[https://github.com/jitendraRai/unityhololensAAD/blob/main/conscent-perm.JPG|alt=permission]]
