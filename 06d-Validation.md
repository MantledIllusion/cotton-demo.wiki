Cotton features a two-stage validation: Input- and Propertyvalidation. This tutorial will show how both of them are set up on property bound fields.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/06d_validation) branch.**


# Validation


## Create a Model

As in the other model tutorials, add a package _.../demo/model_; then add this simple model class to it:

```java
public class Model {

	private Integer dividableBy3;
	private Integer dividableBy7;

	public Integer getDividableBy3() {
		return dividableBy3;
	}

	public void setDividableBy3(Integer dividableBy3) {
		this.dividableBy3 = dividableBy3;
	}

	public Integer getDividableBy7() {
		return dividableBy7;
	}

	public void setDividableBy7(Integer dividableBy7) {
		this.dividableBy7 = dividableBy7;
	}
}
```

We are not testing some complex model binding here, so two fields we can validate will be enough. Note that we have Integer fields though; conversion will be needed for binding them to the usual **_TextField_**.


## Setup the Model Properties

As we did before, add a **_ModelProperties_** class:

```java
public interface ModelProperties {

	public static final DefiniteModelProperty<Model, Model> MODEL = ModelProperty.rootChild("model");

	public static final DefiniteModelProperty<Model, Integer> DIVIDABLEBY3 = MODEL.registerChild("dividableBy3",
			model -> model.getDividableBy3(), (model, integer) -> model.setDividableBy3(integer));
	public static final DefiniteModelProperty<Model, Integer> DIVIDABLEBY7 = MODEL.registerChild("dividableBy7",
			model -> model.getDividableBy7(), (model, integer) -> model.setDividableBy7(integer));
}
```

Since the model is so simple, the properties are as well.


## Implement Input Validation

Now we can start implementing the first validation stage: input validation. As mentioned above, the properties we need to bind are integers, not strings, so we need to create a converter that also does the validation of denying non-integer **_String_** inputs.

Create a new package named _.../demo/validators_ and add the following class to it:

```java
public class StringToIntegerConverter implements Converter<String, Integer> {

	private static final String NULL = "null";
	private static final String NUMBER_REGEX = "\\d+";
	
	@Override
	public String toField(Integer value) {
		return value == null ? null : String.valueOf(value);
	}

	@Override
	public Integer toProperty(String value) {
		return value == null ? null : (value.equals(NULL) ? 0 : Integer.parseInt(value));
	}

	@Override
	public Collection<ValidationError> validateInput(String value) {
		List<ValidationError> errors = new ArrayList<>();
		if (value != null) {
			if (value.matches(NUMBER_REGEX)) {
				Long val = Long.parseLong(value);
				if (val > Integer.MAX_VALUE || val < Integer.MIN_VALUE) {
					errors.add(ValidationError.of("Number is to big for an Integer"));
				}
			} else if (value.equals(NULL)) {
				errors.add(ValidationError.of("Numbers should be written numerically.", ErrorLevel.WARNING));
			} else {
				errors.add(ValidationError.of("The given value is no parsable number."));
			}
		}
		return errors;
	}
}
```

Phew, this seems a lot, but its not that complicated.

First we implemented the **_toField()_** and **_toProperty()_** methods. Both of them check if the value given is null; if so, they return null. If not, they return a converted value. 

Noticed that we did not implement anything to prevent strings that are unparsable in the **_toProperty()_** method? We don't need to. What we need to do is create a **_ValidationError_** if that happens, so conversion is not triggered in the first place. To do this, we override the _validateInput()_ method which is **_InputValidator_** method default-implemented by **_Converter_** to not return any error at all.

The method may return 0->n errors, with 1 **_ErrorLevel_** >= **ERROR** type of error being enough to prevent the conversion. In this implementation, we first check that the input only consists of numbers. If it does, we also check that the number is not bigger than anything that fits into an **_Integer_**. If it's not numbers-only, we check whether the String input equals "null" (so the user wanted to write the number as a word), then we return a **_ErrorLevel_**.**WARNING** that numbers should be written in numeric fashion; since its only a warning its no ko-criteria that will prevent conversion, which is why **_toProperty()_** handles the input="null" case. If the input is neither numeric nor equals "null", we simple create an error that the input is not parsable.

Now its time to use the **_StringToIntegerConverter_**. Exchange the _buildUI()_ method in **_HomeView_** with this:

```java
private static final StringToIntegerConverter CONVERTER = new StringToIntegerConverter();
	
@Inject
private ModelAccessor<Model> accessor;
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	HorizontalLayout layout = new HorizontalLayout();
	layout.setSizeFull();
		
	HorizontalLayout compLayout = new HorizontalLayout();
	compLayout.setSizeUndefined();
	layout.addComponent(compLayout);
	layout.setComponentAlignment(compLayout, Alignment.MIDDLE_CENTER);
		
	compLayout.addComponent(this.accessor.bindTextFieldForProperty(ModelProperties.DIVIDABLEBY3, CONVERTER, NamingPattern.ofCaption("Dividable by 3")));
	compLayout.addComponent(this.accessor.bindTextFieldForProperty(ModelProperties.DIVIDABLEBY7, CONVERTER, NamingPattern.ofCaption("Dividable by 7")));

	return layout;
}
```

