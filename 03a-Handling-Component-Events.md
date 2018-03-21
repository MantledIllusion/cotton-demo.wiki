Cotton is relying on the MVP pattern, which stands for Model-View-Presenter. 

For the differences to the more common MVC pattern, hit Google; if you really want to know in-depth, do not rely on the first source you find only, as a lot of developers (probably including me) have their own view on how to define the differences.

In this tutorial, we will handle component events of a **_View_** in a **_Presenter_**; so we are focussing on the VP part of MVP.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/03a_handling_component_events) branch.**

# Listening to events of Vaadin components

In native Vaadin, you hook a listener to the component you want to listen to. Since the component is created in the **_View_** this means that even if you have a cleanly seperated **_Presenter_** for following MVP, your **_View_** would have to have in-depth knownledge of the **_Presenter_** that is going to present it - not clean.

For that reason, **_Presenter_** to **_View_** coupling is much more loose in Cotton.

But first for the **_View_**: Go into **_HomeView_** and replace the _buildUI()_ method with this:

```java
static final String BTN_COMPONENT_ID = "btn";
	
private Button b;
private int count = 0;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setSizeFull();
		
	this.b = new Button("Unpressed");
	reg.registerActiveComponent(BTN_COMPONENT_ID, this.b);
	layout.addComponent(b);
	layout.setComponentAlignment(b, Alignment.MIDDLE_CENTER);
		
	return layout;
}
	
void increment() {
	this.count++;
	this.b.setCaption("Pressed "+this.count+" time(s)");
}
```

We are doing some things at once here, so let me explain. First, we create a **_Button_** and nest it into the layout were the **_Label_** was before; but we also register it to the **_TemporalActiveComponentRegistry_** given to the _buildUI()_ method. This simple line registeres our button as an active component that can be identified by the static componentId "btn" we have defined statically.

We have also added the _increment()_ method, that increases an int we remember and then builds a new **_Button_** caption out of it.

A **_Presenter_** will now have to listen to the **_Button_** being clicked and call _increment()_ when it does, so lets implement one by adding a new class in **_HomeView_**'s package:

```java
public class HomePresenter extends Presenter<HomeView> {

	@Listen(@ActiveComponent(HomeView.BTN_COMPONENT_ID))
	private void handleBtnClicked(ClickEvent event) {
		getView().increment();
	}
}
```

There are a few remarkable things here.

First, we extend the **_Presenter_** class, where **_HomeView_** is the generic type. That enables us to define on **_Presenter_** side what type of **_View_** we are presenting; as a result, the **_getView()_** method returns exactly that **_View_** type.

Next we have added a method called _handleBtnClicked()_. Since it is annotated with _@Listen_, it is destined to listen to some active component of the **_Presenter_**'s **_View_**. We can define which component to listen to by giving the componentId of our button using _@ActiveComponent_. Note that we can add as many active components to listen to to the annotation as we want; if we specify no component in particular, we are even listening to all active components that are registered on the **_View_**.

Also have a look at the method's only parameter; **_ClickEvent_**, the event we want to react on. Again, we do not need to specify a specific event type here, but then the method would be called by absolutely every event the component fires; even on a **_Button_** those are many, like **_FocusEvent_** or similar; so you will most likely always specify the event type to listen to.

In the method, we call _getView()_ to receive our **_HomeView_** and to call _increment()_ on it.

Since we inject the **_View_** and the **_Presenter_** has to come with it automatically, we have to specify in the **_View_** that we want it to be presented. You can simply do so by adding this to the **_HomeView_** class:

```java
@Presented(HomePresenter.class)
```

When we startup and visit the **_HomeView_** now, it contains a **_Button_** changing its caption on every click, but how does it work?

Under the hood, when **_HomeView_** is injected, the _@Presented_ annotation will be recognized. As a result, the **_HomePresenter_** will be injected automatically and hooked to the view. The **_Presenter_** will then initialize itself by searching for _@Listen_ methods on itself and hooking them to the active components that were given to its **_View_**'s **_TemporalActiveComponentRegistry_**.