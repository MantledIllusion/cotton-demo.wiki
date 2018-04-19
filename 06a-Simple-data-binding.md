Data binding was completely overhauled from Vaadin7 to Vaadin8.

Nonetheless, Cotton has its own way of handling data binding that integrates more smoothely into its MVP structure. It is based on [epiphy](https://github.com/MantledIllusion/epiphy), a small library that allows creating type and change safe propertyed model access.

This tutorial will give quick look on how to set up a model in epiphy and how to build components bound to such a model.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/06a_simple_data_binding) branch.**


# Simple data binding

As mentioned above, Cotton relies on epiphy's abilities when it comes to model access, so we will first create a simple model and then set up epiphy model properties for it.


## Creating the Model POJOs

We create a new package _.../demo/model_ and add these two classes to it:

```java
public class Model {

	private final String readOnly;
	private SubObject subObject;

	public Model(String readOnly) {
		this.readOnly = readOnly;
	}

	public SubObject getSubObject() {
		return subObject;
	}

	public String getReadOnly() {
		return readOnly;
	}

	public void setSubObject(SubObject subObject) {
		this.subObject = subObject;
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

As you can see, **_Model_** class has a final field **readOnly**, which will not be writeable. Also, the **_Model_** has a field of the other class **_SubObject_**, including getter and setter. **_SubObject_** itself has a **_String_** field, also with getter and setter.


## Declaring the Model Properties

A short excursion: In Vaadin7, we would have to get the **_SubObject_** instance out of a **_Model_** instance, put it into a **_FieldGroup_** and then use it to bind a **_TextField_** to the property name "stringValue". If the field's name or type ever changed, the binding would be destroyed without us even noticing at compile time. In Vaadin8, we would bind the **_TextField_** on the **_SubObject_** using the **_Binder_** and Java8 Lambdas (so we are absolutely type and name safe there), but we would still need to extract the **_SubObject_** instance out of the **_Model_** instance and give it to the **_Binder_** in order for it to actually work.

This is why Cotton uses epiphy: we can create a model with _n_ levels of sub objects and will still be able to bind directly on the model's root type.

So in the same directory, we add the following interface:

```java
public interface ModelProperties {

	public static final ReadOnlyModelProperty<Model, Model> MODEL = ModelProperty.rootChild("model");

	public static final ReadOnlyModelProperty<Model, String> READONLY = MODEL.registerChild("readOnly",
			model -> model.getReadOnly());

	public static final ModelProperty<Model, SubObject> SUBOBJECT = MODEL.registerChild("subObject",
			model -> model.getSubObject(), (model, subObject) -> model.setSubObject(subObject));

	public static final ModelProperty<Model, String> STRINGVALUE = SUBOBJECT.registerChild("stringValue",
			subObject -> subObject.getStringValue(), (subObject, stringValue) -> subObject.setStringValue(stringValue));
}
```

We are using an interface because our type **_ModelProperties_** is just used as a container for static declaration of our properties. The epiphy **_ModelProperties_** we are declaring here have 2 generic types:
* 1st: The model type, which declares the absolute root type of our model
* 2nd: The property type, which declares the type of the property we are declaring.

In the class, we first declare the property that also is the model's very root: the model itself. It has no parent, so we statically call **_ModelProperty_**._rootChild()_ (in fact we can statically call every property defining type; they all have the methods necessary to create a root property). Note that the **_String_** argument to the property defining the name is optional; we only need it if we want to find a property by its name later.

For the property **SUBOBJECT** we do not create the property statically again; instead, we register it as a child to our model's root property using **MODEL**._registerChild()_. To do that, we have to give a getter and a setter to the method that retrieve/write the property to it's parent, the model. We can do that by declaring some short Java8 Lambdas, and done.

In a very similar way, we register **STRINGVALUE** as a child to **SUBOBJECT**.

In the case of **READONLY**, we only define a getter; as a result, the returned property is a **_ReadOnlyModelProperty_**.

You might have noticed that the first generic argument of all 4 properties is always **Model**. The reason is that although the parent of the properties differ, the root model type is always the same. It has to be declared on each property so we can use all of the properties directly on that root type; this frees us of having to extract each properties' parent by hand before we can bind.


## Binding Components

Lets begin with a **Presenter** this time.

In the package of **_HomeView_**, add this class:

```java
public class HomePresenter extends Presenter<HomeView> {

	@Inject(HomeView.CONT_SINGLETON_ID)
	private ModelContainer<Model> container;
	
	private final Model model;
	
	@Construct
	public HomePresenter() {
		this.model = new Model("This is a read-only value");
		
		SubObject subObject = new SubObject();
		this.model.setSubObject(subObject);
		
		subObject.setStringValue("foobar");
	}
	
