Provider is a base class.
To add your Provider you need to creeate a class who need to inherits Provider

- Create a new class

this is a example of a provider class (with needed `override`):

```c#
    public class Test : Provider
    {
        public override string CategoryName { get; set; } = "Test";

        public override List<DummyAction> AddAction(ReferenceHub hub)
        {
            return new List<DummyAction>()
            {
                new DummyAction("Name button", () =>
                {
                    //Action
                })
            };
        }
        public override bool IsDirty { get; } = true or false;
    }
```
IsDirty set to true update name and category after click on action. See [that](https://github.com/Bankokwak/RaCustomMenu/blob/652f4ba746ee9f3c005b377b671de89fcf5e5277/RaCustomMenuExiled/Example/ProviderRandomTest.cs#L22).

If you name the action `U-{name}`, he can perform only 1 time even you multiselect.

And if you want a category for only a group of player you need to return a list of player with overridie TargetPlayer.
```c#
    public override List<Player> TargetPlayer()
    {
        return new List<Player>();
    }
```