## Welcome to the wiki of the ATiOmics of Metabolome and Microbiome!

The Analytical Toolkit for Integrative 'Omics (ATiOmics) of Metabolome and Microbiome, or ATiOmics-MM, were developed for integrating and analyzing high dimensional microbiome and metabolome data encountered in areas of medicine and biomedical researches. The toolkit include ordination analysis, difference analysis, association analysis and machine learning.

## Tutorial
### 1. File format
   * Metabolome file: A tab-separated file with rows of taxon (full taxonomy information, such as "Bacteria;Actinobacteria;Actinobacteria;Actinomycetales;Corynebacteriaceae;Corynebacterium") and columns of samples ("sample_ID"). The data can be relative abundance or reads count. Example: the file "[metabolome_data.txt](https://github.com/xiangjut/ATiOmics/blob/master/metabolome_data.txt)" .
   * Microbiome file: A tab-separated file with rows of metabolites (full pathway information, such as "Lipid;Fatty Acid, Branched;15-methylpalmitate") and columns of samples ("sample_ID"). Example: the file "[microbiome_data.txt](https://github.com/xiangjut/ATiOmics/blob/master/microbiome_data.txt)".
   * Meta data: A tab-separated file with rows of samples ("Sample_ID")  and columns of meta data. Example: the file "[meta_data.txt](https://github.com/xiangjut/ATiOmics/blob/master/meta_data.txt)". 

### 2. File uploading
   * Upload all files with right format from you computer. Wait until "Upload complete" show up.

### 3. Ordination analysis
   * Microbiome data
       * Before the run, you should select the "Data type" that matches your uploaded file, and the "Taxon Level" on which you what to focus. 
       * For the run, select the "Distance Matrix" (default="Bray-Curtis") and "Ordination Method" (default="PCoA").
       * After the run, you can plot the data.
       * The plot (PDF file) and distance matrix (CSV file) are downloadable.
       * Example: PCA plot of microbiome. ![Microbiome PCoA](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Microbiome-PCoA.jpg)
   * Metabolome data
       * For the run, select the "Ordination Method" (default="PCA").
       * After the run, you can plot the data. 
       * The distance matrix (CSV file) and plot (PDF file) are downloadable.
       * Example: PCA plot of metabolome. ![Metabolome PCA](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Metabolome-PCA.jpg)
### 4. Difference analysis
   * Microbiome data
       * Before the run, you should select the "Data type" that matches your uploaded file, and the "Taxon Level" on which you what to focus. 
       * For the run, select the "Test by" variable and cut-offs,such "p-value cut-off" and "Fold change cut-off" .
       * After the run, you can plot the difference analyses in "Heat map", "Box plot", "Line plot", and "Volcano plot".                         
       * The data (CSV file) and plot (PDF file) are downloadable.
       * Example: Microbiome difference analysis. ![Microbiome difference](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Microbiome-difference.jpg) 
   * Metabolome data
       * For the run, select the "Test by" variable and cut-offs,such "p-value cut-off" and "Fold change cut-off" .
       * After the run, you can plot the difference analyses in "Heat map", "Box plot", "Line plot", and "Volcano plot". 
       * The data (CSV file) are plot (PDF file) are downloadable.
       * Example: Metabolome difference analysis. ![Metabolome difference](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Metabolome-difference.jpg)
### 5. Machine learning
   * Microbiome data
       * Before the run, you should select the "Data type" that matches your uploaded file, and the "Taxon Level" on which you what to focus. 
       * For the run, select the "Test by" variable and "Method" (default="Random forest"), as well as parameters for machine learning: set.seed (default = 151), ntree (default = 1000), importance (default=TRUE), proximity (default = TRUE), keep.forest (default = FALSE).
       * After the run, you can show and plot the "Model fit", "Error vs Tree", "Importance", and "Proximity". 
       * The data (CSV file) and plot (PDF file) are downloadable.
       * Example: Microbiome machine learning. ![Microbiome ML](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Microbioime-machinelearning.jpg)
   * Metabolome data
       * For the run, select the "Test by" variable and "Method" (default="Random forest"), as well as parameters for machine learning: set.seed (default = 151), ntree (default = 1000), importance (default=TRUE), proximity (default = TRUE), keep.forest (default = FALSE).
       * After the run, you can show and plot the "Model fit", "Error vs Tree", "Importance", and "Proximity".
       * The data (CSV file) and plot (PDF file) are downloadable.
       * Example: Metabolome machine learning. ![Microbiome ML](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Metabolome-machinelearning.jpg)
### 6. Integrative analysis 
   * Association analysis of Metabolome and Microbiome
       * Select the tool bar "Association analysis - Metabolome and Microbiome".
       * Select the "Test by" variable and set up "p-value cut-off" and "Fold change cut-off" for Metabolome data.
       * Select the "Data type" that matches your uploaded file, and the "Taxon Level" on which you what to focus for Microbiome data, as well as set up "p-value cut-off" and "Fold change cut-off".
       * Select the integrative analysis "Correlation of Microbiome and Metabolome". You can set up the "Method" for correlation analysis ("spearman","pearson","kendall"), "Limit superPath" of metabolome, "Limit phylum" of microbiome.
       * After the run, you can plot the "Heatmap" of the correlation coefficients.
       * The data (CSV file) and plot (PDF file) are downloadable.
       * Example: Heatmap of metabolome and microbiome correlation coefficients. ![Integrative](https://github.com/xiangjut/ATiOmics/blob/master/Exmp-Integrative.jpg)
   * Inter-'Omics Machine learning of Metabolome and Microbiome
       * Select the tool bar "Machine Learning - Metabolome and Microbiome".
       * Metabolome Data
           * Select the "Test by" variable and set up "p-value cut-off" and "Fold change cut-off".
       * Microbiome Data
           * Select the "Data Type" of your microbiome data, and the "Taxa Level"; and set up "p-value cut-off" and "Fold change cut-off".
       * Machine learning
           * Select Machine Learning (ML) Method ("Random Forest" as an example).
           * Select "Responsor Data" (default="Metabolome"). If you pick Metabolome as responsor data, then the predictor data is Microbiome, and vice versa.
           * You can set up a limit of the super pathways of metabolome responsor, and phylum of microbiome responsor.
           * Select the "Response factor", a metabolite of metabolome or a bacteria of microbiome.
           * Parameters setting for Random Forest: set.seed (default = 151), ntree (default = 1000), importance (default=TRUE), proximity (default = TRUE), keep.forest (default = FALSE).
       * Data output/plot
           * You can output the "Model Fit", plots of "Error vs Tree", "Importance", "Proximity".
           * "Model Fit" report the statistical count of the model, including "Permutation test" and "Cross-validation".
           * "Error vs Tree" plot errors against the number of tree.
           * "Importance" plot top X predictors that are significant to the responsor.
           * "Importance" plot the proximity of the samples.
           * The data (CSV file) and plot (PDF file) are downloadable.
           * Example1: Microbiome as predictor, and metabolite as responsor. ![Integrative](https://github.com/xiangjut/ATiOmics/blob/master/EXMP-Microbiome2Metabolome.MachineLearning.jpg)
           * Example2: Metabolome as predictor, and microbe as responsor. ![Integrative](https://github.com/xiangjut/ATiOmics/blob/master/EXMP-Metabolome2Microbiome.MachineLearning.jpg)