	@Listen(@ActiveComponent(HomeView.SWITCH_CB_COMPONENT_ID))
	private void handleSwitch(ValueChangeEvent<Boolean> event) {
		this.container.setModel(event.getValue() ? this.model : null);
	}
}
```

As you can see, we injected a **_ModelContainer_**. It simply is a bucket that either contains a model instance or does not. Additionally it has a lot of other useful features, but that's the stuff of other tutorials.

In the constructor we create a model instance to begin with.

We also create an event handling method that adds the model to the container or takes it from it again.

In the **_HomeView_**, add ```@Presented(HomePresenter.class)``` and then exchange the **_buildUI()_** method with the following:

```java
static final String CONT_SINGLETON_ID = "container";
static final String SWITCH_CB_COMPONENT_ID = "switchCb";
	
@Inject
@Adjust(mappings=@MappingDef(base=ModelContainer.DEFAULT_SINGLETON_ID, target=CONT_SINGLETON_ID))
private ModelAccessor<Model> accessor; 
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setMargin(false);
	layout.setSizeFull();
		
	TextField fieldR = this.accessor.bindTextFieldForProperty(ModelProperties.READONLY, NamingPattern.ofCaption("Field ReadOnly"));
	layout.addComponent(fieldR);
	layout.setComponentAlignment(fieldR, Alignment.MIDDLE_RIGHT);
	layout.setExpandRatio(fieldR, 1);
		
	TextField fieldA = this.accessor.bindTextFieldForProperty(ModelProperties.STRINGVALUE, NamingPattern.ofCaption("Field StringValue (A)"));
	layout.addComponent(fieldA);
	layout.setComponentAlignment(fieldA, Alignment.MIDDLE_CENTER);
	layout.setExpandRatio(fieldA, 0);
		
	TextField fieldB = this.accessor.bindTextFieldForProperty(ModelProperties.STRINGVALUE, NamingPattern.ofCaption("Field StringValue (B)"));
	layout.addComponent(fieldB);
	layout.setComponentAlignment(fieldB, Alignment.MIDDLE_CENTER);
	layout.setExpandRatio(fieldB, 0);
		
	CheckBox cb = ComponentFactory.buildCheckBox(NamingPattern.ofCaption("Switch model container placing"));
	reg.registerActiveComponent(SWITCH_CB_COMPONENT_ID, cb);
	layout.addComponent(cb);
	layout.setComponentAlignment(cb, Alignment.MIDDLE_LEFT);
	layout.setExpandRatio(cb, 1);
		
	return layout;
}
```

Have a look at the injected **_ModelAccessor_**. An accessor does not have an own model instance like a container does; an accessor has just a parent. The parent can either be a container or another accessor. When **_ModelAccessor_** is just injected (not extended in any way), the constructor used by Hura for injection will be a constructor that requires a **_ModelContainer_** with the singletonId **_ModelContainer_**.**DEFAULT_SINGLETON_ID**; we could have used that singletonId to inject the container in our **_HomePresenter_**, but if there are multiple containers in your application, your accessor could receive the wrong one, so we use Hura's ```@Adjust(mappings=@MappingDef(base=ModelContainer.DEFAULT_SINGLETON_ID, target=CONT_SINGLETON_ID))``` annotation to map the default container singletonId to an ID we can define.

This separation (**_ModelContainer_** in the **_Presenter_**, **_ModelAccessor_** in the **_View_**) refers to Cotton's MVP pattern, which cleanly separates the M as a third entity next to V and P. The **_Presenter_** is now able to control the model, while the **_View_**'s components will just be hooked onto it from accessor side.

In the _buildUI()_ method we use the accessor to bind a **_TextField_** to our **READONLY** property. Then we bind 2 **_TextField_**s to the same property: **_ModelProperties_**.**STRINGVALUE**. Then we build a **_CheckBox_** and register it as the active component that switches adding/removing the model to/from the container.

When we now visit **_HomeView_** in a browser, we will see the 3 empty fields and the unchecked box. We cannot write into the fields; the model is currently not set into the container, so there is nothing to get the values of the fields from or write them to. By clicking on the box, the presenter will add the model to the container; this will cause the fields to be filled with the value of their respective property. The field of the **_READONLY_** property is is automatically disabled, we cannot change the value using the component. But we can now write into the fields bound to **STRINGVALUE**; you will notice that changes made to each of them will be mirrored to the other, which is caused by the bi-directional binding mechanism. Another click on the box, the model will be taken from the container, the fields become unusable again. Another click, the model is in again, and the field's will display the value you had entered into the fields before unhooking the model.