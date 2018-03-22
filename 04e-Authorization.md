Authorization for restricted content is a default task for applications that need to be handled sooner or later.

Cotton offers build in support for authorization by allowing the **_CottonUI_** to reference the currently logged in user which can then be checked for his rights.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/04e_authorization) branch.**


# View Restriction

Cotton is able to automatically restrict access per **_View_**, regardless of whether that **_View_** is an _@Addressed_ one or a nested sub **_View_**.

The first thing to do is creating a **_User_** that the **_CottonUI_** can check for rights when a restricted **_View_** is accessed, so add this class in the package of **_CottonDemoUI_**:

```java
public class DemoUser implements User {
	
	public static final String ACCESS_RIGHT_ID = "access_view_right";

	private final String name;
	private final Set<String> rights;
	
	public DemoUser(String name, String... rights) {
		this.name = name;
		this.rights = new HashSet<String>(Arrays.asList(rights));
	}
	
	public String getName() {
		return name;
	}

	public boolean hasRights(Set<String> rightIds) {
		return this.rights.containsAll(rightIds);
	}
}
```

The user holds a set of **_String_** right ids that identify the rights to have; the _hasRights()_ method is the one that will be called by the **_CottonUI_** to check several rights at once.

We have also statically defined the first right, which will later give access to a restricted **_View_**.

First, we need a **_LoginView_** implementation. When the user accesses a restricted **_View_** without being logged in (or to be specific: any 403 WebException is thrown during injection of a bean), the **_CottonUI_** will automatically show the **_LoginView_** to log the user in first. This is not needed to be used, but is a very useful convenience function, as a successful login will afterwards automatically trigger a foreward to the **_View_** that needed a user to be logged in.

We add this **_LoginMask_** class to the package of **_HomeView_**:

```java
@Presented(LoginPresenter.class)
public class LoginMask extends LoginView {

	private static final long serialVersionUID = 1L;

	static final String USR1_BTN_COMPONENT_ID = "usr1";
	static final String USR2_BTN_COMPONENT_ID = "usr2";
	
	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		VerticalLayout layout = new VerticalLayout();
		layout.setSizeFull();
		
		VerticalLayout btnLayout = new VerticalLayout();
		btnLayout.setSizeUndefined();
		layout.addComponent(btnLayout);
		layout.setComponentAlignment(btnLayout, Alignment.MIDDLE_CENTER);
		
		Button usr1 = new Button("Login user without sufficient rights");
		usr1.setData(new String[0]);
		reg.registerActiveComponent(USR1_BTN_COMPONENT_ID, usr1);
		btnLayout.addComponent(usr1);
		btnLayout.setComponentAlignment(usr1, Alignment.TOP_CENTER);
		
		Button usr2 = new Button("Login user with sufficient rights");
		usr2.setData(new String[] {DemoUser.ACCESS_RIGHT_ID});
		reg.registerActiveComponent(USR2_BTN_COMPONENT_ID, usr2);
		btnLayout.addComponent(usr2);
		btnLayout.setComponentAlignment(usr2, Alignment.TOP_CENTER);
		
		return layout;
	}
	
	void login(DemoUser user) {
		logInAndReturn(user);
	}
}
```

...and also its **_Presenter_**:

```java
public class LoginPresenter extends Presenter<LoginMask> {

	@Listen
	private void handleBtnClicked(ClickEvent event) {
		String[] rights = (String[]) event.getButton().getData();
		getView().login(new DemoUser(rights.length > 0 ? "Priviledged_User" : "Unpriviledged_User", rights));
	}
}
```

Of course that view is just for testing; it simply offers to **_Button_** to either log in a user that has the right to access restricted views or one that doesn't. Note that using _logInAndReturn()_ in **_LoginMask_** is needed for the forwarding to work.

Now we configure **_LoginMask_** at the **_CottonDemoUI_**:

```java
configuration.registerLoginView(Blueprint.of(LoginMask.class));
```

Before we write a **_View_** with restricted access, we should first write an abstract **_View_** + **_Presenter_** that can be extended by every **_View_** requiring a log in/out functionality in the upper right corner:

