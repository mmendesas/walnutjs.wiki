
***
## Concatenate
* Used to concatenate list of params with pattern (param1|param2)

how to use: **concatenate(arg1|arg2)**

    example                |  result
    concatenate(test|451)  |  test451

* expression can be combined with other expressions →  `concatenate(cpf()|test) - 39703704855test`

***
## CPF
* Used to generate a valid CPF with or without format

how to use: **cpf()** or **cpf(f)**

    example   |  result
    cpf()     |  13224456247
    cpf(f)    |  132.244.562.47

***
## Math
* Used to make simple math operations

how to use: **math(num1|operator:type|num2)**
   - **num1** - first argument
   - **num2** - second argument
   - **operator** - used operator (add | sub | mul | div)
   - **type** - return data type ( i - integer, d - decimal)


    example   |  result
    cpf()     |  13224456247
    cpf(f)    |  132.244.562.47

