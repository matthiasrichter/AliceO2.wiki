# useful cmake flags
## set specific build flags for for debugging per target
    set_Target_properties(myexeorlib PROPERTIES COMPILE_FLAGS "-O0 -g -ggdb")