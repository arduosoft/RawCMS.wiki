# Build New Plugin

For build you own plugin follwn next steps:

- Create you project named RawCMS.Plugins.\{plugin name} inside Plugins folder
- Add references to RawCMS.Library and RawCMS.Plugins.Core
- Add nuget reference Microsoft.Extensions.Logging.Abstractions
- Create plugin class that inerith from RawCMS.Library.Core.Extension.Plugin

```json
    public class GraphQLPlugin : RawCMS.Library.Core.Extension.Plugin
    {
        public override string Name => "GraphQL";

        public override string Description => "Add GraphQL CMS capabilities";

        public override void Init()
        {
            Logger.LogInformation("GraphQL plugin loaded");
        }

        public override void ConfigureServices(IServiceCollection services)
        {
            base.ConfigureServices(services);
            
        }

        private void SetConfiguration(Plugin plugin, CRUDService crudService)
        {
        }

        public override void Configure(IApplicationBuilder app, AppEngine appEngine)
        {
            base.Configure(app, appEngine);
        }

      
        private IConfigurationRoot configuration;

        public override void Setup(IConfigurationRoot configuration)
        {
            this.configuration = configuration;
        }
    }
}
```
This is an example of base plugin

- Reference you plugin class on Startup class of RawCMS project (Only for now)
- Implement ConfigureService method on plugin for DI
- Implement Configure method on plugin


# working with main bundle
Plugin compiles and produce dll into /plugin folder into RawCMS folder (view on prebuild event for RawCMS project). This folder is scan by default at startup taking from `"PluginPath": "../../../Plugins",`

Path can be relative to the app path or absolute.

During release on  public dockerhub appsettings.json is replaced with appsettings.Docker.json, this to remove the constraint of running docker image with flag `ASPNETCORE_ENVIRONMENT=Docker`