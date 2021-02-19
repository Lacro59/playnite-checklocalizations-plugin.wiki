
# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/playnite9/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **CheckLocalizations**

## Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                 |
| ------------------------------ | ---------------------- | ------------- | ----------------------------------------------------------- |
| EnableIntegrationButton        | bool                   | false         | Parameters to display or not the plugin button.             | 
| EnableIntegrationListLanguages | bool                   | false         | Settings to display or not the list of supported languages. | 

## Plugin data for game selected

| CustomOption                   | Type                   | Default       | Description                                                 |
| ------------------------------ | ---------------------- | ------------- | ----------------------------------------------------------- |
| HasData                        | bool                   | false         | Indicates if the game has data.                             | 
| HasNativeSupport               | bool                   | false         | Indicates if the game support the native language.          | 
| ListNativeSupport              | List<Localization>     | List empty    | [details](https://github.com/Lacro59/playnite-checklocalizations-plugin/blob/674ac39820fdbc8c82357cc9e20ff05be6faa5ef/Models/Localization.cs#L19) | 

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/playnite9/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

## Visibility according to the visibility of the control

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```