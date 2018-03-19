The idea of singletons in DI is simple: If we have beans that are automatically injected, why not give the possibility to name them, so you get the exact same instance when using the same name even in multiple injections.

This principle helps a lot in loose coupling to centralized features, but also helps keeping object count down to safe resources when injecting something potentially big but completely stateless that is meaningless to have around multiple times.

There are 2 types of singletons in Hura, which are sequence and global singletons. Both of them are identified by a **String** singletonId, but they are stored in and taken from completely seperated singleton bean pools.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/02b_singleton_bean_injection) branch.**


# Preperation

In HomeView, exchange the _buildUI()_ method with this:

```java
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();
	
	VerticalLayout layout = new VerticalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);
		
	// TODO add labels for singletons injected
	
	return mainLayout;
}
```

Now we can add labels with the text of every singleton we inject into **_HomeView_**.


# Sequence Singletons

## Understanding Injection Sequences

An injection sequence is a traversing sequence of injections that automatically trigger each other from a root of manually calling an **_Injector_** once for a single instantiation. Every bean that gets injected during that call (regardless whether for an **@Inject** annotated field, constructor parameter or whatever) belongs to the same injection sequence, no matter how deep the injection of sub beans goes.

An injection sequence can have sub sequences, when the parent sequence injects an **_Injector_**; any instantiation call to that **_Injector_** will be a sub sequence to the sequence that injected the **_Injector_**.

Note that if an injected **_Injector_** is called for instantiation during any running injection sequence (no matter if its the one that injected the **_Injector_** or not), that call still causes a sub sequence. If a manual injection has to be performed during a running injection sequence that has to be done inside that very well sequence, use the **_TemporalInjectorCallback_**.

Due to that nature, injection sequences form a tree-like shape, the injection tree, with new branches forming at every manual instantiation call on an **_Injector_**.

Sequence singletons are shared between all beans of the injection sequence they are introduced in and all of that sequence's sub sequences.


## Injecting Sequence Singletons

This tutorial will show how sequence singletons are distributed between different injection sequences.

First, create a class **_SequenceSingleton_** in the package of **_HomeView_**:

```java
public class SequenceSingleton {
	
	static final String SINGLETON_ID_1 = "SequenceSingleton1";
	static final String SINGLETON_ID_2 = "SequenceSingleton2";
}
```

Then create the 2 other classes **_BeanWithSequenceSingleton1_** and **_BeanWithSequenceSingleton1and2_** in the same package:

```java
public class BeanWithSequenceSingleton1 {

	 @Inject(SequenceSingleton.SINGLETON_ID_1)
	 SequenceSingleton sequenceSingleton1;
}
```
```java
public class BeanWithSequenceSingleton1and2 {

	 @Inject(SequenceSingleton.SINGLETON_ID_1)
	 SequenceSingleton sequenceSingleton1;

	 @Inject(SequenceSingleton.SINGLETON_ID_2)
	 SequenceSingleton sequenceSingleton2;
}
```

As you can see, the singletonIds are given to the _@Inject_ annotation; that defines the bean to inject as a singleton.

Now go into **_HomeView_** and inject a **_SequenceSingleton_** of SINGLETON_ID_1, a **_BeanWithSequenceSingleton1_** and an **_Injector_**:

```java
@Inject(SequenceSingleton.SINGLETON_ID_1)
private SequenceSingleton sequenceSingleton;
@Inject
private BeanWithSequenceSingleton1 bean;
	
@Inject
private Injector injector;
```

In the _buildUI()_ method add to following:

```java
layout.addComponent(new Label("Sequence singleton1 # in this view: " + System.identityHashCode(sequenceSingleton)
				+ "; Sequence singleton1 # in sub bean: " + System.identityHashCode(bean.sequenceSingleton1)));
		
BeanWithSequenceSingleton1and2 a = this.injector.instantiate(BeanWithSequenceSingleton1and2.class);
BeanWithSequenceSingleton1and2 b = this.injector.instantiate(BeanWithSequenceSingleton1and2.class);
layout.addComponent(new Label("Sequence singleton1 # in manually injected bean a: " + System.identityHashCode(a.sequenceSingleton1)
		+ "; Sequence singleton1 # in manually injected bean b: " + System.identityHashCode(b.sequenceSingleton1)));
layout.addComponent(new Label("Sequence singleton2 # in manually injected bean a: " + System.identityHashCode(a.sequenceSingleton2)
		+ "; Sequence singleton2 # in manually injected bean b: " + System.identityHashCode(b.sequenceSingleton2)));
```

