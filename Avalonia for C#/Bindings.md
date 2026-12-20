# Bindings

The Binding is an abstraction of MVVM relationship, that keep the bind of properties between view and view model.

A Binding's construct have three part, find source, define running pattern, and update properties.

## Find Source

The frist step in the construction of Bindings is to find the bindng source property.

In the XAML, the Binding's source have multiple format to express. You can use the Parameters -- `Path`, `Source`, `ElementName`, `RelativeSource` -- to set your `Binding` property source.

Every `Binding`'s source will be found in its `DataContext`. The `DataContext` is constructed by the `Control` that `Binding` in and the `DataType` of this view's `axaml`.

So, the frist step of finding Binding source is construct `DataContext` from the logical Control tree node of Binding's parent Control, from parent Control's branch to root node(the Window of this logical Control tree).

> ~~Image~~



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
> |private(Source Code)|public(Generate)|
> |:--:|:--:|
> |`_fieldName`|`FieldName`|
>
> And the tag `[RelayCommand]` meaning to generate two method to your class in compiling. One is private method `methodNameCommand`, another one is public method `MethodNameCommand`.
>
> |Source Code|private(Generate)|public(Generate)|
> |:--:|:--:|:--:|
> |`MethodName`|`methodNameCommand`|`MethodNameCommand`|
>
> You can learn more about Observable Property in [ObservableProperty tag] and [ObservableObject class].  
> Or learn more about RelayCommand in [RelayCommand tag].

## Running Pattern

## Update Property

[ObservableProperty tag]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/generators/observableproperty
[ObservableObject class]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject
[RelayCommand tag]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject