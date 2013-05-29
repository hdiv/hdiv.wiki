# **Appendix C: AJAX**

HDIV offers support for Ajax applications as well, securising these asynchronous requests to the server just as the rest of the requests.

***spring-mvc-showcase*** (https://github.com/hdiv/spring-mvc-showcase) shows an example of using Ajax with Hdiv.

There are different ways of using Ajax in an application.

## **1. Ajax with HTML output**

These type of requests have html as output and this html code is embedded in the DOM of the current page.

An example of this type of navigation can be seen in the spring-mvc-showcase application's tab navigation. These tabs (implemented using JQuery and UI tabs) update page's body using the html output of Ajax requests.

As the urls for Ajax requests are generated using `<c:url>` or `<spring:url>` tags they are already secured by Hdiv.

* https://github.com/hdiv/spring-mvc-showcase/blob/master/src/main/webapp/WEB-INF/views/home.jsp#L35

## **2. Ajax with Json output**

Hdiv uses Jsp tags in order to get values for non-editable fields. This is performed by integrating the taglibs from web frameworks. But if the output is rendered with Json then this information can't be obtained from the taglib because it is not executed. That's why the developer has to tell Hdiv which values are in the Json output.

The developer uses IDataComposer interface for this purpose:

```java
IDataComposer dataComposer = HDIVUtil.getDataComposer();
String confidentialValue = dataComposer.compose("suggestType", value, false);
```
A practical example is shown in this controller:

* https://github.com/hdiv/spring-mvc-showcase/blob/master/src/main/java/org/springframework/samples/mvc/partialform/PartialFormController.java#L84

In future versions of Hdiv this work will be done by the Json generator.

## **3 Partial update of the form**

When using Ajax requests in order to update a part of a form already rendered by the browser, for example, to add a new input field, it is necessary to send an extra parameter in the Ajax request:

```java
_MODIFY_HDIV_STATE_
```

This parameter must contain the identifier of the state of the form that is going to be updated.

Hdiv provides this value as a request attribute called 'hdivFormStateId', so it is very simple to add it:

```xml
<!-- 'hdivFormStateId' is a request scoped attribute with the state id of last form.
                It is automatically created by 'form:form' tag. -->
<c:url var="suggestTypeUrl" value="/partialform/suggest.json">
    <c:param name="_MODIFY_HDIV_STATE_" value="${hdivFormStateId}" />
</c:url>
```

In order to test this functionality check this page out:

* https://github.com/hdiv/spring-mvc-showcase/blob/master/src/main/webapp/WEB-INF/views/partialform.jsp#L103

This parameter tells Hdiv that a new state must not be created for the form. Instead of that it has to update the existing one.

### 3.1 RandomName

If **randomName** functionality is activated in hdiv-config.xml, '_MODIFY_HDIV_STATE_' parameter name is random too.
The random value is stored in 'modifyHDIVStateParameter' attibute. Usage example:
```xml
<c:url var="suggestTypeUrl" value="/partialform/suggest.json">
    <c:param name="${modifyHDIVStateParameter}" value="${hdivFormStateId}" />
</c:url>
```