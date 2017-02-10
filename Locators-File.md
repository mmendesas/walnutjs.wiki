Inside your project, create a folder named **`locators`** and put a file **`*_locators.json`**

**/locators/demo_qaaut_locators.json**

    {
        "containers": [
            {
                "name": "Login",
                "locators": [
                    {
                        "key": "username",
                        "type": "model",
                        "value": "login.usuario"
                    },
                    {
                        "key": "password",
                        "type": "xpath",
                        "value": "//input[@placeholder='Senha']"
                    },
                    {
                        "key": "btnEntrar",
                        "type": "buttonText",
                        "value": "Entrar"
                    }
                ]
            },
            {
                "name": "Menu",
                "locators": [
                    {
                        "key": "Navigate",
                        "type": "p:linktext",
                        "value": "{0}"
                    },
                    {
                        "key": "SubMenu",
                        "type": "p:xpath",
                        "value": "(//span[text()='{0}'])[2]"
                    }
                ]
            }
        ]
    }