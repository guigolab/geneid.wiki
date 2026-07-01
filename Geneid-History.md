Table of contents:

1. [About the authors](#about-the-authors)
2. [Geneid versions and names](#geneid-versions-and-names)
3. [Changelog](#changelog)
4. [Acknowledgements](#Acknowledgements)
5. [Bibliography](#Bibliography)
6. [INDEX](https://github.com/guigolab/geneid/wiki)

# About the authors

<div class="bulk"><font size="2" face="arial black">
Roderic Guigo, Steen Knudsen, Neil Drake and Temple F. Smith contributed to the first 
implementation of <tt>geneid</tt> developed at the Molecular Biology Computer Research Resource 
(Dana Farber Cancer Institute - Hardvard University). It was never distributed , but an e-mail
server was latter set up at the Biomolecular Engineering Research Center (Boston University).
Kathleen Klose and Steen Knudsen developed the server.
<br><p>
<tt>geneid</tt> was rewritten from scratch at the Institut Municipal d'Investigacions Mediques in 
Barcelona in late 1999 mostly by Enrique Blanco and Roderic Guigo. Moises Burset also made some 
contributions to the code as well as Xavier Messeguer from Universitat Politecnica de Catalunya.
This version called geneid v. 1.0 was released in July, 2000.
<br></p><p>
A new release (2002) called geneid v. 1.1 contained many improvements and fixed bugs. Moreover, a new
set of command line options were developed including XML format output, searching ORFs,
usage of sequence homology to get better predictions and so on. Processing speed was 
increased twice while accuraccy of predictions has been maintained. 
<br></p></font><p><font size="2" face="arial black">
This latest version geneid v. 1.2 has been released in 2004. New options has been added to support
processing of multi-fasta files as well as forcing the prediction of a complete gene in the 
sequence. New parameter files for more species have been simultaneously delivered with this release.
</font>
</p></div>

# Geneid versions and names

<div class="bulk"><font size="2" face="arial black">
During many years, <tt>geneid</tt> has been referred to as GeneID, GeneId, geneID or Geneid. Before
release the 1.0 version, we decided for the simplest, most sensible with UNIX commands 
nomenclature, name: <tt>geneid</tt>. After that, new releases are enhanced versions of basic 1.0
so that we selected the numeration 1.1 and 1.2.
</font>
</div>

# Changelog

<div class="bulk"><font size="2" face="arial black">
Starting with the move to GitHub, release notes for each tagged version
(v1.4.4 onward) are published on the
<a href="https://github.com/guigolab/geneid/releases">GitHub Releases page</a>.
The list below is a high-level summary of <tt>geneid</tt> versions, including
those released before the project moved to GitHub; for the detailed,
commit-level record of the CVS era (2000&ndash;2011) see the
<a href="ChangeLog">full ChangeLog</a>. Dates for v1.4.4 and later are exact
(Git tags / releases); earlier dates are approximate, taken from the
development history.
</font></div>

**v1.5.1** (2026) &mdash; Fixes a version-consistency oversight from v1.5.0: the README header and the GFF "source" column / `-h` banner (`VERSION`/`SITES` in geneid.h) still read v1.4.6/`geneid_v1.4`. Both now consistently read v1.5. No functional changes.

**v1.5.0** (2026) &mdash; All of the fixed-size internal arrays that v1.4.6 had guarded with truncation warnings (exon/site tables, per-gene records, protein/cDNA buffers, the cross-fragment backup "dumpster") now grow on demand instead of hitting hard caps, removing the old MAXGENE/MAXEXONGENE/MAXAA/NUMEXONS/FSORT limits and the `MEM=low|medium|high` build profiles they required. Extensive in-line documentation was added throughout the core prediction path (gene-assembly, Markov/coding-potential scoring, splice-site building, translation, GFF output, the gene-model rule parser) without renaming any existing identifiers, and several latent copy-paste documentation bugs were found and fixed along the way.

**v1.4.6** (2026) &mdash; Fixed a segmentation fault during gene-solution recovery on large, gene-dense sequences (chromosome-scale scaffolds), where the number of predicted genes exceeded a fixed internal limit. Added bounds checks throughout the gene-recovery and translation code so oversized predictions truncate with a warning instead of corrupting memory. Raised the default array sizes for modern hardware and added build-time memory profiles (`make MEM=auto|low|medium|high`).

**v1.4.5** (2018) &mdash; Additional example data and parameter files; a `scripts/` directory of utilities (including `dirRNAseq2geneid.sh`); updated authors, web page and contact email.

**v1.4.4** (2011) &mdash; Fixed an out-of-bounds error in RNA-seq (HSP) evidence processing; fixed an amino-acid translation bug; program renamed `geneid_v1.4`.

**v1.4** (2010) &mdash; UTR exon prediction; support for incorporating NGS / stranded RNA-seq reads as evidence; acceptor profile score added to GFF output.

**v1.3** (2006&ndash;2007) &mdash; First public release of the 1.3 series; U12 (minor-spliceosome) intron prediction (`-U` option, U12 parameter files and profiles, branch-point and poly-pyrimidine-tract scoring); GFF3 output and optional protein-sequence output; the geneid "combiner" for integrating evidence; corrected splice-site prediction at sequence ends.

**v1.2** (2004) &mdash; Processing of multi-FASTA files; option to force the prediction of a complete gene; new parameter files for additional species.

**v1.1** (2002) &mdash; XML output, ORF search, and use of sequence-homology information to improve predictions; roughly twice as fast.

**v1.0** (2000) &mdash; Initial <tt>geneid</tt> release (rewritten from scratch at IMIM, Barcelona, in late 1999).

# Acknowledgements

<div class="bulk"><font size="2" face="arial black">
This work was partially supported by a grant from "Plan nacional de I+D", BIO98-0443-C02-01,
and from the "Ministerio de Educacion y Ciencia" (Spain).
</font>
</div>

# Bibliography

<div class="bulk"><font size="2" face="arial black">
<ol>
<li>
R.Guigo, S.Knudsen, N.Drake and T.F.Smith. Prediction of gene structure. <i>Journal of molecular
biology</i>, 226:141-157, 1992.
</li><li>
S.Knudsen, R.Guigo and T.F.Smith. GeneID -- a computer server for prediction of genes in DNA 
sequences. In H.A.Lim, J.W.Fickett, C.R.Cantor and R.J.Robins, editors, <i>Proceedings on the
Second International Conference on Bioinformatics, Supercomputing and Complex Genome Analysis</i>,
pages 545-553. World Scientific, 1993.
</li><li>
R.Guigo. Assembling genes from predicted exons in linear time with dynamic programming. <i>Journal
of computational biology</i>, 5:681-702, 1998.
</li><li>
G.Parra, E.Blanco and R.Guigo. Geneid in Drosphila. <i>Genome Research</i> 10:511-515, 2000.
</li><li>
E. Blanco, G. Parra and R. Guigo.<i>Using geneid to Identify Genes.</i> In A. D. Baxevanis and D. B. Davison, chief editors: Current Protocols in Bioinformatics. Volume 1, Unit 4.3. John Wiley &amp; Sons Inc., New York, 2002. 
ISBN: 0-471-25093-7, 2003. 
</li></ol>
</font>
</div>

[Back to top](#top)

[Previous Chapter](https://github.com/guigolab/geneid/wiki/Source-Code-Documentation)

Enrique Blanco Garcia © 2003