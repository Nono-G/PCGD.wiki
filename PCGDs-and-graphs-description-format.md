The PCGDs and graphs must be described in a specific format described below. This is not the JSON format used by the visualizer, which is uncomfortable for human reading and writing). For concrete examples see the files `examples/graph` and `examples/pcgd`

In case of malformed PCGD description, the parser should produce error messages precise enough to guide you to correct it.
 
***
- Line jumps are separators,
- Any white space (including tabs) (on the same line) is optional, and you can put as much as you want of it anywhere,
- Everything after a comment mark on a line is ignored. default comment mark is "//" but you can change it in the Parser class,
- Begin and end marks can also be changed in the Parser class.
***
    graph:
	    v:	W1(19)
	    v:	W3(19)  //Comment like that
	    v:	G0(2)
	    v:	G2(2)
	    v:	G4(2)

	    e:	G0:1,W1:0
	    e:	W1:1,G2:0
	    e:	G2:1,W3:0
	    e:	W3:1,G4:0

	    v:	H1(10)
	    e:	H1:3,W3:3
    :endgraph
This is the description of a graph, it must start by "graph:" and end with ":endgraph", between these marks, lines can be :
- A vertex description "`v: VertexName (VertexState)`" where VertexName is a string, and VertexState an integer,
- An edge description "`e: VertexName1 : Port1 , VertexName2 : Port2`" where VertexName1&2 are strings, and Port1&2 are integers,
- Lines of the two kinds can be mixed, as long as a vertex used in an edge has been previously declared.
***
	subgraph:
	    v:	B(6)
	    v:	W(19)
	    v:	G(2)
		
	    e:	W:2,B:2
	    e:	W:1,G:0
	
	    s:	W:0
	    s:	G:1
	:endsubgraph
Subgraphs are described almost the same way, but begin and end marks are different and there is one additional kind of line : 
- A Semi-edge descrition `VertexName : Port` where VertexName is a string, and Port is an integer
***
	map:
	    (W:0)(G:1)
	    (G:1)(W:0)
	:endmap
Attachment maps are described this way. It must be a bijection over the semi edges of the corresponding subgraphs.
- One relation description `(AntecedentName : AntecedentPort )(ImageName : ImagePort)` where the names are strings and the ports are integers.
***
	dynamic:
		cycle:
			parts:
				subgraph:
					//
					//...
					//
				:endsubgraph
				subgraph:
					//
					//...
					//
				:endsubgraph
			:endparts
			attachments:
				map:
					//
					//...
					//
				:endmap
				map:
					//
					//...
					//
				:endmap
			:endattachments
		:endcycle
	:enddynamic
A dynamic is described on the same principle. You can make cycles as long as you want (but the number of parts and attachments must be the same) and put as many cycles as you want in a PCGD.
***
    dynamic:
        cycle:
            parts:
                subgraph:
                    v:  x(0)
                    s:  x:0
                :endsubgraph
                subgraph:
                    v:  fresh1(7) //    <---------
                    v:  fresh2(19)
                    v:  x(2)
    
                    s: fresh1:0
    
                    e:  fresh1:1,x:0
                    e:  x:1,fresh2:0
                :endsubgraph
            :endparts
            attachments:
                map:
                    (x:0)(fresh1:0)
                :endmap
                map:
                    (fresh1:0)(x:0)
                :endmap
            :endattachments
        :endcycle
    :enddynamic

To create some new vertices, use a vertex whose name contains `fresh`. This is a keyword and MUST NOT be used for any other purpose. The rest of the name is used to make difference between several new (fresh) vertices but will not have consequences on how the vertex will be named in the output graph. To assure that we can produce fresh names, the special suffix `newVertex` is used. This is also a keyword and MUST NOT be used in graph descriptions. Both keywords can easily be changed in the `Graph` class if needed.