```java
abstract class AbstractUserView extends View {

	private static final long serialVersionUID = 1L;

	static final String USER_BTN_COMPONENT_ID = "userBtn";

	private Button b;

	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		VerticalLayout layout = new VerticalLayout();
		layout.setSizeFull();

		this.b = new Button();
		reg.registerActiveComponent(USER_BTN_COMPONENT_ID, b);
		layout.addComponent(this.b);
		layout.setExpandRatio(this.b, 0);
		layout.setComponentAlignment(this.b, Alignment.TOP_RIGHT);

		refreshUserBtnCaption();

		Component content = buildContent(reg);
		layout.addComponent(content);
		layout.setExpandRatio(content, 1);

		return layout;
	}

	void refreshUserBtnCaption() {
		this.b.setCaption(
				WebEnv.isLoggedIn() ? "Logout " + ((DemoUser) WebEnv.getLoggedInUser()).getName() : "No User: Login");
	}

	protected abstract Component buildContent(TemporalActiveComponentRegistry reg) throws Throwable;
}
```

```java
public abstract class AbstractUserPresenter<V extends AbstractUserView> extends Presenter<V> {

	@Listen(@ActiveComponent(AbstractUserView.USER_BTN_COMPONENT_ID))
	private void handleUserBtnClicked(ClickEvent event) {
		if (WebEnv.isLoggedIn()) {
			WebEnv.logOut();
		} else {
			WebEnv.showlogIn();
		}
	}
	
	@Subscribe
	private void handleUserChange(UserChangeEvent event) {
		getView().refreshUserBtnCaption();
	}
}
```

The classes just add a **_Button_** whose caption and function depend on whether an user is currently logged in. Note how we use **_WebEnv_** to check, get and log in/out users.

Now we can finally create a restricted view. Add **_RestrictedAccessView_**/**_RestrictedAccessPresenter_**:

```java
@Addressed(value="CottonDemo/RestrictedAccess")
@Restricted({DemoUser.ACCESS_RIGHT_ID})
@Presented(RestrictedAccessPresenter.class)
public class RestrictedAccessView extends AbstractUserView {

	private static final long serialVersionUID = 1L;
	
	static final String BTN_COMPONENT_ID = "btn";

	@Override
	protected Component buildContent(TemporalActiveComponentRegistry reg) throws Throwable {
		VerticalLayout layout = new VerticalLayout();
		layout.setSizeFull();
		
		Button b = new Button("Logout");
		reg.registerActiveComponent(BTN_COMPONENT_ID, b);
		layout.addComponent(b);
		layout.setComponentAlignment(b, Alignment.MIDDLE_CENTER);
		
		return layout;
	}
}
```

```java
public class RestrictedAccessPresenter extends AbstractUserPresenter<RestrictedAccessView> {

	@Listen(@ActiveComponent(RestrictedAccessView.BTN_COMPONENT_ID))
	private void handleBtnClicked(ClickEvent event) {
		WebEnv.logOut();
	}
}

```

As you can see, we simply added _@Restricted_ to the **_View_** and gave the name of the required right to it. When **_RestrictedAccessView_** is visited, the annotation will automatically cause a 403 **_WebException_** if no user or a user without its rights is logged in; in the first case, the **_CottonUI_** will automatically react with showing **_LoginMask_**.

Now add **_RestrictedAccessView_** to **_CottonDemoUI_**'s **_UrlResourceRegistry_**:

```java
URL_REGISTRY.registerViewResource(RestrictedAccessView.class);
```

We can now already access **_RestrictedAccessView_** per URL, but we want to navigate to it from **_HomeView_**, so we will change **_HomeView_** to extend **_AbstractUserView_**. Also we will replace its _buildUI()_ method with:

```java
static final String BTN_COMPONENT_ID = "btn";

@Override
protected Component buildContent(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setSizeFull();
		
	Button b = new Button("Navigate to restricted access");
	reg.registerActiveComponent(BTN_COMPONENT_ID, b);
	layout.addComponent(b);
	layout.setComponentAlignment(b, Alignment.MIDDLE_CENTER);
		
	return layout;
}
```

Then we create a **_HomePresenter_**, extending **_AbstractUserPresenter_**:

```java
public class HomePresenter extends AbstractUserPresenter<HomeView> {

	@Listen(@ActiveComponent(HomeView.BTN_COMPONENT_ID))
	private void handleBtnClick(ClickEvent event) {
		WebEnv.navigateTo(RestrictedAccessView.class);
	}
}
```

**_HomeView_** can now navigate to **_RestrictedAccessView_**.

Start up your server and navigate around. None the less whether you use URL, browser functions or the **_Button_** in **_HomeView_**; you will not be able to access **_RestrictedAccessView_** without loggin in as the priviledged user first. Not being logged in will cause in facing **_LoginMask_**, while being logged in with unpriviledged user will just cause a 403 **_WebException_**.

If you want, you could add an error handler for 403 errors that forwards you back to **_HomeView_**.