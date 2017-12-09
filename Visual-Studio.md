## Where is Visual Studio's "browse with..." list saved?

    %localappdata%\Microsoft\VisualStudio\14.0\browsers.xml

## Could not load file or assembly PageInspector

Source: <http://stackoverflow.com/questions/21829419/could-not-load-file-or-assembly-microsoft-visualstudio-web-pageinspector-loader>

I just ran into the same problem, and the culprit was my uninstalling of Visual Studio Express 2012. (Possible that it might be any version of VS2012.) My overall order of operations was:

1. Installed Visual Studio Express 2012 (long time ago)
2. Used Visual Studio Express 2012 happily for many months
3. Installed Visual Studio 2013 Premium
4. Used Visual Studio 2013 Premium happily for weeks
5. Uninstalled Visual Studio Express 2012
6. ERROR

I'm not 100% certain on the cause of it, or what combinations of VS 2012/2013 would exhibit this behavior. But the solution for me was to edit the root web.config in the framework directory:

    C:\Windows\Microsoft.NET\Framework\v4.0.30319\Config\web.config

And remove the lines:

    <remove assembly="Microsoft.VisualStudio.Web.PageInspector.Loader, Version=1.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" />
    <add assembly="Microsoft.VisualStudio.Web.PageInspector.Loader, Version=1.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" />

This resolved the issue for me.

## Entity Framework error

**Error:** System.Data.Entity.Core.MappingException: The type 'Edm.Boolean' does not match with the type System.Int32 on the object side

**Solution:** EF doesnt like having two tables/objects with the same name in two different databases, even if the table isnt included in the database model. Fixed it by moving one of the database object definition (*.edmx) into another project.