If visiting the **_HomeView_** in the browser now, you will see that the singletons with SINGLETON_ID_1 all print the same system hash code; they are all the same instances, no matter whether they are injected into the **_HomeView_**, the **_HomeView_**'s direct sub bean of the type **_BeanWithSequenceSingleton1_** or into the manually injected instances of the type **_BeanWithSequenceSingleton1and2_**.

The reason is, that the injections into **_HomeView_** and **_BeanWithSequenceSingleton1_** are done during the same injection sequence, the one started by the **_CottonUI_** when the **_HomeView_**'s URL is visited. Although being in different injection sequences, the injections of SINGLETON_ID_1 in both of the **_BeanWithSequenceSingleton1and2_** instances lead to the same singleton instance, as both of the sequences are sub sequences of the same parent sequence in which the singleton was introduced.

The injection of SINGLETON_ID_2 in the **_BeanWithSequenceSingleton1and2_** instances is different; at the moment of triggering both of their injection sequences, the singleton is not defined in their parent sequence, so it will be defined in both of these sequences downstream, but not across, so the singleton of one is not available to the other.

The feature of downstream sequence singleton availability comes in extremely handy when instantiating multiple instances of the same type at the same injector, where all of these instances need a singleton for themselves and their sub beans that cannot be accessed from outside. For example, you could instantiate 3 instances of the same address **_View_**, each with their own model singleton (a contact, a billing and a shipping address). Since every singleton is just shared between a single and its sub beans, no other one of the views would interfere with their address model; to be exact, they would not even be able to recognize these IS another model than their own.


## Sequence Singleton Predefinition

As being said at the end of last tutorial, injecting the same type multiple times while predefining a different singleton every time is a powerful tool, but how to we predefine sequence singletons? as 

In the previous tutorial they were created by Hura on demand during the injection sequences; when defining injection preconditions is needed, the one tool to use is the **_Blueprint_**.

In the **_HomeView_**'s _buildUI()_ method again, add:

```java
SequenceSingleton singleton = new SequenceSingleton();
a = this.injector.instantiate(Blueprint.of(BeanWithSequenceSingleton1and2.class, Singleton.of(SequenceSingleton.SINGLETON_ID_2, singleton)));
b = this.injector.instantiate(Blueprint.of(BeanWithSequenceSingleton1and2.class, Singleton.of(SequenceSingleton.SINGLETON_ID_2, singleton)));
layout.addComponent(new Label("The manually created singleton # is: "+System.identityHashCode(singleton)));
layout.addComponent(new Label("Sequence singleton2 # in manually injected bean a2: " + System.identityHashCode(a.sequenceSingleton2)
		+ "; Sequence singleton2 # in manually injected bean b2: " + System.identityHashCode(b.sequenceSingleton2)));
```

When **_HomeView_** is now visited, the singleton of SINGLETON_ID_2 is the same in a2 and b2 as it is in the **_HomeView_** where it is instantiated manually.

The **_Blueprint_** class offers static methods to in-line creating **_Blueprint_** instances without having to implement a template; convenience methods for cases like this, when all you want to define is the type to inject and some predefinables.

The two **_Blueprint_** instances created on the go now define the singleton instance to inject on SINGLETON_ID_2, which frees Hura from needing to create them on the go.


# Global Singletons

## Understanding Globality

Until now, we have only seen **_Injector_** instances that are injected themselves. That is normal, because the only injector instantiated manually is owned by the **_CottonUI_**. That injector is called the root **_Injector_**, as without being injected it has no parent **_Injector_**; it becomes the root of the whole injection tree.

That makes the root **_Injector_** special in a way that it holds the global singleton pool; a pool that is completely seperated from the sequence singleton pools that are created dynamically as the injection tree grows downstream with every instantiation call on an injected **_Injector_**.

Global singletons have to be completely predefined in the moment the root **_Injector_** is created. Adding more global singletons to an existing root **_Injector_** is not possible, as that would cause two injections that are triggered on the root injector with absolutely the same preconditions to potentially have unequal results. Also, in contrary to sequence singletons, global singletons HAVE TO be predefined; they cannot be created on demand.


## Injecting Global Singletons

