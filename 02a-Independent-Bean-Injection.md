This tutorial will show you how to get independent beans injected into your bean.

These techniques apply to singleton beans also, they are just written as independent bean tutorials so you only have one thing to care about while following the tutorials.

Independent beans are the default type of bean. They are instantiated, injected and life cycle handled. They are just not referenced by a singletonId. When only in need for a bean controlled by DI but only required in one place, use an independent bean.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/02a_independent_bean_injection) branch.**

# Preperation

In HomeView, exchange the _buildUI()_ method with this:

```java
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();

	HorizontalLayout layout = new HorizontalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);
		
	// TODO add labels to the layout
		
	return mainLayout;
}
```

Now we can add labels with the text of every bean we inject into **_HomeView_**.


# Injecting BeanTypeA: per public no-args constructor

Types with a public no-args constructor can be injected without predefening the type or marking that constructor for injection.

First, create a new class **_BeanTypeA_** in the package of **_HomeView_**:

```java
public class BeanTypeA {

	final String text = "A";
}
```

To inject a bean of that type, go into _**HomeView**_ and add:

```java
@Inject
private BeanTypeA a;
```

Then, add this line to the _buildUI()_ method:

```java
layout.addComponent(new Label(a.text));
```

When the **_HomeView_** is injected because the user navigates to it, the field **a** will be injected as well, using the public no-args constructor of **_BeanTypeA_**; at the moment when _buildUI()_ is called, that injection will already have finished, so **a** and its content is ready to be used.


# Injecting BeanTypeB: per private marked constructor

Types with non-visible constructors (such as private) can also be injected, if that constructor is marked with _@Construct_. This is required, because otherwise injection of types would be possible whose non-visible constructors are non-visible for a reason; because their developer intended not to use them.

Thinking the other way around, private constructors annotated with _@Construct_ are perfect to force a developer not to manually instantiate a type, but to inject it; for example if that type absolutely requires life cycle management.

To demonstrate this, create a new class **_BeanTypeB_** in the package of **_HomeView_**:

```java
public class BeanTypeB {

	final String text;
	
	@Construct
	private BeanTypeB() {
		this.text = "B";
	}
}
```

To inject a bean of that type, go into _**HomeView**_ and add:

```java
@Inject
private BeanTypeB b;
```

Then, add this line to the _buildUI()_ method:

```java
layout.addComponent(new Label(b.text));
```

When injecting **b**, Hura will find only a private constructor, but obviously intended to be used by injection, as it is marked as _@Construct_.


# Injecting BeanTypeC: per injectable parametered constructor

Sometimes a sub bean has to be injected at constructor invocation (for example if the sub bean is needed for the super constructor of an extended class).

Hura can use parametered constructors if all parameters are annotated with _@Inject_.

First create new class **_BeanTypeC_** in the package of **_HomeView_**:

```java
public class BeanTypeC {

	final String text = "C";
}
```

Then create a new class **_BeanWrapperC_** in the package of **_HomeView_**:

```java
public class BeanWrapperC {

	final BeanTypeC wrapped;
	
	public BeanWrapperC(@Inject BeanTypeC wrapped) {
		this.wrapped = wrapped;
	}
}
```

As you can see, **_BeanWrapperC_** requires an **_BeanTypeC_** instance to be injected as constructor parameter. To inject the wrapper, go into _**HomeView**_ and add:

```java
@Inject
private BeanWrapperC c;
```

Then, add this line to the _buildUI()_ method:

```java
layout.addComponent(new Label(c.wrapped.text));
```

Hura will detect the need to inject a **_BeanWrapperC_** instance into _**HomeView**_; upon analyzing constructors, the constructor with injectable **_BeanTypeC_** parameter will be the only one applicable, so the parameter will be injected, then the constructor called, then the wrapper injected into the view.


# Injecting BeanTypeD: per manual injection by type

There are situations when a sub bean is not needed upon injection of its parent bean, but later. 

For example, if a **_Presenter_** needs to open a dialog when a certain action happens on its view, the dialog needs to be injected into the **_Presenter_** as it requires life cycle management as well. But it should not be injected until the action occurrs for the first time, as the chance of the action never occurring might be high, so injecting it directly would cause unnecessary overhead.

Instead, the sub bean should be created on demand; the way to go in this case is Hura's **_Injector_**. An **_Injector_** is basically the bean factory that executes the injection; such an **_Injector_** is used by the **_CottonUI_** itself when it injects the **_View_** mapped to the URL a user visits.

First, create a new class **_BeanTypeD_** in the package of **_HomeView_**, that will be the bean type to manually inject:

```java
public class BeanTypeD {

	final String text = "D";
}
```

Then, let Hura inject an **_Injector_** into the **_HomeView_**:

```java
@Inject
private Injector injector;
```

It is important to note that the **_Injector_** is injected itself, not created by ```new()```; the reason is that the injector needs life cycle management itself, as it remembers the beans it created to enable their later destruction, so when **_HomeView_** is destroyed on navigating away, **_HomeView_**'s injector will be triggered to destroy everything it has been created as well.

