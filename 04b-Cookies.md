Using cookies is a simple yet powerful mechanism. User experience can benefit a lot from being greeted with the user's name or pre-setting certain functions to the user's last settings.

In native Vaadin, cookies can be accessed by using Vaadin's API, but writing is dependent on the mode Vaadin is running under. Alternatively, cookies can be accessed via JavaScript, which is a hassle.

Therefore, Cotton handles Cookies for you so you don't have to.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/04b_cookies) branch.**


# Handling Cookies

Handling cookies is a little similar to handling query parameters in Cotton.

First, replace the _buildUI()_ method of **_HomeView_** with the following code:

```java
static final String FIELD_COMPONENT_ID = "field";

@RequiredCookie(value = "freetext", forced = true, defaultValue = "default")
private Cookie cookie;

private TextField field;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setSizeFull();

	this.field = new TextField();
	reg.registerActiveComponent(FIELD_COMPONENT_ID, this.field);
	layout.addComponent(this.field);
	layout.setComponentAlignment(this.field, Alignment.MIDDLE_CENTER);

	refreshField();
		
	return layout;
}
	
void refreshField() {
	this.field.setValue(this.cookie.getValue());
}
```

Our cookie named "freetext" is forced to exist, so when the user navigates to **_HomeView_** and the cookie does not exist, it will be created using "default" as default value.

We set the value of the cookie to a registered **_TextField_** in a sperated method, so we can now add ```@Presented(HomePresenter.class)``` and create a **_HomePresenter_** class:

```java
public class HomePresenter extends Presenter<HomeView> {

	@RequiredCookie(value = "freetext")
	private Cookie cookie;

	@Listen(@ActiveComponent(HomeView.FIELD_COMPONENT_ID))
	private void handleValueChange(ValueChangeEvent<String> event) {
		this.cookie.setValue(event.getValue());
		getView().refreshField();
	}
}
```

On entering new text in the **_TextField_**, the cookie is immediately reset.

You can now refresh the page, open it in a new tab or even restart your server; the text you entered will always be what you have entered.