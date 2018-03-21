Localizing your website is a default task. Sure, Vaadin (and thus: Cotton) is mainly used for company internal RIA (Rich Internet Application); so the localizations are mostly your local language and English.

But still, localization goes hand in hand with using keys in the software while extracting the text to resources, which is always a good idea.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/04c_localization) branch.**


# Localization

First we need some files that contain our localizing key->value pairs. Create these files in src/main/resources:

text_eng.properties
```properties
welcome.message = Hello{0}
```

text_fra.properties
```properties
welcome.message = Bonjour{0}
```

We have now 2 localizing sources: one for english, once for french.

Now add this line to the _configure()_ method of the **_CottonDemoUI_**:

```java
configuration.registerLocalization("text", "properties", Charset.forName("UTF-8"), Locale.ENGLISH, Locale.FRENCH);
```

The files are now registered as resources. Note that resource files have to have exactly the same key set as their siblings of other languages; if not, Cotton will throw an exception.

Next, go to **_HomeView_** and replace the _buildUI()_ method with this code:

```java
static final String BTN_COMPONENT_ID = "btn";
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();
		
	VerticalLayout layout = new VerticalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);
		
	Label l = new Label(WebEnv.localize("welcome.message", ", dear Visitor!"));
	layout.addComponent(l);
	layout.setComponentAlignment(l, Alignment.TOP_CENTER);
		
	Button b = new Button(getOtherLocale().getDisplayName());
	reg.registerActiveComponent(BTN_COMPONENT_ID, b);
	layout.addComponent(b);
	layout.setComponentAlignment(b, Alignment.BOTTOM_CENTER);
		
	return mainLayout;
}
	
Locale getOtherLocale() {
	return WebEnv.getCurrentLocale().getISO3Language().equals(Locale.ENGLISH.getISO3Language()) ? Locale.FRENCH : Locale.ENGLISH;
}
```

The view now displays a greeting in a **_Label_** and shows a registred **_Button_** of the opposite language to switch them. Finally, add ```@Presented(HomePresenter.class)``` to the **_View_** to register the **_Presenter_** we now add:

```java
public class HomePresenter extends Presenter<HomeView> {

	@Listen(@ActiveComponent(HomeView.BTN_COMPONENT_ID))
	private void handleBtnClick(ClickEvent event) {
		WebEnv.setCurrentLocale(getView().getOtherLocale());
	}
}
```

The **_Presenter_** just switches the locale.

Note how we used **_WebEnv_** in both classes; it is a resource that gives static access to web environment functions of the current **_CottonUI_** instance.

When visiting **_HomeView_** now, it greets the user in english, because **_Locale.US_** is the default locale and we did not change it. Upon click, the query param "?lang=fra" is added to the URL, the page refreshes and now greets the user in french.