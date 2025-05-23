Now you need, on the start of the server, register `Provider` of your `Assembly`
```c#
Provider.RegisterAll();
```

for EXILED, you can call this when the plugin is enabled:
```c#
public override void OnEnabled()
{
    Provider.RegisterAll();
    base.OnEnabled();
}
```
and for LabApi, you can call this when the plugin is enabled:
```c#
public override void Enable()
{
    Provider.RegisterAll();
}
```