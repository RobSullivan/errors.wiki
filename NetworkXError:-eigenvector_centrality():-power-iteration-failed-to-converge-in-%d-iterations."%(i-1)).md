In [9]: centrality = nx.eigenvector_centrality(EigG)
---------------------------------------------------------------------------
NetworkXError                             Traceback (most recent call last)
<ipython-input-9-9fc02f308976> in <module>()
----> 1 centrality = nx.eigenvector_centrality(EigG)

C:\Users\rsullivan\python_sandbox\reference_graph\Lib\site-packages\networkx\alg
orithms\centrality\eigenvector.py in eigenvector_centrality(G, max_iter, tol, ns
tart, weight)
    108
    109     raise nx.NetworkXError("""eigenvector_centrality():
--> 110 power iteration failed to converge in %d iterations."%(i+1))""")
    111
    112

NetworkXError: eigenvector_centrality():
power iteration failed to converge in %d iterations."%(i+1))
