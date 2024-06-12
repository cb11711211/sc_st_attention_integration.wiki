Welcome to the sc_st_attention_integration wiki!

# Introduction
In wiki page, I would like to share some of my initial idea about how to integrate the data generated from two different modalities. Single-cell transcriptomic indicates the mRNA expression and spatial transcriptomics could measure the spatially resolved transcriptomics expression profile of the sample, and the resolution of the techniques determinds the minimum pattern and modules it detected. There is one important thing is that the gene expression profile generated from ST could detect less genes and the capturing rate of the ST is either less than scRNA-seq. Based on that, I believe that we could use expression profile from matched scRNA-seq to impute or augment the expression profile of ST, which is practical because most of ST experiments implement scRNA-seq in the same time for the target tissue. 

# Attention
In attention mechanism, the expression profile could be encoded as feature space and thus embedding into gene embedding, which is the input of the self-attention blocks. The QKV matrix will be multiplied by the gene-embedding.

# Graph Attention Networks
The graph attention mechanism is used to incorporate the neighbor node information, which means in the next layer the output of the current node as well as the neighbor node account for the input features.