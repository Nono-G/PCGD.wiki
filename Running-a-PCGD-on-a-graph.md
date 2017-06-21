The goal of this simulator is to apply a PCGD to a graph, multiples times, and to output the resulting graph at each step. To do so, run the main method of the Main class with the following arguments : 

`java pcgd.Main GraphFileName PCGDFileName NbSteps [OutputDirectory]`
- `GraphFileName` being a path to a file containing a graph description (see the dedicated article)
- `PCGDFileName` being a path to a file containing a PCGD description (see the dedicated article)
- `NbSteps` being the number of times you want to run the PCGD on the graph (positive integer)/
- `OutputDirectory` being the path to a directory (ending or not with "/", this is added if necessary) where the output JSON files will be put. This parameter is optionnal and is default value is `graphs/`
***
A typical example : 

    nono@Nono-PC:~/PCGD$ java -cp out/production/PCGD pcgd.Main examples/graph examples/pcgd 100 visualizer/graphs/
    Step 0 :  ok
    Step 1 :  ok
    ...
    Step 99 :  ok
    Step 100 :  ok
    nono@Nono-PC:~/PCGD$ 