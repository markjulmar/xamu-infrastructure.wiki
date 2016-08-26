# Table of Contents

## Data Binding
* [NamedDataTemplateSelector](NamedDataTemplateSelector) - a `DataTemplateSelector` which uses the context type name to locate visual data templates.

## Behaviors
* [EventToCommandBehavior](EventToCommandBehavior) - used to handle a .NET event as a Command.
* [PickerBindBehavior](PickerBindBehavior) - used to data bind a `Picker` to a set of properties in a ViewModel.

## Controls
* [ItemsControl](ItemsControl) - a simple bindable template creator which will instantiate a set of `Label` elements or `DataTemplate` driven elements from a bound list. Similar to a `ListView`, but the produced content is not scrollable, nor does it provide any interactivity outside the generate content.

## Value Converters
* [DebugConverter](DebugConverter) - a value converter which outputs the `Convert` and `ConvertBack` to the debug console.
* [IntegerToBooleanConverter](IntegerToBooleanConverter) - a value converter which converts an integer value into a boolean.
* [NotBooleanConverter](NotBooleanConverter) - a value converter which flips the value of a boolean.
* [NullOrEmptyBooleanConverter](NullOrEmptyBooleanConverter) - a value converter which takes an object/string and turns it into a boolean.

## Collections
* [GroupedObservableCollection](GroupedObservableCollection) - used to hold observable grouped collections for `ListView`.
* [ObservableDictionary](ObservableDictionary) - a `Dictionary` which supports change notifications for bindings.
* [OptimizedObservableCollection](OptimizedObservableCollection) - an `ObservableCollection` which lets you disable change notifications for a brief period for mass updates.
* [RefreshingCollection](RefreshingCollection) - an `ObservableCollection` which supports asynchronous refreshing behavior.

## Extension methods
* [CollectionExtensions](CollectionExtensions) - a set of extension methods for collection/`IEnumerable` types.
* [ElementExtensions](ElementExtensions) - extension methods for Xamarin.Forms `Element` types.
* [ExceptionExtensions](ExceptionExtensions) - extension methods for processing `Exception` types.
* [TaskExtensions](TaskExtensions) - extension methods for `Task`.

## Markup Extensions
* [RelativeBindingContext](RelativeBindingContext) - simpler way to capture `BindingContext` from one element to another.