# **Appendix B: Composite validator example for Spring MVC**
CompositeValidator.java

```java
    import org.springframework.validation.Errors;
    import org.springframework.validation.Validator;

    /**
     * This validator will delegate each of it's child validators.
     */
    public class CompositeValidator implements Validator {

	private Validator[] validators;

	/**
	 * Will return true if this class is in the specified map.
	 */
	public boolean supports(final Class clazz) {
		for (Validator v : validators) {
			if (v.supports(clazz)) {
				return true;
			}
		}
		return false;
	}

	/**
	 * Validate the specified object using the validator registered for the
	 * object's class.
	 */
	public void validate(final Object obj, final Errors errors) {
		
		for (Validator v : validators) {
			if (v.supports(obj.getClass())) {
				v.validate(obj, errors);
			}
		}
	}
	
	public void setValidators(Validator[] validators) {
		this.validators = validators;
	}
    }
```

Spring Configuration file:

```xml
    <!--  application validator -->
    <bean id="saleValidator" class="org.springframework.webflow.samples.sellitem.SaleValidator"/>
	
    <!--  HDIV editable data validator -->
    <bean id="editableParameterValidator" class="org.hdiv.webflow.validator.EditableParameterValidator" />

    <!--  Composite validator: application validator(s) + HDIV validator -->
    <bean id="compositeValidator" class="org.springframework.webflow.samples.sellitem.CompositeValidator">
        <property name="validators">
            <list>
                <ref bean="saleValidator"/>
                <ref bean="editableParameterValidator"/>
            </list>
        </property>
    </bean>

    <!--  SWF’s FormAction -->
    <bean id="formAction" class="org.springframework.webflow.action.FormAction">
        ...
        <property name="validator">
            <ref bean="compositeValidator"/>
        </property>
    </bean>
```
