Azure Active Directory: Setting up Device code flow with MSA Personal work account. 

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
***
     [[https://github.com/jitendraRai/unityhololensAAD/blob/main/conscent-perm.JPG|alt=permission]]
***

 [[https://github.com/jitendraRai/unityhololensAAD/blob/main/conscent-perm.JPG|alt=permission]]
