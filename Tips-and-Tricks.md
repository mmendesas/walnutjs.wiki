### Parametrized Interaction

With this way of interaction, you can use one or more parameters in your locators value, leaving your interaction more dynamic. The example below will make it more clearer.

Example: Imagine that you has a page with a side bar with 3 menus with submenus, and you need to interact with those elements. After take a look at source code of this page, you decide to use the xpath type for your interaction.

//span[text()='Products']

When you go to the next interaction you realize that you will use the same type of interaction just by changing the text of the new menu.

//span[text()='Contacts']

If you look at those two locatos, both uses the xpath for interaction and the name of menu is the only thing that change, so in this case, the best way to interact is use parameters.

//span[text()='{0}']




