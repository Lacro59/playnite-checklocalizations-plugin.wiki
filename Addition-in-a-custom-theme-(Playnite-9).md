You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/playnite9/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **CheckLocalizations**

### Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                      |
| ------------------------------ | ---------------------- | ------------- | ---------------------------------------------------------------- |
| EnableIntegrationButton        | bool                   | false         | Parameters to display or not the plugin button.                  | 
| EnableIntegrationButtonDetails | bool                   | false         | Parameters to display or not more infos in the plugin button.    | 
| EnableIntegrationViewItem      | bool                   | false         | Parameters to display or not a simple item games list.           | 
| EnableIntegrationListLanguages | bool                   | false         | Settings to display or not the list of supported languages.      | 
| EnableIntegrationFlags         | bool                   | false         | Settings to display or not the list of available language flags. | 

### Plugin data for game selected

| CustomOption                   | Type                   | Default       | Description                                                 |
| ------------------------------ | ---------------------- | ------------- | ----------------------------------------------------------- |
| HasData                        | bool                   | false         | Indicates if the game has data.                             | 
| HasNativeSupport               | bool                   | false         | Indicates if the game support the native language.          | 
| ListNativeSupport              | List<Localization>     | List empty    | [details](https://github.com/Lacro59/playnite-checklocalizations-plugin/blob/674ac39820fdbc8c82357cc9e20ff05be6faa5ef/Models/Localization.cs#L19) | 

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/playnite9/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility 

### Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

### Visibility according to the visibility of the element

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

### ViewItem (supporting the different options in the plugin settings)
```
<ContentControl x:Name="CheckLocalizations_PluginViewItem" />
```

### Button (supporting the different options in the plugin settings)
```
<ContentControl x:Name="CheckLocalizations_PluginButton" />
```
![](https://i.imgur.com/VzUMVQV.png)

### List of available language flags (supporting the different options in the plugin settings)
```
<ContentControl x:Name="CheckLocalizations_PluginFlags" />
```
![](https://i.imgur.com/B6Z6Kii.png)

### List of supported languages (supporting the different options in the plugin settings)
```
<ContentControl x:Name="CheckLocalizations_CheckLocListLanguages" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/X2FcnXd.png)

## Custom elements with plugin data

### Button (example)
```
<Button Name="PART_CustomCheckLocButton">
    <ContentControl x:Name="CheckLocalizations_PluginViewItem" />
</Button>
```

### Custom list of supported languages (example)
```
<ListBox ItemsSource="{PluginSettings Plugin=CheckLocalizations, Path=ListNativeSupport}">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <Grid Margin="0,2">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*" />
                    <ColumnDefinition Width="50" />
                    <ColumnDefinition Width="50" />
                    <ColumnDefinition Width="50" />
                    <ColumnDefinition Width="2*" />
                </Grid.ColumnDefinitions>
                
                <TextBlock Grid.Column="0" Text="{Binding DisplayName}" />
                <Image Grid.Column="1" HorizontalAlignment="Center" Height="24" VerticalAlignment="Center" Width="24" Source="{Binding UiIcon}"/>
                <Image Grid.Column="2" HorizontalAlignment="Center" Height="24" VerticalAlignment="Center" Width="24" Source="{Binding AudioIcon}"/>
                <Image Grid.Column="3" HorizontalAlignment="Center" Height="24" VerticalAlignment="Center" Width="24" Source="{Binding SubIcon}"/>
                <TextBlock Grid.Column="4" Text="{Binding Notes}" />
            </Grid>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```