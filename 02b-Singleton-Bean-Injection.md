The idea of singletons in DI is simple: If we have beans that are automatically injected, why not give the possibility to name them, so you get the exact same instance when using the same name even in multiple injections.

This principle helps a lot in loose coupling to centralized features, but also helps keeping object count down to safe resources when injecting something potentially big but completely stateless that is meaningless to have around multiple times.

There are 2 types of singletons in Hura, which are sequence and global singletons. Both of them are identified by a **String** singletonId, but they are stored in and taken from completely seperated singleton bean pools.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/02b_singleton_bean_injection) branch.**


# Preperation

In HomeView, exchange the _buildUI()_ method with this:

```java
private VerticalLayout layout;

@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout mainLayout = new HorizontalLayout();
	mainLayout.setSizeFull();
	
	layout = new VerticalLayout();
	mainLayout.addComponent(layout);
	mainLayout.setComponentAlignment(layout, Alignment.MIDDLE_CENTER);
		
	// TODO add labels for singletons injected
	
	return mainLayout;
}
	
@Process(Phase.FINALIZE)
private void fillUI() {

}
```

Now we can add labels with the text of every singleton we inject into **_HomeView_** in the _fillUI()_ method. We need that extra method that will be called after injection, because we cannot start new injection sequences during the injection sequence that calls _buildUI()_. Of course, in a normal szenario, you would never fill a UI like this; you would inject directly needed beans in the parent injection sequence using ```@Inject```; this is just for demonstration purposes.

# Sequence Singletons

## Understanding Injection Sequences

An injection sequence is a traversing sequence of injections that automatically trigger each other from a root of manually calling an **_Injector_** once for a single instantiation. Every bean that gets injected during that call (regardless whether for an **@Inject** annotated field, constructor parameter or whatever) belongs to the same injection sequence, no matter how deep the injection of sub beans goes.

An injection sequence can have sub sequences as long as the parent sequence injects an **_Injector_**; any manual instantiation call to that **_Injector_** will be a sub sequence to the sequence that injected the **_Injector_**. 

Note that you cannot start a sub sequence on an injected **_Injector_** when the sequence that injected it is still running. If a manual injection has to be performed during a running injection sequence that has to be done inside the context of that very well sequence, use the **_TemporalInjectorCallback_**.

Due to their nature, injection sequences form a tree-like shape, the injection tree, with new branches forming at every manual instantiation call on an **_Injector_**.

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

In the _fillUI()_ method add to following:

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

The reason is that the injections into **_HomeView_** and **_BeanWithSequenceSingleton1_** are done during the same injection sequence, the one started when the **_HomeView_**'s URL is visited. Although being in different injection sequences, the injections of SINGLETON_ID_1 in both of the **_BeanWithSequenceSingleton1and2_** instances lead to the same singleton instance, as both of the sequences are sub sequences of the same parent sequence in which the singleton was introduced.

The injection of SINGLETON_ID_2 in the **_BeanWithSequenceSingleton1and2_** instances is different; at the moment of triggering both of their injection sequences, the singleton is not defined in their parent sequence, so it will be defined in both of these sequences downstream (but neither up nor across), so the singleton of one is not available to the other.

The feature of downstream sequence singleton availability comes in extremely handy when instantiating multiple instances of the same type at the same injector, where all of these instances need a singleton for themselves and their sub beans that cannot be accessed from outside. For example, you could instantiate 3 instances of the same address **_View_**, each with their own model singleton (a contact, a billing and a shipping address). Since every singleton is just shared between a single and its sub beans, no other one of the views would interfere with their address model; to be exact, they would not even be able to recognize these IS another model than their own.


## Sequence Singleton Predefinition

As being said at the end of last tutorial, injecting the same type multiple times while predefining a different singleton every time is a powerful tool, but how to we predefine sequence singletons?

In the previous tutorial they were created by Hura on demand during the injection sequences; when defining injection preconditions is needed, the one tool to use is the **_Blueprint_**.

In the **_HomeView_**'s _fillUI()_ method again, add:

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

Until now, we have only seen **_Injector_** instances that are injected themselves. That is normal, because the only injector instantiated manually is created once for every session. That injector is called the root **_Injector_**, as without being injected it has no parent **_Injector_**; it becomes the root of the whole injection tree.

That makes the root **_Injector_** special in a way that it holds the global singleton pool; a pool that is completely seperated from the sequence singleton pools that are created dynamically as the injection tree grows downstream with every instantiation call on an injected **_Injector_**. The global singleton pool is a pool whose singletons are available in every injection sequence of the whole tree; in fact, the sequence in which a global singleton was defined in has absolutely no effect on the singleton's availability at all.

Just as sequence singletons, global singletons can be instantiated on demand. Just note that when they are, they do have an injection sequence for their own that is no sub sequence of the running sequence, so no sequence singletons of can be taken over into their injection.

Alternatively, global singletons can be predefined in the moment the root **_Injector_** is created. Adding more global singletons to an existing root **_Injector_** later is not possible, as that would cause two injections that are triggered on the root injector at different times with absolutely the same preconditions to potentially have unequal results. 


