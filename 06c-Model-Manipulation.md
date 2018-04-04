We have already learned how Cotton can bind components to model properties and how changes done by the user are mirrored to the model by the binding automatically.

But Cotton can also mirror changes done to the model into the components as well; this is what this tutorial is about.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/06c_model_manipulation) branch.**


# Model Manipulation

In Vaadin, if a model's internal sub objects are changed programmatically, you can use the binder to simply update everything to make sure there is no outdated data in some component on the UI.

In Cotton, changes are mirrored automatically as long as the changes are made via the corresponding **_ModelContainer_**. This also has the advantage of being able to use the same model properties for changing that we already used for the binding.


## Creating the model

As in the other model tutorials, we create the package _.../demo/model/_ and place these 3 classes inside:

```java
public class Contact {

	private Person person;
	private Address address;

	public Person getPerson() {
		return person;
	}

	public void setPerson(Person person) {
		this.person = person;
	}

	public Address getAddress() {
		return address;
	}

	public void setAddress(Address address) {
		this.address = address;
	}
}
```

```java
public class Person {

	private String forename;
	private String middlename;
	private String surname;

	public String getForename() {
		return forename;
	}

	public void setForename(String forename) {
		this.forename = forename;
	}

	public String getMiddlename() {
		return middlename;
	}

	public void setMiddlename(String middlename) {
		this.middlename = middlename;
	}

	public String getSurname() {
		return surname;
	}

	public void setSurname(String surname) {
		this.surname = surname;
	}
}
```

```java
public class Address {

	private String street;
	private String housenr;
	private String city;

	public String getStreet() {
		return street;
	}

	public void setStreet(String street) {
		this.street = street;
	}

	public String getHousenr() {
		return housenr;
	}

	public void setHousenr(String housennr) {
		this.housenr = housennr;
	}

	public String getCity() {
		return city;
	}

	public void setCity(String city) {
		this.city = city;
	}
}
```


## Setting up the model properties

These model POJOs are pretty straight forward, so lets create the **_ModelProperties_** class:

public interface ModelProperties {

	public static final ModelPropertyList<List<Contact>, Contact> CONTACT_LIST = ModelProperty
			.rootChildList("contactList");

	public static final DefiniteModelProperty<List<Contact>, Contact> CONTACT = CONTACT_LIST
			.defineElementAsChild("contact");

	public static final DefiniteModelProperty<List<Contact>, Person> PERSON = CONTACT.registerChild("person",
			contact -> contact.getPerson(), (contact, person) -> contact.setPerson(person));
	public static final DefiniteModelProperty<List<Contact>, String> FORENAME = PERSON.registerChild("forename",
			person -> person.getForename(), (person, forename) -> person.setForename(forename));
	public static final DefiniteModelProperty<List<Contact>, String> MIDDLENAME = PERSON.registerChild("middlename",
			person -> person.getMiddlename(), (person, middlename) -> person.setMiddlename(middlename));
	public static final DefiniteModelProperty<List<Contact>, String> SURNAME = PERSON.registerChild("surname",
			person -> person.getSurname(), (person, surname) -> person.setSurname(surname));

	public static final DefiniteModelProperty<List<Contact>, Address> ADDRESS = CONTACT.registerChild("address",
			contact -> contact.getAddress(), (contact, address) -> contact.setAddress(address));
	public static final DefiniteModelProperty<List<Contact>, String> STREET = ADDRESS.registerChild("street",
			address -> address.getStreet(), (address, street) -> address.setStreet(street));
	public static final DefiniteModelProperty<List<Contact>, String> HOUSENR = ADDRESS.registerChild("housenr",
			address -> address.getHousenr(), (address, housenr) -> address.setHousenr(housenr));
	public static final DefiniteModelProperty<List<Contact>, String> CITY = ADDRESS.registerChild("city",
			address -> address.getCity(), (address, city) -> address.setCity(city));
}

As you can see, we did not use **_Contact_** as the model's root, but a list of **_Contact_**; we are using listed properties again.


## Manipulating the Model

This time we start with the view. Exchange the _buildUI()_ method with the following:

