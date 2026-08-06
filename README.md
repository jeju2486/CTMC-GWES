# CTMC-GWES

CTMC-GWES is a planned command-line toolkit for testing lineage-specific binary unitig evolution and residual pairwise dependency on a fixed rooted phylogenetic tree.

## Project status

Early design stage. The initial release will implement the single-trait compound-breakpoint CTMC model before adding conditional pairwise analyses.

## Planned inputs

- A rooted, branch-length phylogenetic tree.
- A pseudo-FASTA matrix in which `a` denotes unitig absence and `c` denotes unitig presence.
- A PAN-GWES pair catalogue with zero-based unitig identifiers and association metadata.

## Planned workflow

1. Extract unitigs referenced by the PAN-GWES catalogue.
2. Infer a breakpoint field for each selected unitig on the fixed tree.
3. Estimate a symmetric residual dependency parameter for each supplied unitig pair, conditional on the stored marginal fields.

The analysis design and implementation plan will be added before model code.

## License

No open-source license has been selected yet. See [LICENSE](LICENSE).
