For your first test, create the feature files inside `/test/**` folders

    > demo-qaaut
       > test
          > feature
             > sample.feature
          > locators
             > demo_qaaut_locators.json
       > protractor.conf.js
       > package.json


Feature file: `sample.feature`

```gherkin
    Feature: First test with walnutjs

    Scenario Outline: Load Feature Variables
        Given user stores the value '<varValue>' in variable '<varName>'

        Examples: 
        | varName     | varValue                    |
        | "site_url"  | "http://www.google.com.br"  |
        | "site_user" | "marcio.mendes"             |
        | "site_pass" | "sednemm"                   |

    Scenario: I want to connect to login page
      Given user navigates to '${vars.site_url}'
       When user fills 'Login-username' by replacing text with '${vars.site_user}'
        And user fills 'Login-password' with '${vars.site_pass}'
       When user clicks on 'Login-btnEntrar'
        And user clicks on 'Menu-Navigate:[Imagens]'
        And user clicks on 'Menu-Navigate:[Mapas]'
```
    
To run your test just type the following in a command line:

    protractor protractor.conf.js