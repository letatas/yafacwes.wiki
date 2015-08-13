### Preamble
CoreState file is a dump of the entire core state at a given time. Contents must contain enough data to load and create a new core with a state strictly identical from the core which it originated.

### v0.3 Format

v0.3 format is based on v0.2, allowing to set parameters to instructions and stack to execution vectors.

```
core_state ::= execution_vector { execution_vector } next_execution_vector core_state_matrix core_colors_matrix;
execution_vector ::= "EV:" number "," number "," direction "," number stack_items "\n";
direction ::= "N" | "E" | "S" | "W";
stack_items ::= ""
             |  stack_item { stack_item };
stack_item ::= "|" parametrized_value;
parametrized_value ::= number parameter;
parameter ::= ""
           |  "{" parameter_value "}";
parameter_value ::= position_parameter | position_parameter_array;
position_parameter ::= "(" number "," number ")";
position_parameter_array ::= "[" position_parameter { position_parameter_array_element } "]";
position_parameter_array_element ::= "," position_parameter;
next_execution_vector ::= "NEXT:" number "\n";
core_state_matrix ::= "-\n" core_state_line { core_state_line };
core_colors_matrix ::= "-\n" core_state_line { core_state_line };
core_state_line ::= parametrized_value { parametrized_value } "\n";
```

### v 0.2 Format

v 0.2 format is based on v 0.1, allowing to add instructionColor information to core state and to execution vectors.

```
core_state ::= execution_vector { execution_vector } next_execution_vector core_state_matrix core_colors_matrix;
execution_vector ::= "EV:" number "," number "," direction "," number "\n";
direction ::= "N" | "E" | "S" | "W";
next_execution_vector ::= "NEXT:" number "\n";
core_state_matrix ::= "-\n" core_state_line { core_state_line };
core_colors_matrix ::= "-\n" core_state_line { core_state_line };
core_state_line ::= number { number } "\n";
```
### v 0.1 Format

```
core_state ::= execution_vector { execution_vector } next_execution_vector core_state_matrix;
execution_vector ::= "EV:" number "," number "," direction "\n";
direction ::= "N" | "E" | "S" | "W";
next_execution_vector ::= "NEXT:" number "\n";
core_state_matrix ::= "-\n" core_state_line { core_state_line };
core_state_line ::= number { number } "\n";
```