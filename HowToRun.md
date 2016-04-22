# How to run instructions

## Analysis and studies code

To run the code use run.sh script: it automatically compiles the code and runs it.
The syntax is following:

```shell
$ ./run.sh --list # list available components
$ ./run.sh comp_name --help # print help about how to run a component with the name "comp_name"
$ ./run.sh comp_name [arg_1] ... [arg_N] # compile and run a component with the name "comp_name"
```

The component *comp_name* should be declared in the file "*comp_name.cxx*".