Now add the following to the _buildUI()_ method:

```java
layout.addComponent(new Label(injector.instantiate(BeanTypeD.class).text));
```

As you can see, the **_Injector_** will be spontaneously called to instantiate a new instance of **_BeanTypeD_**, that is then directly used for its text.

At this point it is worth noting that if we remembered the instantiated **_BeanTypeD_** instance (for example by setting a field like 'currentDInstance' to it), we would be able to call the **_Injector_** at any time later to destruct the instance again, just as manually as it was created.


# Injecting BeanTypeE: per manual injection by blueprint

Giving the **_BeanTypeD_** class directly to the **_Injector_** for instantiation in the last tutorial was only a convenience method of **_Injector_**. Behind the scenes, **_Injector_** uses **_Blueprint_**s to instantiate beans.

To create a **_Blueprint_**, first create a new class **_BeanBlueprintE_** as a template in the package of **_HomeView_**:

```java
public class BeanBlueprintE implements TypedBlueprintTemplate<BeanTypeE> {

	@Override
	public Class<BeanTypeE> getRootType() {
		return BeanTypeE.class;
	}
}
```

As you can see, we used **_TypedBlueprintTemplate_** instead of the **_Blueprint_** class itself. The reason is that a **_Blueprint_** is not implemented, it is generated out of a template, because during the generation process all of the definitions in the template are parsed; for this example, we do not use any definition yet, instead we just return the bean type that should be instantiable out of the **_Blueprint_** in the _getRootType()_ method.

Next, we use the **_Blueprint_** in the _buildUI()_ method of the **_HomeView_**:

```java
layout.addComponent(new Label(injector.instantiate(Blueprint.from(new BeanBlueprintE())).text));
```

An instance of our template is generated into a **_Blueprint_**, that is then given to the **_Injector_** for instantiation. The instantiated **_BeanTypeE_** instance is then used for its text.



# Injecting BeanTypeF: per bean type allocation injection by blueprint

Using a **_Blueprint_** has the advantage of being able to define much more than just the bean type to instantiate; you could define singletons or properties, bind interface types to actually instantiable classes, etc.

As a matter of fact, instead of registering the **_HomeView_** class directly at the **_UrlResourceRegistry_**, we could as well define a **_Blueprint_** that does some additional defining for us.

First, create an interface **_BeanPlaceholder_** in the package of **_HomeView_**:

```java
public interface BeanPlaceholder {

	String getText();
}
```

To inject a bean of that interface type, go into _**HomeView**_ and add:

```java
@Inject
private BeanPlaceholder placeHolder;
```

Of course, Hura will not be able to inject that interface, as interfaces cannot be instantiated. But we can use **_Blueprint_** bean allocation definitions to let it know which implementation of the interface to use. To do that, create a class **_HomeViewBlueprint_** in the package of **_HomeView_**:

```java
public class HomeViewBlueprint implements TypedBlueprintTemplate<HomeView> {

	@Override
	public Class<HomeView> getRootType() {
		return HomeView.class;
	}

	@Define
	private BeanAllocation<BeanPlaceholder> define() {
		return BeanAllocation.allocateToType(BeanTypeF.class);
	}
}
```

Like in the example before, the _getRootType()_ method returns the class the **_Blueprint_** can be used to instantiate, but additionally, we added a method _define()_ (actually, it is completely irrelevant how it is named; it's only important that the method is annotated and returns a specific type).

When the template is parsed during **_Blueprint_** generation, the _define()_ method will be found by its _@Define_ annotation and invoked. When a defining method is found whose return type is **_BeanAllocation_**, then **_BeanAllocation_**'s generic type in the method's signature is used as the allocation type.

For the method in our template, it instructs the generated **_Blueprint_** to bind our interface **_BeanPlaceholder_** to the class **_BeanTypeF_**.

As a result, we can now register our template at the **_UrlResourceRegistry_** of the **_CottonDemoServlet_** instead of the **_HomeView_** class:

```java
@Override
protected UrlResourceRegistry configure(TemporalCottonServletConfiguration config) {
	UrlResourceRegistry resourceRegistry = new UrlResourceRegistry();
	resourceRegistry.registerViewResource(Blueprint.from(new HomeViewBlueprint()));
	return resourceRegistry;
}
```

When the **_HomeView_**'s URL is now visited, the **_Blueprint_** will be used for injection instead of the raw **_HomeView_** class. Upon injecting the view, the **_Injector_** will stumple open the annotated **_BeanPlaceholder_** interface, which it will be resolved using the defined type allocation to **_BeanTypeF_**, causing a **_BeanTypeF_** instance to be instantiated and injected into the view.


# Final words

Note that the injection techniques shown above are cleanly seperated into single tutorials, but they are completely compatible to be combined with each other.

You could instantiate a type A using a **_Blueprint_** generated out of a template for A, where A has a constructor requiring an injected bean implementing interface I, which is resolved using a bean allocation to the I implementing type B in A's template, while B has a private (but with _@Construct_ annotated) constructor.

Those techniques are not provided on Cotton, but by Hura, as it is the injection framework.