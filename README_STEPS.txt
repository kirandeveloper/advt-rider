ADVT-RIDER CLEAN ASP.NET CORE RAZOR PAGES + IDENTITY
Target framework: .NET 10
Visual Studio: 2026

This project was rebuilt cleanly from the supplied advtrider.zip homepage markup and CSS.
It does NOT contain Web Forms files, System.Web references, Web.config, AssemblyInfo.cs, bin, or obj folders.

FEATURES
- Razor Pages homepage at /
- ASP.NET Core Identity login and registration
- All Razor Pages are protected by default except /Login and /Register
- Invalid credentials are rejected
- Five failed login attempts trigger a 15-minute lockout
- Sign out form on homepage
- Passwords are hashed by ASP.NET Core Identity
- Dedicated LocalDB database ADVT_RIDER_IDENTITY_DB

SETUP
1. Extract this ZIP to a NEW folder. Do not extract over the old Web Forms project.
2. In Visual Studio 2026, choose File > Open > Project/Solution.
3. Open advtrider.csproj from the extracted folder.
4. Let NuGet restore packages. If restore fails, verify internet access and .NET 10 SDK installation.
5. Ensure LocalDB is installed and start it in Command Prompt:
   sqllocaldb start MSSQLLocalDB
6. Press Ctrl+F5.
7. On first startup, EnsureCreated() creates ADVT_RIDER_IDENTITY_DB and the ASP.NET Core Identity schema.
8. The browser opens at https://localhost:7164/ and is redirected to /Login.
9. Click Create an account and register an email/password.
10. After successful registration, the user is signed in and redirected to the homepage.
11. Sign out. Open / again: it should redirect to /Login.
12. Sign in with the registered email and password to view the homepage.

PASSWORD RULES
At least 8 characters, uppercase, lowercase, digit and special character.

DATABASE
Connection string is in appsettings.json. A separate database is used so the existing ADVT_RIDER_DB and RSPWebDb are not altered.
If you want to use another SQL Server instance, change DefaultConnection.

IMPORTANT
- Registration is enabled for this starter. Anyone who registers successfully becomes a valid account. For admin-approved-only access, registration must be disabled and account creation restricted to an administrator.
- The original homepage uses Tailwind CDN, Google Fonts, Material Symbols and remote images, so internet access is required for those assets.
- Original fare/location UI is demo behavior, not a live fare engine or GPS integration.
- The source HTML has been converted to Razor Pages; the old index.aspx / System.Web files are intentionally not included.
- The project files are generated but have not been built on your local machine. If package restore/build reports an error, share the exact error list.


BUILD FIX (revision 2)
- Escaped the literal @ character in the homepage JavaScript string as @@ for Razor.
- This fixes the Razor parser error around the fare-demo JavaScript alert in Pages/Index.cshtml.
- NuGet vulnerability warnings for System.Security.Cryptography.Pkcs are dependency/security warnings, separate from the Razor compilation error. Identify the parent dependency in Manage NuGet Packages > Installed > Transitive and update it to a patched compatible version.
