The parameters XML files used for pipelined execution of PIA follow roughly the CTD (common tool description) XML schema. For each executed tool, a `<NODE>`-item is created with the name of the tool. This item contains several `<ITEM>`-tags with parameters.

Though in principle such a pipeline could be created by hand, we recommend the usage of KNIME to create parameter XML files.
