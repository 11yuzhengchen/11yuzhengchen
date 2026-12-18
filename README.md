# Zhengchen Yu

**Bioinformatics and computational medicine · Zhejiang University**

[Research portfolio](https://11yuzhengchen.github.io/) &nbsp; · &nbsp; [Google Scholar](https://scholar.google.com/citations?user=i-G_apIAAAAJ) &nbsp; · &nbsp; [ORCID](https://orcid.org/0000-0003-0192-0872)

I study gastrointestinal cancers and *Helicobacter pylori* infection at Zhejiang University. I build models of gene expression in tissue and analyze how RNA splicing changes the proteins a cell can make. My clinical work spans cancer imaging and maternal and fetal health.

## Predicting expression in a missing patch of tissue

I used three colorectal cancer sections to test how far local expression patterns extend. I masked patches of tissue, predicted *GPT2* counts from nearby measurements and compared three models across 24,313 spatial tiles.

[![Observed GPT2 abundance alongside single-scale and multiscale predictions](spatial.png)](https://11yuzhengchen.github.io/#predicting-gene-expression-across-tissue)

A single neighborhood captured most of the improvement over sequencing depth alone. Combining scales helped in all three sections at 256 µm. At 512 µm, the simpler model performed better in one section.

[Compare block sizes](https://11yuzhengchen.github.io/#predicting-gene-expression-across-tissue) · [Reproduce the analysis in R](https://github.com/11yuzhengchen/11yuzhengchen.github.io/tree/main/spatial)

## From RNA splicing to protein structure

Which part of CD36 does exon 6 encode? The purple segment in the [crystal structure](https://www.rcsb.org/structure/5LGD) spans 60 amino acids. The residues on either side are 21.8 Å apart in the intact protein.

<a href="https://11yuzhengchen.github.io/#from-an-exon-to-a-protein-structure"><img src="cd36-2a.png" width="53%" alt="Four transcript models and two predicted protein sequences"></a> <a href="https://11yuzhengchen.github.io/#from-an-exon-to-a-protein-structure"><img src="cd36-2b.png" width="44%" alt="Human CD36 ectodomain with the exon 6 segment highlighted in purple"></a>

[Measure the distance in Python](https://github.com/11yuzhengchen/11yuzhengchen.github.io/tree/main/structure) · [Explore ribosome footprints in R](https://github.com/11yuzhengchen/11yuzhengchen.github.io/tree/main/ribo)

### Which splice events occur on the same RNA molecule?

Short reads can reveal a splice junction without telling us which other junctions occur on the same transcript. In this analysis of *CD36*, I compared junction use in megakaryocytes and monocytes, tested how sequencing depth affected detection, and used long reads to trace combinations of splice events.

[![CD36 splice junctions, sensitivity to read depth and native RNA splice chains](cd36.png)](https://github.com/11yuzhengchen/11yuzhengchen.github.io#which-splice-events-occur-on-the-same-rna-molecule)

## More analyses

| Research question | Figures and code |
| --- | --- |
| How well do docking methods recover experimental poses? | [Binding benchmarks](https://11yuzhengchen.github.io/#evaluating-binding-predictions) |
| How sensitive is a drug target network to the confidence cutoff? | [Python and R](https://github.com/11yuzhengchen/11yuzhengchen.github.io/tree/main/network) |
| Which genes account for overlapping pathway signals? | [Enrichment plots in R](https://github.com/11yuzhengchen/11yuzhengchen.github.io/tree/main/enrichment) |
| How do gut communities differ within the same animal? | [Paired microbiome data](https://11yuzhengchen.github.io/#paired-gut-samples) |

## Selected publications

- [The pentose phosphate pathway in gastrointestinal cancers](https://pubmed.ncbi.nlm.nih.gov/39859324/)
- [Susceptibility-guided therapy for *H. pylori* infection](https://pubmed.ncbi.nlm.nih.gov/39924352/)
- [Maternal BMI, pregnancy complications and size at birth](https://pubmed.ncbi.nlm.nih.gov/38871801/)

## Research tools

[**Nature Yu Lag 2**](https://github.com/11yuzhengchen/nature-yu-lag-2) helps authors match claims in biomedical reviews to the studies and PubMed records that support them.