```java
static final String GRID_COMPONENT_ID = "grid";
static final String ADD_BTN_COMPONENT_ID = "add";
static final String RENAME_BTN_COMPONENT_ID = "rename";
static final String DELETE_BTN_COMPONENT_ID = "delete";
	
@Inject
private ModelAccessor<List<Contact>> accessor;
	
private BindableGrid<Contact, List<Contact>> grid;
private Button add;
private Button rename;
private Button delete;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setSizeFull();
		
	VerticalLayout gridLayout = new VerticalLayout();
	gridLayout.setSizeUndefined();
	layout.addComponent(gridLayout);
	layout.setComponentAlignment(gridLayout, Alignment.MIDDLE_CENTER);
		
	this.grid = this.accessor.bindGridForProperty(ModelProperties.CONTACT_LIST, SizingPattern.ofExactSize(800, 250));
	this.grid.addColumn(ModelProperties.FORENAME);
	this.grid.addColumn(ModelProperties.MIDDLENAME);
	this.grid.addColumn(ModelProperties.SURNAME);
	this.grid.addColumn(ModelProperties.STREET);
	this.grid.addColumn(ModelProperties.HOUSENR);
	this.grid.addColumn(ModelProperties.CITY);
	reg.registerActiveComponent(GRID_COMPONENT_ID, this.grid);
	gridLayout.addComponent(this.grid);
		
	HorizontalLayout btnLayout = new HorizontalLayout();
	btnLayout.setSizeUndefined();
	gridLayout.addComponent(btnLayout);
		
	this.add = new Button("Add random");
	reg.registerActiveComponent(ADD_BTN_COMPONENT_ID, this.add);
	btnLayout.addComponent(this.add);
		
	this.rename = new Button("Rename selected");
	reg.registerActiveComponent(RENAME_BTN_COMPONENT_ID, this.rename);
	btnLayout.addComponent(this.rename);
		
	this.delete = new Button("Delete selected");
	reg.registerActiveComponent(DELETE_BTN_COMPONENT_ID, this.delete);
	btnLayout.addComponent(this.delete);
		
	return layout;
}
	
int getSelectedIndex() {
	return this.grid.getSelectedIndex();
}
	
void refreshBtnEnablement() {
	this.rename.setEnabled(this.grid.getSelectedIndex() != null);
	this.delete.setEnabled(this.grid.getSelectedIndex() != null);
}
```

We bind a whole **_Grid_** to the model's root list of **_Contact_** instances, so every **_Contact_** is displayed as a row. Since all of the properties we want to display in our columns are of type **_String_**, we do not need to specify a renderer or anything.

We also create three buttons for adding, renaming and deleting items from the contact list and a method that refreshed their enablement.

Now we can add ```@Presented(HomePresenter.class)``` to **_HomeView_** and create the **_HomePresenter_** class:

```java
public class HomePresenter extends Presenter<HomeView> {

	private static final String[] EXCHANGE_MIDDLE_NAMES = {"\"Voldekiller\"", "\"Seeker\"", "\"Redhead-Fan\"", "\"Dumble-Darling\"", "\"Undesireable#1\""};
	
	private static Contact createNew() {
		Contact hp = new Contact();
		
		Person hp_p = new Person();
		hp.setPerson(hp_p);
		hp_p.setForename("Harry");
		hp_p.setMiddlename("James");
		hp_p.setSurname("Potter");
		
		Address hp_a = new Address();
		hp.setAddress(hp_a);
		hp_a.setStreet("Privet Drive");
		hp_a.setHousenr("4");
		hp_a.setCity("Little Whinging");
		
		return hp;
	}
	
	@Inject(ModelContainer.DEFAULT_SINGLETON_ID)
	private ModelContainer<List<Contact>> container;
	
	@Process
	private void init() {
		this.container.setModel(new ArrayList<>(Arrays.asList(createNew())));
		getView().refreshBtnEnablement();
	}
	
	@Listen(@ActiveComponent(HomeView.GRID_COMPONENT_ID))
	private void handleItemSelected(BindableTableSelectionEvent<Contact> event) {
		getView().refreshBtnEnablement();
	}
	
	@Listen(@ActiveComponent(HomeView.ADD_BTN_COMPONENT_ID))
	private void handleAddBtnClicked(ClickEvent event) {
		this.container.addProperty(ModelProperties.CONTACT_LIST, createNew());
	}
	
	@Listen(@ActiveComponent(HomeView.RENAME_BTN_COMPONENT_ID))
	private void handleRenameBtnClicked(ClickEvent event) {
		String middlename = EXCHANGE_MIDDLE_NAMES[(int) Math.round(Math.random()*(EXCHANGE_MIDDLE_NAMES.length-1))];
		this.container.setProperty(ModelProperties.MIDDLENAME, middlename, getSelectedIdxContext());
	}
	
	@Listen(@ActiveComponent(HomeView.DELETE_BTN_COMPONENT_ID))
	private void handleDeleteBtnClicked(ClickEvent event) {
		this.container.removeProperty(ModelProperties.CONTACT_LIST, getSelectedIdxContext());
	}
	
	private IndexContext getSelectedIdxContext() {
		return IndexContext.of(PropertyIndex.of(ModelProperties.CONTACT_LIST, getView().getSelectedIndex()));
	}
}
```

The presenter does a lot of stuff, so let me explain.

First he offers a static method that builds a new **_Contact_** instance, also some middle names to exchange the original one with.

Secondly we created methods for initializing the model and view, including a method that refreshes button enablement whenever the **_Grid_**'s selection changes.

At last, we define three methods, one for each of our buttons. This is where the model manipulation happens; we add new contacts and set the middlename or remove existing contacts, all by property on the **_ModelContainer_**. Note: this would work on a **_ModelAccessor_** as well if we had one.

You can now visit **_HomeView_** in a browser. It shows our **_Grid_** and as soon as anything in the model changes, the **_Grid_**'s content does as well, without us having to call some refreshing method or something similar. Just as with bi-directional binding, changes to the model are mirrored to anything bound to it.