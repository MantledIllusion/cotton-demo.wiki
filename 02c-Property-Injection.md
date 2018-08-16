In addition to injecting classes, another useful feature is injecting **_String_** application properties.

Instead of having to use some static resource in your application that loads the properties on startup and that can be called, using injection for the properties as well has the advantage of yet another loose coupling.

In Hura, properties are handled like a mix of global and sequence singletons; they have to be predefined (in the root injector and blueprints), which enables them to be static and dynamically overridden for a new injection sequence at the same time.

That being said, properties in Hura should be seen as more than the usual application properties that hold configurable URLs or timeouts; it gives the possibility of injecting a bean multiple times using properties predefined differently in the **_Blueprint_**, with the result of the bean reacting differently every time. For example, you could implement an address view that offers additional fields for contact like phone and email, but these are only visible if the properties are set accordingly.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/02c_property_injection) branch.**


# Preperation

Instead of injecting the properties directly into **_HomeView_**, we will inject them into beans using an **_Injector_**; so add this to **_HomeView_**: 

```java
@Inject
private Injector injector;
```

Then exchange the _buildUI()_ method with this:

```java
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();

	VerticalLayout layout = new VerticalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);

	// TODO add labels for properties

	return mainLayout;
}
```

Now we can add labels with the text of every property we inject.


# Injecting Properties

In the package of **_HomeView_**, add this class:

```java
public class PropertiedBean {
	
	public static final String PROPERTY_KEY = "property.key";

	@Property(PROPERTY_KEY)
	@Matches("\\D+")
	@DefaultValue("default value")
	public String property;
}
```

As being said before, properties in Hura are simple Strings, so we just annotated a **_String_** field with _@Property_. The least thing we need in that annotation is the properties' key.

The matcher we have defined will validate that the properties' value matches the given regular expression; "\\D+" will only match on 1 or more non-numeric characters.

One of these three things can be configured to happen if a property is unset or the matcher does not match:

* If the property is not optional or there is no default value, an exception is thrown
* Else if there is a default value, then it is injected into the field. Note that the default value has to match the matcher as well!
* Else the property key is set to the field as the last possible fallback

For our tutorial, we will go with the default value.

Now go in the **_CottonDemoServlet_** and add the following line to the **_configure()_** method:

```java
configuration.registerPredefinables(Property.of(PropertiedBean.PROPERTY_KEY, "predefined value"));
```

Just as predefing singletons, properties for the root **_Injector_** can be defined on the configuration as well.

Last but not least, go to the **_HomeView_** and add the following property injections...

```java
@Inject
private PropertiedBean predefined;
@Inject
@Adjust(properties=@PropertyDef(key=PropertiedBean.PROPERTY_KEY, value="spontaneous value"))
private PropertiedBean spontaneous;
@Inject
@Adjust(properties=@PropertyDef(key=PropertiedBean.PROPERTY_KEY, value="0"))
private PropertiedBean nonMatching;
```

... and these lines in the _buildUI_ method:

```java
layout.addComponent(new Label("Predefined value: " + this.predefined.property));
layout.addComponent(new Label("Spontaneous value: " + this.spontaneous.property));
layout.addComponent(new Label("Non-matching value: " + this.nonMatching.property));
```

We have now added three labels that display differently injected properties:

The first one is a simple injection of the bean possessing the property without any additional adjustment; the bean will receive the property defined in the **_CottonDemoServlet_**.

The second one uses an adjustment to spontaneously override the property with a different value.

The third one also adjusts the property, but with the value "0" that does not match the non-numeric matcher of **_PropertiedBean_**; as a result, the default value will be set.