### A brief background on metabolic models

Metabolic models are a powerful analytical tool for investigating the metabolic function of microbial organisms, and offer great promise as hypothesis generation tools for further understanding how microbes interact with their environment on a mechanistic level. They also offer a new lens through which to compare how different microbes may differ from one another at a functional/metabolic level rather than at a phylogenetic level (that is, differences in their evolutionary life history). These metabolic models can then be passed to tools that predict the specific flux values of different metabolites through the organism's predicted metabolism. 

These media prediction tools typically optimize for maximal growth, allowing for the determination of both the organism's overall growth rate as a function of its predicted metabolism and the desired amount of different external metabolites in the environmental space to support optimal growth. Furthermore, these tools enable the user to prescribe limitations to the media prediction process (for example, to test growth on a defined media). This framework offers the opportunity to design *in silico* nutrient limitation studies to examine how growth differs as the availability of different nutrients varies.

### Measuring metabolic sensitivity

To measure the sensitivity of different microbial organisms to the presence of certain metabolites, the set of metabolites present across all metabolic models first needs to be classified more broadly. *CarveWe* natively provides manually curated classifications for the set of metabolites from the models used in our study into 12 distinct metabolite classes. With some form of classification, each organism can then be grown in "replete" *in silico* conditions with access to maximal flux of all metabolites to establish baseline growth rates $\mu$ and the corresponding flux predictions for each metabolite. Once the baseline predicted flux is known for each organism, the flux of each metabolite class can then be sequentially reduced by a factor $f$ ranging from $(0,1)$ to mimic nutrient limited *in silico* conditions and the media prediction can be performed *de novo* Once this is done, the organism's sensitivity to metabolite class $n$ can be calculated according to the following equation:

```math
S = \dfrac{1}{f}\times\left( 1 - \dfrac{\mu_n}{\mu} \right)
```

where $f$ represents the proportion of reduction in flux from the nutrient replete media prediction and $\mu_n$ and $\mu$ represent the growth rate under limitation for metabolite class $n$ and under replete conditions, respectively. Multiplying by a factor of $1/f$ ensures that the values of $S$ always range from $[0,1]$ for any value $f$.

