## Parameterized Interaction

With this way of interaction, you can use one or more parameters in your locator's value, leaving your interaction more dynamic. The example below will make it clearer.

**Example**: Imagine that you have a page with a sidebar with three menus with submenus, and you need to interact with those elements. After taking a look at the source code of this page, you decide to use the **XPath** type for your interaction.

    //span[text()='Products']

When you go to the next interaction you realize that you will use the same type of interaction just by changing the text of the new menu.

    //span[text()='Contacts']

If you look at those two locations, both uses the XPath for interaction and the name of menu is the only thing that change, so in this case, the best way to interact is using `parameters`.

    //span[text()='{0}']


During the runtime, each param in locators value will be replaced by the param after colon mark.
  * locator-value: _**//span[text()='{0}']**_
  * sentence: When user clicks on _'MainSite-Menu:**Contacts**'_
  * The result is: `//span[text()='Contacts']`

If you use more than one parameter, split it by comma (,): 
  * locator-value: _**//table//tr[{0}]//td[{1}]**_
  * sentence: When user clicks on _'MainSite-Table:**1,2**'_
  * final value: `//table//tr[1]//td[2]`