## Injecting Global Singletons

Create a class **_GlobalSingleton_** in the package of **_HomeView_**:

```java
public class GlobalSingleton {
	
	static final String SINGLETON_ID_1 = "GlobalSingleton1";
	public static final String SINGLETON_ID_2 = "GlobalSingleton2";
	
	public final String id;
	
	@Construct
	private GlobalSingleton() {
		this("Constructed by injection");
	}

	public GlobalSingleton(String id) {
		this.id = id;
	}
}
```

The private no-args constructor is for on-demand injection, so it sets the id accordingly.

Then create the class **_BeanWithGlobalSingleton1_** in the same package:

```java
public class BeanWithGlobalSingleton1 {

	 @Global
	 @Inject(GlobalSingleton.SINGLETON_ID_1)
	 GlobalSingleton globalSingleton1;
}

```

By setting the _singletonMode_ attribute of the _@Inject_ annotation to global, we instruct Hura to take the singleton from the global singleton pool. 

The default mode for singletons is sequence, since sequence singletons are needed more often in frontend injection; in the typical n-layers deep view structure of a frontend, each layer downstream gets more specialized for a specific task. As a result, the demand for singletons only available to child views risies with every layer, so expecially in big frontends with lots of nested views and singletons the advantage of having sequence singletons as default is high.

This is especially true when you think of the tree like view structure as equivalent of the injection tree. Having global singletons as the default would require the developer to remind manually using the sequence mode over and over again in order not to break anything; singleton names like "model" seem to make sense, but are potentially dangerous since the probability of having another "model" named singleton in the global pool is much, much higher than having one in the sequence pool.

To continue, add these lines to **_HomeView_**'s _fillUI()_ method:

```java
BeanWithGlobalSingleton1 c = this.injector.instantiate(BeanWithGlobalSingleton1.class);
BeanWithGlobalSingleton1 d = this.injector.instantiate(BeanWithGlobalSingleton1.class);
layout.addComponent(new Label(
		"Global singleton1 # in manually injected bean c: " + System.identityHashCode(c.globalSingleton1)
				+ "; Global singleton1 # in manually injected bean d: "
				+ System.identityHashCode(d.globalSingleton1)));
```

You will see that altough the beans **c** and **d** where created in completely different injection sequences, the injected global singleton of each of them is the same.


## Global Singleton Predefinition

In the predefinition tutorial of sequence singletons we gave the sequence singletons to the **_Blueprint_** for injection to get our expected result. All singletons defined a **_Blueprint_**, in fact, are interpreted as sequence singletons. If it would be possible to define global singletons in a **_Blueprint_**, it could happen that an already injected bean with reference to that singleton would have a different instance than a second bean that was injected later using a **_Blueprint_** redefining the singleton, creating irreproducible behavior.

As being said before, global singletons can be predefined at the creation of the root injector. To do that, go to the **_CottonDemoServlet_** and add the following line to its _configure()_ method:

```java
config.registerPredefinables(Singleton.of(GlobalSingleton.SINGLETON_ID_2, new GlobalSingleton("globally defined!")));
```

We have now predefined the singleton globally for everything that is injected session's **_Injector_** as the injection tree's root (which is, as you know, everything). 

This is extremely helpful if you like to combine different DI systems together. For example, as we are using Spring Boot here, we could define a web service adapter singleton in the Spring Context that we **_@Autowire_** to our **_CottonDemoServlet_** and then predefine there as a global singleton for Hura. Spring would still be responsible for the singleton, but it would be available for Hura injected beans also.

You could also register autowired Spring beans as sequence singletons; you could implement a **_Blueprint_** template for every of your addressed views and make them Spring components. Then let Spring inject those templates into your **_CottonServlet_** where you add them to the **_UrlResourceRegistry_**. If you want a Spring bean for just one view as a sequence singleton, autowire it into the corresponding template and then create a define method for a Hura singleton that returns the bean.

Back to topic: create the class **_BeanWithGlobalSingleton2_** in **_HomeView_**'s package:

```java
public class BeanWithGlobalSingleton2 {

	@Global
	@Inject(GlobalSingleton.SINGLETON_ID_2)
	GlobalSingleton globalSingleton2;
}
```

At last, add these lines to **_HomeView_**:

```java
BeanWithGlobalSingleton2 e = this.injector.instantiate(BeanWithGlobalSingleton2.class);
layout.addComponent(new Label("The predefined Global singleton has the id '"+e.globalSingleton2.id+"'"));
```

If the global singleton 2 were not predefined, its id would have to be "Constructed by injection" as that is the only constructor Hura could use for its injection, but since it's predefined, it has the exact id we entered in the **_CottonDemoServlet_**.


# Final Words

The concept of singletons should not be new to experienced developers, but understanding how Hura's singleton pools work is a quite unique concept that might seem new.

Nonetheless, it is a concept that allows lots of flexibility inside Hura's injection sequence concept, so make sure to understand it the best you can; it can save you out of a lot of development dead-ends.