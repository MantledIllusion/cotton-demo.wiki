As seen in the previous example, **_Presenters_** are automatically and anonymously injected for a **_View_** on its demand. As a result, if a **_Presenter_** has to trigger another to do something, it cannot inject and call it - an event bus is needed.

Cotton has a central event bus that stays completely hidden from the developer; you don't need to handle it, Cotton will. Basically, it is a global singleton existing once per **_CottonUI_**. 

Every **_Presenter_** subscribes to it automatically; or to be specific, the **_Presenter_**'s super type **_EventBusSubscriber_** does, so when in need for subscriber to the event bus that does not present a **_View_**, extend **_EventBusSubscriber_**; the functionality is alike.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/03b_handling_bus_events) branch.**


# Handling event bus events

First, we need a **_View_** that actually causes a component event, which will then cause a **_BusEvent_** to be dispatched; so start with adding the following class to **_HomeView_**'s package:

```java
@Presented(ButtonSwitchPresenter.class)
public class ButtonSwitchView extends View {

	private static final long serialVersionUID = 1L;

	static final String BTN_COMPONENT_ID = "btn";
	
	@Property(ButtonSwitchPresenter.ID_PROPERTY_KEY)
	private String id;
	
	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		Button b = new Button("Switch "+this.id+"'s");
		reg.registerActiveComponent(BTN_COMPONENT_ID, b);
		return b;
	}
}
```

As you can see, the view just consists of a **_Button_** that is registered as an active component. Also, the **_ButtonSwitchView_** receives a property with the key "id", so we can inject the **_View_** multiple times while giving it the opportunity to distinguish itself.

We have already added _@Presented_ to **_ButtonSwitchView_**, so also add the **_ButtonSwitchPresenter_** class:

```java
public class ButtonSwitchPresenter extends Presenter<ButtonSwitchView> {

	static final String ID_PROPERTY_KEY = "id";
	
	private static final class SwitchEvent extends BusEvent {
		
		public SwitchEvent(String id) {
			super(ID_PROPERTY_KEY, id);
		}
	}
	
	@Property(ID_PROPERTY_KEY)
	private String id;
	
	@Listen(@ActiveComponent(ButtonSwitchView.BTN_COMPONENT_ID))
	private void handleBtnClicked(ClickEvent event) {
		dispatch(new SwitchEvent(this.id));
	}
	
	@Subscribe(isSelfObservant=false)
	private void handleSwitchEvent(SwitchEvent event) {
		if (event.equalProperty(ID_PROPERTY_KEY, this.id)) {
			getView().setEnabled(!getView().isEnabled());
		}
	}
}
```

Now this class is a little more complicated, so lets go over its features.

First, we obviously extend **_Presenter_** so we can hook it to its **_View_**; we have also added the same **_Property_** the **_ButtonSwitchView_** receives.

But we have also created a nested class called **_SwitchEvent_** that extends **_BusEvent_**; it receives a **_String_** id as constructor parameter. Inside the super class, this will create an event property. Every **_BusEvent_** carries a map of event properties that can help in situations where we need to distinguish in a event bus subscriber whether the event is actually meant for us.

Next there is the method _handleBtnClicked()_; upon **_Button_** click, it dispatches a new **_SwitchEvent_** instance to the event bus, using the **_ButtonSwitchPresenter_**'s id **_Property_**.

The last method is _handleSwitchEvent()_; it is annotated with _@Subscribe_, which tells the **_EventBusSubscriber_** super type that this method wants to be subscribed to the event bus. In the annotation, we have set the attribute "isSelfObservant" to false; Since the **_ButtonSwitchPresenter_** both listens to **_SwitchEvent_** and dispatches it, but we do not want it to react on its own events, we can instruct it to ignore them using the attribute. Inside the method, we check the incoming event whether its "id" property is set to the same id we have; only in this case, we switch enablement of our **_View_**. Note that if you have a static event property value to react on, you can add _@EventProperty_ annotations to _@Subscribe_ to auto-check them before even calling the method.

In conclusion, we have set up the following: when the button is clicked, the **_ButtonSwitchPresenter_** dispatches the **_SwitchEvent_** for other **_ButtonSwitchPresenter_** instances that have the same id.

Next we need to inject us some **_ButtonSwitchView_** instances; go into **_HomeView_** and replace its _buildUI()_ method with the following code:

```java
@Inject
private Injector injector;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();
		
	HorizontalLayout layout = new HorizontalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);
		
	layout.addComponent(this.injector.instantiate(ButtonSwitchView.class, Property.of(ButtonSwitchPresenter.ID_PROPERTY_KEY, "one")));
	layout.addComponent(this.injector.instantiate(ButtonSwitchView.class, Property.of(ButtonSwitchPresenter.ID_PROPERTY_KEY, "two")));
	layout.addComponent(this.injector.instantiate(ButtonSwitchView.class, Property.of(ButtonSwitchPresenter.ID_PROPERTY_KEY, "one")));
	layout.addComponent(this.injector.instantiate(ButtonSwitchView.class, Property.of(ButtonSwitchPresenter.ID_PROPERTY_KEY, "two")));
		
	return mainLayout;
}
```

We have injected ourselves an **_Injector_**; using it we inject 4 instances of **_ButtonSwitchView_**, alternating between "one" and "two" as **_Property_**.

Opening **_HomeView_** in a browser now, we will get 4 **_Buttons_**; every time one is pressed, the other one with the same id will switch its enablement.