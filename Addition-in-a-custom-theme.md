In full screen application only the differents resources are available.

# Differents resources disponible with DynamicResource
| Name                       | Type                   | Default       | Description                |
| -------------------------- | ---------------------- | ------------- | -------------------------- |
| Cl_HasData                 | bool                   | false         | if have data               |
| Cl_HasNativeSupport        | bool                   | false         | if support native language |
| Cl_ListNativeSupport       | List GameLocalization  | List.Empty    | [details](https://github.com/Lacro59/playnite-checklocalizations-plugin/blob/master/Models/GameLocalization.cs)                           |


# Code integration example with options "Custom theme integration"

## Show a element if there is data
```
<StackPanel Tag="{DynamicResource Cl_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if the plugin is actived
```
<StackPanel Tag="{DynamicResource Cl_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if there is data and the plugin is actived
```
<StackPanel Tag="{DynamicResource Cl_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a button that open plugin view
```
<StackPanel Name="PART_ClButtonWithJustIcon" With="optional" Height="optional" />
```
![](https://i.imgur.com/VzUMVQV.png)

```
<StackPanel Name="PART_ClButtonWithTitle" With="optional" Height="optional" />
```
![](https://i.imgur.com/Mn1wOaL.png)

## Show a button advanced with list game localizations
```
<StackPanel Name="PART_ClButtonWithJustIconAndDetails" With="optional" Height="optional" />
```
![](https://i.imgur.com/Um0hupN.png)

```
<StackPanel Name="PART_ClButtonWithTitleAndDetails" With="optional" Height="optional" />
```
![](https://i.imgur.com/Io0gfde.png)

## Create a custom button what open plugin view
```
<Button Name="PART_ClCustomButton">your custom template here</Button>
```
## Show list languages available
```
<StackPanel Name="PART_ClListLanguages" With="optional" Height="optional" />
```
![](https://i.imgur.com/X2FcnXd.png)