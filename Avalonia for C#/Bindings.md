# Bindings

The Binding is an abstraction of MVVM relationship, that keep the bind of properties between view and view model.

A Binding's construct have three part, find source, define running pattern, and update properties.

## Find Source

The frist step in the construction of Bindings is to find the bindng source property.

In the XAML, the Binding's source have multiple format to express. You can use the Parameters -- `Path`, `Source`, `ElementName`, `RelativeSource` -- to set your `Binding` property source.

Every `Binding` have `DataContext` of itself. The `DataContext` is constructed by the logical inherit tree of these objects, the `Control`, `Window` and `Binding`.  
Any object is a node in the inherit tree and have its `DataContext`*(I call that `DataContent`)* to build the `DataContext`(this is the tree's part, I call this `DataContext Backgroud`)

>![View Object And LogicalTree](./Image/ViewObjectAndLogicalTree.png)

When building a Binding, Avalonia will find every `DataContext` node(The Objects) form Binding self to the root of inherit tree by default, until frist inheritable node.  
In default, if Avalonia meet any inheritable node from Binding to root, the Binding will use this inheritable node's `DataContext` to be Binding source.

>![Context Inherit Tree](./Image/InheritTree.png)

And in the axaml files, they have another confusable XAML directive, the `x:DataType`, this x:directive is a standard for checking in (pre-)compile times. It not assign DataContext, just use for compile checking.

***The Main Window's `DataContext` always assigned in the `App.axaml.cs` by default, that auto created with project.***

>![Compiling Check](./Image/CompilingCheck.png)

### Source Type/Specify Source

In words above, this article described the running mechanism of default source.  
And in the avalonia, the `Binding` still have other source type, they all need to specify within `Binding` code.

1. ElementName Source

    ~~Wait for fill~~

2. Relative Source

    ~~Wait for fill~~

3. Onther Source Type

    ~~Wait for fill~~

---

> Tips:
> If you can't directly find source property in your code, Maybe your code like this:
>
> ```C#
> [ObservableProperty] private ObservableObject _fieldName;
> ```
>
> Or:
>
> ```C#
> [RelayCommand] public void MethodName() {...}
> ```
>
> The tag `[ObservableProperty]` meaning to make two objects to your class in the compiling. One is private field `_fieldName` that your wrote, another one is public property `FieldName` that generate by tag.
>
> |private(Source Code)|public(Generated)|
> |:--:|:--:|
> |`_fieldName`|`FieldName`|
>
> And the tag `[RelayCommand]` meaning to generate two method to your class in compiling. One is private method `methodNameCommand`, another one is public method `MethodNameCommand`.
>
> |Source Code|private(Generated)|public(Generated)|
> |:--:|:--:|:--:|
> |`MethodName`|`methodNameCommand`|`MethodNameCommand`|
>
> You can learn more about Observable Property in [ObservableProperty tag] and [ObservableObject class].  
> Or learn more about RelayCommand in [RelayCommand tag].

## Running Pattern

~~Wait for fill~~

## Update Property

~~Wait for fill~~

[ObservableProperty tag]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/generators/observableproperty
[ObservableObject class]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject
[RelayCommand tag]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject