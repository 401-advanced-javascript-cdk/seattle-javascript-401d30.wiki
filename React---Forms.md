It can be advantagous to create a custom template for each individual form component and a form container component.  This would allow quick and easy construction of any form with any number or types of fields, while retaining control of the form state and reducing deoendancy on external packages.  A common way of building form template components is to have each type of form field in separate components that receive data from props that define what each field is for. They can receive props for type, title, name, what to do on a specific action, etc.

Of course there are packages and libraries that make form creation seamless and easy as well.  One popular one is json-schema-form.  It uses a JSON object to define a structure to a form and automatically creates it for you.  It can be supplied with methods that can be performed when the form data is changed or submitted, and also a seperate object with the same structure as the schema which will pre-fill the fields on the form.

Deciding which approach to take on form creation is up to the developer, but it's important to remember that there are different approaches, and they each have their own specific use cases to keep in mind. 