We use the converter twice, once for each of our **_Integer_** **_TextField_** bindings. Now add ```@Presented(HomePresenter.class)``` to **_HomeView_** and create this **_HomePresenter_**:

```java
public class HomePresenter extends Presenter<HomeView> {

	@Inject(ModelContainer.DEFAULT_SINGLETON_ID)
	private ModelContainer<Model> container;

	@Process
	private void init() {
		Model model = new Model();
		model.setDividableBy3(0);
		model.setDividableBy7(0);
		this.container.setModel(model);
	}
}
```

Thats already enough. If you visit **_HomeView_** now, you will see the two fields. If you type in a number, nothing will happen. Type in "null" and the warning will be displayed. Type in anything else and you will receive the error.


## Implement Property Validation

Now we want to create second stage validations that validate the input subjectively.

First, add these three classes to the validators package:

```java
public class DividableBy3Validator implements PropertyValidator<Model> {

	@Override
	public void validate(ModelHandler<Model> handler, ValidationErrorRegistry<Model> errorRegistry) {
		if (handler.getProperty(ModelProperties.DIVIDABLEBY3) % 3 != 0) {
			errorRegistry.addError("The value is not dividable by 3", ModelProperties.DIVIDABLEBY3);
		}
	}
}
```

```java
public class DividableBy7Validator implements PropertyValidator<Model> {

	@Override
	public void validate(ModelHandler<Model> handler, ValidationErrorRegistry<Model> errorRegistry) {
		if (handler.getProperty(ModelProperties.DIVIDABLEBY7) % 7 != 0) {
			errorRegistry.addError("The value is not dividable by 7", ModelProperties.DIVIDABLEBY7);
		}
	}
}
```

```java
@PreEvaluated({ @Prerequisite(DividableBy3Validator.class), @Prerequisite(DividableBy7Validator.class) })
public class SumOver17Validator implements PropertyValidator<Model> {

	@Override
	public void validate(ModelHandler<Model> handler, ValidationErrorRegistry<Model> errorRegistry) {
		int sum = handler.getProperty(ModelProperties.DIVIDABLEBY3) + handler.getProperty(ModelProperties.DIVIDABLEBY7);
		if (sum < 17) {
			errorRegistry.addError("The sum of both values is " + sum + ", which is < 17!", ModelProperties.DIVIDABLEBY3,
					ModelProperties.DIVIDABLEBY7);
		}
	}
}
```

The first two validators check that their properties' value is dividable by 3/7; if not, they add an error for the respective property. The third one checks that the sum of both properties is >=17; if not, it adds an error to both of them.

Also you might have noticed the ```@PreEvaluated``` annotation on **_SumOver17Validator_**. It instructs to execute the contained other validators first to make sure that it is safe to execute the annotated one. If one of the dividing-validators failes, **_SumOver17Validator_** is never executed.

Go into **_HomeView_** again and add:

```java
private static final StringToIntegerConverter CONVERTER = new StringToIntegerConverter();
	
@Override
protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
	...
		
	Button validate = new Button("Validate that sum is >= 17");
	reg.registerActiveComponent(VALIDATE_BTN_COMPONENT_ID, validate);
	compLayout.addComponent(validate);
	compLayout.setComponentAlignment(validate, Alignment.BOTTOM_LEFT);
		
	...
}
```

This button will trigger the second validation stage, so we will also need to adapt **_HomePresenter_**; add:

```java
private static final ValidationContext<Model> VALIDATIONCONTEXT = ValidationContext.of(DividableBy3Validator.class)
			.and(DividableBy7Validator.class).and(SumOver17Validator.class).build();

@Listen(@ActiveComponent(HomeView.VALIDATE_BTN_COMPONENT_ID))
private void handleValidateClick(ClickEvent event) {
	switch (this.container.validate(VALIDATIONCONTEXT)) {
	case VALID:
		Notification.show("Valid!");
		break;
	case WARNING:
		Notification.show("Some Warnings, but Valid!");
		break;
	case ERROR:
		Notification.show("Invalid!");
		break;
	}
}
```

As you can see we build a **_ValidationContext_** as our set of **_PropertyValidator_** implementations to apply. If the button is clicked, we use **_ModelContainer_**.**_validate()_** to apply the context and return the result.

If you visit **_HomeView_** again, all of the first stage's validations will still be in place. If they all validate successfully, pressing the **_Button_** will trigger the second stage validations. Note what happens if you set one field to "null" now: the warning will always be there, no matter if the other field has some unparsable value, is <17 or even if it is >=17 so the second stage validates successfully.