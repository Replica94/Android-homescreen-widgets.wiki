# Widgets

Widgets are an aspect of the phones home screen customization. They offer a quick view of an app's most important data and features from the home screen. Widgets can be moved across the panels on the home screen and resized to change the amount of information to be displayed. Widgets were originally released in Android 1.5 and were massively upgraded in 3.0 and 3.1

## Widget types

Widgets typically fall into four different categories: Information, Collection, Control and Hybrid widgets. Information widgets display important information elements from an app and track how that information changes over time. Collection widgets display a multitude of elements of the same type. Opening a single element gives its details for the user. Control widgets are used to display often used functions that the user can trigger without having to open the actual app. Hybrid widgets combine elements from the previous categories.

## Limitations

When designing a widget, there are a couple limitations that should be kept in mind. Because widgets live on the home screen the only available gestures are touch and vertical swipe. This also limits the available UI building blocks for widgets.

## Creating a widget

The basics needed to create a widget are: AppWidgetProviderInfo object, AppWidgetProvider class implementation and View layout. AppWidgetProviderInfo provides metadata for the widget and is defined in XML. The View layout defines the initial layout of the widget and is also defined in XML. The AppWidgetProvider class allows you to programmatically interface with the widget. Additionally an App widget configuration activity can be implemented. This activity allows the user to configure the widget when creating it.