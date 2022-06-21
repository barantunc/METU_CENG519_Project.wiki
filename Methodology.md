## Trying to Implement the Known Algorithm

First of all, the example network and algorithm as given in
\"tutorialspoint.dev [@tutorialspoint]\" tried to be implemented in FHE
scheme for the project.

![graphhh](https://user-images.githubusercontent.com/35777786/174700770-46a58f85-d623-4eda-bcbe-f3bf6021efb6.png)

After many tries, it was concluded that an algorithm that calculates
longest path on a given cyclic network graph with only simple arithmetic
operations and vectors were not easy enough to be implemented in EVA in
project time.

## Implementation of FHE friendly algorithm

In order to solve the problem in a FHE network, a non-cyclic graph
decided to be used in this project.

Our code generates series of nodes connected to each other with randomly
generated path (edge) weight.

``` {.python language="Python"}
def generateGraph(n):
    ws = nx.path_graph(n)
    return ws
```

![graph_1655749433 477875](https://user-images.githubusercontent.com/35777786/174700679-53c58da7-e924-49df-8e48-2f36a504ad25.png)


\
Then this graph is converted to a python dictionary with the key format
of 'p' = pathWeight in order to be able to feed into EVA program.

``` {.python language="Python"}
def serializeGraphZeroOne(GG,vec_size):
    n = GG.size()
    print("n:",n)
    graphdict = {}
    g = []
    for nodeindex in range(n):
    
        weight = randrange(1,10)
        
        g.append(weight)  
        key = 'p_' + str(nodeindex)+ '_' + str(nodeindex+1)
        graphdict[key] = [weight,0] # EVA requires str:listoffloat
    # EVA vector size has to be large, if the vector representation of the graph is smaller, fill the eva vector with zeros
    for i in range(vec_size - n): 
        g.append(0.0)
    print(len(g))
    return g, graphdict
```

An example output dictionary result:

``` {.python language="Python"}
graphdict: {'p_0_1': [4, 0], 'p_1_2': [5, 0], 'p_2_3': [4, 0], 'p_3_4': [6, 0], 'p_4_5': [4, 0], 'p_5_6': [9, 0], 'p_6_7': [2, 0], 'p_7_8': [2, 0]}
```

Notice there is a 0 appended on each path weight vector because EVA
needs the input vector size to be power of 2. So a dummy 0 is added.

Then the built input dictionary fed to EVAProgramDriver:

``` {.python language="Python"}
grap_find_max_path_length = EvaProgramDriver("grap_find_max_path_length", vec_size=m,n=n)
    with grap_find_max_path_length:
        input = {'zero': Input('zero', is_encrypted=True)}
        for i in range(n):
            key = f"p_{i}_{i+1}"
            input[key] = Input(key)
        path_sum_left,path_sum_right = pathsumprogram(input, n ,start_node_index)
        Output('path_sum_left', path_sum_left)
        Output('path_sum_right', path_sum_right)
```

Using the given keys of EVA inputs, a function makes the summation to
both direction of starting node index.

``` {.python language="Python"}
def pathsumprogram(path,nodecount,start_node_index):
    matrix = np.zeros(shape=(1,2), dtype=Expr)
    sum_left = 0
    sum_right = 0
    print(range(start_node_index,nodecount,1))
    print(range(0,start_node_index,1))

    for path_index in range(start_node_index,nodecount-1,1):
        sum_right += path[f"p_{path_index}_{path_index+1}"]
    for path_index in range(0,start_node_index-1,1):
        sum_left += path[f"p_{path_index}_{path_index+1}"]
    return sum_left,sum_right
```

To visualize an example, lets say the starting node is 2. In Figure
[5]

![graph_1655749433_path](https://user-images.githubusercontent.com/35777786/174700734-f219282f-3d14-4aa5-b1fc-ee71a197beb1.jpg)

After the results are decrypted by the client, client-side can see if
either path length is longer than the given length k or not.
