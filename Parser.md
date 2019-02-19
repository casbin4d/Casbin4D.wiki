The `TModel` and `TPolicyManager` classes read the model and the policy files and parse the content. The parser creates an AST from the files. It generates a `NodeCollection` with the content of the files. The figure below represents the structure the parser implements.

![Node Collection](https://github.com/casbin4d/Casbin4D/blob/master/Images/Nodes.png)

If you want to retrieve the content of each node, use `toOutputString`