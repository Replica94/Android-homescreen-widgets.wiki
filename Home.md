# Widgets

Widgets are an aspect of the phones home screen customization. They offer a quick view of an app's most important data and features from the home screen. Widgets can be moved across the panels on the home screen and resized to change the amount of information to be displayed. Widgets were originally released in Android 1.5 and were massively upgraded in 3.0 and 3.1

## Widget types

Widgets typically fall into four different categories: Information, Collection, Control and Hybrid widgets. Information widgets display important information elements from an app and track how that information changes over time. Collection widgets display a multitude of elements of the same type. Opening a single element gives its details for the user. Control widgets are used to display often used functions that the user can trigger without having to open the actual app. Hybrid widgets combine elements from the previous categories.

## Limitations

When designing a widget, there are a couple limitations that should be kept in mind. Because widgets live on the home screen the only available gestures are touch and vertical swipe. This also limits the available UI building blocks for widgets.

## Creating a widget

The basics needed to create a widget are: AppWidgetProviderInfo object, AppWidgetProvider class implementation and View layout. AppWidgetProviderInfo provides metadata for the widget and is defined in XML. The View layout defines the initial layout of the widget and is also defined in XML. The AppWidgetProvider class allows you to programmatically interface with the widget. Additionally an App widget configuration activity can be implemented. This activity allows the user to configure the widget when creating it.

## Collection widgets

Creating collection widgets are useful displaying lists of items. However, transmitting the data required via can be a pain.

You need to make your own

- RemoteViewsFactory, which constructs the individual views within the collection view
- RemoteViewsService, to provide the RemoteViewsFactory

Every app widget RemoteViews should have setRemoteAdapter with an intent pointing to your RemoteViewsService.class.

	Intent intent = new Intent(context, MyRemoteViewsService.class);
	//Something recommended by the Android developer guide for avoiding intent comparison errors
	intent.setData(Uri.parse(intent.toUri(Intent.URI_INTENT_SCHEME)));
	views.setRemoteAdapter(R.id.widget_list_view, intent);

Which upon creating the widget will instantiate a new RemoteViewsFactory via your own RemoteViewsService.

The RemoteViewsService is an interface with many functions, familiar to list adapter functions. The most important
function is the

	public RemoteViews getViewAt(int i)

which generates the individual list items. 

## Clicking collection widgets

OnClick handlers for individual collection items will become even more painful as you'll have to use PendingIntent templates and fill-in Intents.
The app widget RemoteViews list view should be given a pending intent template to provide the "template" for the onClick intent. In your RemoteViewsFactory
getViewAt you should add an fill-in onClick intent to the clickable element in the list. The extras of the fill-in intent will be transmitted into the
template intent to construct a full intent.


	//In AppWidgetProvider onUpdate
	//Set the template intent for the click
	Intent intent = new Intent(context, MyWidgetProvider.class);
	intent.setAction(CLICK_ACTION);
	intent.setData(Uri.parse(intent.toUri(Intent.URI_INTENT_SCHEME)));
	PendingIntent pendingIntent = PendingIntent.getBroadcast(context, 0, intent,
			PendingIntent.FLAG_UPDATE_CURRENT);
	views.setPendingIntentTemplate(R.id.widget_list_view, pendingIntent);

	...
	//In RemoteViewsFactory getViewAt
	remoteView.setRemoteAdapter
	Intent intent = new Intent();
	//Extras for the onClick intent
	intent.putExtra ...
	rv.setOnClickFillInIntent(R.id.widget_list_button, intent);
	