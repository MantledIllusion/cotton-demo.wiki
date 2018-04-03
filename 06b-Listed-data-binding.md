In the last tutorial we learned how to bind components in a model that consists only of _**DefiniteModelProperties**_. As soon as we want to bind to properties where one of that properties' parents is a **_ModelPropertyList_**, we obviously need to specify which of its elements we are binding on; this is what this tutorial is all about.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/06b_listed_data_binding) branch.**


# Listed Data Binding

As soon as models get bigger, you will sooner or later have a list of some POJO somewhere in your model's object hierarchy; or maybe the model itself is already a list of something.

In these cases we needed to specify an index to tell the **_ModelAccessor_** on which of that list's elements to bind.


## Creating the Model

But first, lets setup a model that has listed properties. As in the last tutorial, we add a new package _.../demo/model_ and add two model classes to it:

```java
public class Model {

	private List<SubObject> subObjects;

	public List<SubObject> getSubObjects() {
		return subObjects;
	}

	public void setSubObjects(List<SubObject> subObjects) {
		this.subObjects = subObjects;
	}
}
```

```java
public class SubObject {

	private String stringValue;

	public String getStringValue() {
		return stringValue;
	}

	public void setStringValue(String stringValue) {
		this.stringValue = stringValue;
	}
}
```


## Declaring the ModelProperties

This time the **_Model_** class has a **_List_** field of **_SubObject_** instances instead of a single instance, which changes the way the **_ModelProperties_** class declares the properties:

```java
public interface ModelProperties {

	public static final DefiniteModelProperty<Model, Model> MODEL = ModelProperty.rootChild("model");

	public static final ModelPropertyList<Model, SubObject> SUBOBJECTLIST = MODEL.registerChildList("subObjects",
			model -> model.getSubObjects(), (model, subObjects) -> model.setSubObjects(subObjects));

	public static final DefiniteModelProperty<Model, SubObject> SUBOBJECT = SUBOBJECTLIST
			.defineElementAsChild("subObject");

	public static final DefiniteModelProperty<Model, String> STRINGVALUE = SUBOBJECT.registerChild("stringValue",
			subObject -> subObject.getStringValue(), (subObject, stringValue) -> subObject.setStringValue(stringValue));
}
```

As you can see, the **_SUBOBJECTLIST_** is registed to its parent, the model, as a child list instead of a child. The **_SUBOBJECT_** is now the child of that list, not of the model anymore. Also it is declared by using **_defineElementAsChild()_** instead of some _register*()_ method; there is always exactely one child on a property list, no more, no less, so it is defined instead of registered, which can only be done once.


## Binding fields using Indeces

Again, we start with the **_Presenter_**. Add the following class to the package of **_HomeView_**:

```java
public class HomePresenter extends Presenter<HomeView> {

	@Inject(ModelContainer.DEFAULT_SINGLETON_ID)
	private ModelContainer<Model> container;
	
	@Process
	private void init() {
		Model model = new Model();
		model.setSubObjects(new ArrayList<>());
		
		SubObject zero = new SubObject();
		zero.setStringValue("zero");
		model.getSubObjects().add(zero);

		SubObject one = new SubObject();
		one.setStringValue("one");
		model.getSubObjects().add(one);
		
		this.container.setModel(model);
	}
	
	@Listen(@ActiveComponent(HomeView.INDEX_SELECT_COMPONENT_ID))
	private void handleIndexClicked(ValueChangeEvent<Integer> event) {
		getView().showForIndex(event.getValue());
	}
}
```

We inject ourselves the **_ModelContainer_** (by its default singletonId this time, because we will only have one anyway) and create an initializing method in which we set our model up.

We also create a method that allows us to trigger the presenter's view to show a specific index.

In **_HomeView_**, exchange the _buildUI()_ method with the following:

```java
static final String INDEX_SELECT_COMPONENT_ID = "indexSelect";

@Inject
private Injector injector;

private Panel indexPanel;
private IndexedView current;

@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	VerticalLayout layout = new VerticalLayout();
	layout.setSizeFull();

	RadioButtonGroup<Integer> buttonGroup = ComponentFactory.buildRadioButtonGroup();
	buttonGroup.setItems(0, 1);
	reg.registerActiveComponent(INDEX_SELECT_COMPONENT_ID, buttonGroup);
	layout.addComponent(buttonGroup);
	layout.setComponentAlignment(buttonGroup, Alignment.BOTTOM_CENTER);

	this.indexPanel = ComponentFactory.buildPanel(SizingPattern.ofUndefinedSize());
	layout.addComponent(this.indexPanel);
	layout.setComponentAlignment(this.indexPanel, Alignment.TOP_CENTER);
		
	return layout;
}

void showForIndex(int i) {
	if (this.current != null) {
		this.injector.destroy(this.current);
	}
	this.current = this.injector.instantiate(IndexedView.class,
			IndexContext.of(PropertyIndex.of(ModelProperties.SUBOBJECTLIST, i)).asSingleton());
	this.indexPanel.setContent(this.current);
}
```

We let Hura inject us one of its **_Injector_** instances. We also create a **_RadioButtonGroup_** to allow the user to switch between indeces. 

Then we add the method the presenter is calling upon index change: if we already have an IndexedView instance, we destroy it, then we use the **_Injector_** to inject a new one. We add an **_IndexContext_** instance as a singleton for injection, which contains the index to show as a **_PropertyIndex_** to _**ModelProperties**_.**SUBOBJECTLIST**.

No we create our **_IndexedView_**:

```java
public class IndexedView extends View {

	private static final long serialVersionUID = 1L;

	@Inject
	private ModelAccessor<Model> accessor;
	
	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		return this.accessor.bindTextFieldForProperty(ModelProperties.STRINGVALUE);
	}
}
```

It is very small; it gets an injected accessor and uses it to bind a **_TextField_** to **_ModelProperties_**._STRINGVALUE_.

You can now visit **_HomeView_** in a browser; upon clicking an index on the button group, you can use the bound textfield to edit the string value of that index. When you change the index, you can edit the other. When you switch back, you will see what you have edited.

But how does it work?

**_ModelAccessor_** needs to be injected, just like **_ModelContainer_**. During injection, it may receive an **_IndexContext_** instance as a singleton and if it does, all of its property access will automatically be indexed by that context.

Therefore, when **_HomeView_** injects _**IndexedView**_ with an **_IndexContext_** containing an index for _**ModelProperties**_.**SUBOBJECTLIST**, the **_ModelAccessor_** in _**IndexedView**_ will use that index to determine to which of the list's elements its **_TextField_** is bound.

All of that happens completely automatic, you do not have to do a thing. If you would not provide an index for the property, you would get an exception telling you that _**ModelProperties**_.**SUBOBJECTLIST** is unindexed. If you specify an index that does not exist in the list (like -1 or 2, which are both out of bounds), the **_TextField_** would simply become read only instead of creating an error.

Also note that **_IndexContexts_** are self-updating. If you would delete the index 0 in the model using the container, the container would inform all of its accessors to update their indeces if they are >0, so there is no need to reinject **_IndexView_** because of an index change.