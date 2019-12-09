# Patterns

###Description
Na tej stronie zaprezentuję rozwiązanie organizacji kodów w strukturze katalogu **Patterns** zawierające podkatalogi
 o nazwach poszczególnych wzorców projektowych, w których znajdują się struktury rozwiązujące dany problem zgodnie z
  wzorcem.
  
Jeśli struktura projektu zawiera wiele funkcjonalności zbudowanych na wzorcach projektowych, często są one ze sob
ą odpowiednio powiązane, jednak sposób ułożenia ich w taki sposób pozwala szybko odnaleźć dany kod, jeśli programista
 kojarzy go z wzorcem projektowym 
 
 #### Abstract Factory
 
 ```javascript
export default class FormMaker {
    displayName = 'FormMaker';

    _receiver;
    _renderedFields;
    _formComponent;
    _formContext;
    _route = {
        config: {},
    };
    _form = {
        component: null,
        context: null,
        state: null,
    };

    constructor(receiver) {
        this._receiver = receiver;
    }

    makeForm = (formName) => {
        this._prepareForm(formName);
        this._receiver.config = this._prepareRouteConfig();
    };

    _prepare = {
        form: {
            component: () => {
                const formBuilder = new FormBuilder(this._form.context);
                const formDirector = new FormDirector(formBuilder);
                this._form.component = formDirector.createForm();
            },
            context: (formName) => {
                const resourceConfig = new ResourceConfig();
                const formConfig = resourceConfig.getFormConfig(formName);
                this._form.context = new FormContext(
                    {
                        form: formConfig,
                        render: {
                            fields: this._renderedFields,
                        },
                    },
                    this._receiver.options.props,
                    new FormState(formName, formConfig),
                );
            },
        },
        routeConfig: () => {
        },
    };

    _prepareForm = (formName) => {
        this._prepare.form.context(formName);
        this._prepare.form.state(formName);
        this._prepare.form.component();
    };

    _prepareRouteConfig = () => {
        if (this._form.context.config.form.decorator) {
            this._route.config[this._form.context.config.form.decorator] = {
                component: this._form.component,
            };
        } else {
            this._route.config.component = this._form.component;
        }
        return this._route.config;
    }

}
```