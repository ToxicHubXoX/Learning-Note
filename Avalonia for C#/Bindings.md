# Bindings

The Binding is an abstraction of MVVM relationship, that keep the bind of properties between view and view model.

A Binding's construct have three part, find source, define running pattern, and update properties.

## Find Source

The frist step in the construction of Bindings is to find the bindng source property.

In the XAML, the Binding's source have multiple format to express.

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
> [RelayCommand] public void CommandMethod() {...}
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
> |`methodName`|`methodNameCommand`|`MethodNameCommand`|
>
> You can learn more about Observable Property in [ObservableProperty tag] and [ObservableObject class].  
> Or learn more about RelayCommand in [RelayCommand tag].

## Running Pattern


[ObservableProperty tag]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/generators/observableproperty
[ObservableObject class]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject
[RelayCommand tag]: https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject