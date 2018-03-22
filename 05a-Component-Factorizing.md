As your application grows, you will need to create more and more Vaadin components for your UI.

Cotton has a **_ComponentFactory_** that can help you with building components while applying their options builder-style.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/05a_component_factorizing) branch.**


# Component Factorizing

First, we create a new localization resource file in the resources...

**text_eng.properties**
```java
textfield.caption.manual = A manually created <b>TextField</b>
textfield.caption.factorized = A factorized <b>TextField</b>
textfield.placeholder = Please enter...
textfield.description = Enter something!
```

... and configure it as a localization in the **_CottonDemoUI_**:

```java
configuration.registerLocalization("text", "properties", Charset.forName("UTF-8"), Locale.ENGLISH);
```

We also add **vaadin_logo.png** to the resources, a down scaled version of Vaadin's logo.

Then we go over to the HomeView and replace the _buildUI()_ method with this code:

```java
private static final Resource VAADIN_LOGO = new ClassResource("/vaadin_logo.png");
	
private static final OptionPattern<TextField> TEXTFIELD_PATTERN = OptionPattern.of(
	SizingPattern.withExactWidth(200).andExactHeight(30).build(),
	PresetPattern.forTextField().withMaxLength(10).withPlaceholder("textfield.placeholder").build(),
	NamingPattern.withCaption("textfield.caption.factorized", true).andDescription("textfield.description").build(),
	StylingPattern.withIcon(VAADIN_LOGO).andStyle(ValoTheme.TEXTFIELD_BORDERLESS).build());

@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = ComponentFactory.buildHorizontalLayout(SizingPattern.ofFullSize(),
		PresetPattern.forOrderedLayout().withAllGaps());
		
	// Manual
	TextField manualTextField = new TextField(WebEnv.localize("textfield.caption.manual"));
	manualTextField.setWidth(200, Unit.PIXELS);
	manualTextField.setHeight(30, Unit.PIXELS);
	manualTextField.setMaxLength(10);
	manualTextField.setPlaceholder(WebEnv.localize("textfield.placeholder"));
	manualTextField.setDescription(WebEnv.localize("textfield.description"));
	manualTextField.setCaptionAsHtml(true);
	manualTextField.setIcon(VAADIN_LOGO);
	manualTextField.addStyleName(ValoTheme.TEXTFIELD_BORDERLESS);

	layout.addComponent(manualTextField);
	layout.setComponentAlignment(manualTextField, Alignment.MIDDLE_CENTER);
		
	// Factorized
	TextField factorizedTextfield = ComponentFactory.buildTextField(TEXTFIELD_PATTERN);
	
	layout.addComponent(factorizedTextfield);
	layout.setComponentAlignment(factorizedTextfield, Alignment.MIDDLE_CENTER);

	return layout;
}
```

When visiting **_HomeView_**, it now shows 2 **_TextField_** components that are completely alike.

Looking at the code, they were created completely different. The manually created one was build using native Vaadin; we set in the constructor what we can, then we call setters on the component for every setting we want to configure.

The factorized one is made differently. First, all of the configuration is stored statically in an **_OptionPattern_**; the method **_OptionPattern_**._of_ allows combining a set of different patterns together. So we use the builders of multiple different pattern types to build several patterns that are than combined into one. Then we can apply it in the _buildUI()_ method by calling the **_ComponentFactory_** to build a **_TextField_** using the combined pattern.

The OptionPattern have several advantages over calling a **_Component_**'s setters:
* Less code lines
* Much configuration in one place
* Reusability of configuration
* Builders showing all options there are for a specific component type