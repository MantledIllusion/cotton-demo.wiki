Handling query paramters in Vaadin requires extracting them from the Vaadin request.

Cotton offers a way of handling query parameters much simpler.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/04a_query_parameters) branch.**

# Handling query paramters

In the **_HomeView_** class, replace the buildUI() method with the following code:

```java
static final String BTN_COMPONENT_ID = "btn";
	
@RequiredQueryParam(value="name", valueCount=1, matcher="[A-Z][a-z]{1,9}", forced=true, defaultValues={"Visitor"})
private QueryParam param;

private Button b;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setSizeFull();
	
	this.b = new Button();
	reg.registerActiveComponent(BTN_COMPONENT_ID, this.b);
	layout.addComponent(this.b);
	layout.setComponentAlignment(this.b, Alignment.MIDDLE_CENTER);
		
	refreshBtnCaption();
		
	return layout;
}
	
void refreshBtnCaption() {
	this.b.setCaption("Welcome, "+this.param.getValue(0));
}
```

As you can see, getting access to a query paramter is as simple as creating a field of the type **_QueryParam_** and annotating it with **_@RequiredQueryParam_**.

The annotation requires the parameter's key to be set; all other attributes are optional.

In the example, we set a few attributes:
* "value=name": references the query parameter key "name"
* "valueCount=1": query paramters can have 1-n values, seperated by comma. The attribute sets the count to exactly 1.
* "matcher="\\D{2,10}": defines a regular expression every single of the query parameter values must match in order to be valid; if unvalid, an exception is thrown. Here, it must be a letter-only word with a capital first character.
* "forced=true": specifies that the query paramter has to be included in the request; if it isn't, the default values are set; if there are non, an exception is thrown.
* "defaultValues={"Visitor"}": defines that the query param has to be set to "Visitor" if it is missing.

We have also created a registered **_Button_** that displayes the query param's value, with a method for a **_Presenter_** to reset it. For click handling, first add ```@Presented(HomePresenter.class)``` to **_HomeView_**, then add this **_HomePresenter_** class:

```java
public class HomePresenter extends Presenter<HomeView> {
	
	private static final String[] SOME_NAMES = {"Julius", "Tammy", "Andre"};
	
	@RequiredQueryParam(value="name")
	private QueryParam param;

	@Listen(@ActiveComponent(HomeView.BTN_COMPONENT_ID))
	private void handleBtnClicked(ClickEvent event) {
		this.param.setValues(SOME_NAMES[(int) Math.round(Math.random()*2)]);
	}
	
	@Subscribe
	private void handleQueryParamChanged(NavigationEvent event) {
		if (event.getNavigationType() == NavigationType.QUERY_PARAM_CHANGE) {
			getView().refreshBtnCaption();
		}
	}
}
```

The **_Presenter_** also has the query param, but it does not need the rules; the **_HomeView_**'s query param does that already.

Instead, the **_HomePresenter_** listens for the click and sets the query param to a random value when it occurrs. 

Also, it subscribes for the **_NavigationEvent_** that is dispatched by the **_CottonUI_** on parameter change; the **_Presenter_** changing the query param after a click will trigger that event, but also when the user re-types the param in the browser URL. On change, we trigger the **_HomeView_** to refresh the **_Button_** caption.

If you now visit the **_HomeView_** without the query param, "Visitor" is automatically set. On click, it will be set to one of the random values.

Note that the validation of the param is always in place. If the **_Presenter_** would set the value to an invalid **_String_** an exception would be thrown just as when the user enters one.