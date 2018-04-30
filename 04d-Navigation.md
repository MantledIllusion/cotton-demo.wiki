Cotton supports mapping **_View_** types to URLs, so it's obvious it also supports navigation between them.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/04d_navigation) branch.**

# Navigation

Until now we had only the **_HomeView_** registered to an URL, but for navigation we need something to navigate to.

So add this class...

```
@Addressed("CottonDemo/Deep")
public class DeepView extends View {

	private static final long serialVersionUID = 1L;

	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		HorizontalLayout layout = new HorizontalLayout();
		layout.setSizeFull();
		
		Label label = new Label("That's deep.");
		layout.addComponent(label);
		layout.setComponentAlignment(label, Alignment.MIDDLE_CENTER);
		
		return layout;
	}
}
```

...and register it at the **_CottonDemoServlet_**:

```java
@Override
protected UrlResourceRegistry configure(TemporalCottonServletConfiguration config) {
	config.setPreserveOnRefresh(true);
		
	UrlResourceRegistry resourceRegistry = new UrlResourceRegistry();
	resourceRegistry.registerViewResource(HomeView.class);
	resourceRegistry.registerViewResource(DeepView.class);
	return resourceRegistry;
}
```

Also we have set preserve on refresh on the configuration. It's the configuration version of ```@PreserveOnRefresh``` a Vaadin annotation that allows reusing a Vaadin **_UI_** instance for the same session, even on refresh, navigation or similar.

As usual, replace the _buildUI()_ method of **_HomeView_** with this code:

```java
static final String BTN_COMPONENT_ID = "btn";

private CheckBox cb;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();
		
	HorizontalLayout layout = new HorizontalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);
		
	Button b = new Button("Deeper!");
	reg.registerActiveComponent(BTN_COMPONENT_ID, b);
	layout.addComponent(b);
		
	this.cb = new CheckBox("Deny navigation.");
	layout.addComponent(this.cb);
		
	return mainLayout;
}
	
boolean doDeny() {
	return this.cb.getValue();
}
```

**_HomeView_** now displays a registered **_Button_** for navigation, and a checkbox to deny any navigation happening. Also add ```@Presented(HomePresenter.class)``` and create the **_HomePresenter_**:

```java
public class HomePresenter extends Presenter<HomeView> {

	@Listen(@ActiveComponent(HomeView.BTN_COMPONENT_ID))
	private void handleBtnClicked(ClickEvent event) {
		WebEnv.navigateTo(NavigationTarget.of(DeepView.class));
	}
	
	@Subscribe
	private void handleNavigationAnnouncementEvent(NavigationAnnouncementEvent event) {
		if (getView().doDeny()) {
			event.decline();
			Notification.show("Nope! Denied.");
		}
	}
}
```

Upon click, the **_WebEnv_** is called for navigation; as target, we give our **_DeepView_** to **_NavigationTarget_**, which is able to retrieve the URL from the _@Addressed_ annotation.

Also note that we are reacting on **_NavigationAnnouncementEvent_** being thrown on the event bus. They are thrown every time when something triggers a navigation, but before it is executed; subscribers get the change to deny the navigation (for example because there is unsaved data in a **_View_**). In out example, we deny navigation when the **_CheckBox_** in the **_HomeView_** is marked.

When we now visit the **_HomeView_**, we can use the **_Button_** to navigate to **_DeepView_**; as long as the **_CheckBox_** is not marked. If it is, we cannot navigate; not by button, nor by the browser controls or entering the URL of **_DeepView_** by hand.