# Adjuvant nanoparticles as an alternative to anti-PD-1 increase survival in murine triple-negative breast cancer

Data and study design is available in the NIH GEO Database at Accession ID: GSE359038 (will be made public on March 10, 2027)

Study Summary: Polymeric nanoparticles were used as an adjuvant treatment for a murine model of triple-negative breast cancer (TNBC). All mice were treated with neoadjuvant chemotherapy (paclitaxel and carboplatin). To longitudinally study changes in metastatic sites due to nanoparticle treatment, bulk RNA sequencing of implanted synthetic metastatic niches was performed on the day of primary tumor resection and at several post-resection timepoints. Niches were grouped according to survival status (survivors (S) or non-survivors (NS)) after 8 weeks of monitoring. 

- Female Balb/cJ mice (resection day (D18), two weeks post-resection (W2), and four weeks post-resection (W4))
- Treatment (T): i.v. with 1 mg of nanoparticles (every 3 days starting on D19)
- Untreated controls (UT): no nanoparticle treatment
- Tissue Extraction and Sample Preparation: RNA isolated from synthetic metastatic niches
- Bulk RNAseq: polyA-enriched, pair-end, Illumina NovaX with 300 cycles

Files:
- 260529 NCAP BulkSeq Signatures.Rmd: R Markdown file for identification of DEGs with DESeq2, development of gene signatures with glmnet, and unsupervised hierarchical clustering
- 260529 NCAP BulkSeq Pathways.Rmd: R Markdown file for gene set enrichment analysis (GSEA) with the Gene Ontology, Hallmark, and KEGG databases 
