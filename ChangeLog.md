# ChangeLog (CVS era, 2000–2011)

This is the detailed, commit-level ChangeLog kept while geneid was maintained in CVS, from the initial revision (July 2000) up to the migration to GitHub (early 2011, around v1.4.4). It is preserved here as the historical record.

For releases from v1.4.5 onward, see the [GitHub Releases page](https://github.com/guigolab/geneid/releases). For a high-level summary of all versions, see [Geneid-History → Changelog](Geneid-History#changelog).

```
2011-01-13 12:06  talioto

	* geneid/src/: BackupGenes.c, BuildAcceptors.c, BuildDonors.c,
	  BuildInitialExons.c, BuildInternalExons.c, BuildORFs.c,
	  BuildSingles.c, BuildSort.c, BuildTerminalExons.c,
	  BuildU12Acceptors.c, BuildUTRExons.c, BuildZeroLengthExons.c,
	  ComputeStopInfo.c, CookingGenes.c, CorrectExon.c, Dictionary.c,
	  DumpHash.c, FetchSequence.c, GetSitesWithProfile.c,
	  GetStopCodons.c, GetTranscriptTermini-usingslopes.c,
	  GetTranscriptTermini.c, Output.c, PeakEdgeScore.c, PrintExons.c,
	  PrintSites.c, ProcessHSPs.c, ReadExonsGFF.c, ReadGeneModel.c,
	  ReadHSP.c, ReadSequence.c, RecomputePositions.c, RequestMemory.c,
	  ScoreExons.c, SearchEvidenceExons.c, SetRatios.c, SortExons.c,
	  SortHSPs.c, SortSites.c, SwitchFrames.c, SwitchPositions.c,
	  Translate.c, account.c, beggar.c, genamic.c, geneid.c, manager.c,
	  readargv.c, readparam.c: Updated version number

2010-11-25 21:48  talioto

	* geneid/: include/geneid.h, src/ScoreExons.c: Fixed out of bounds
	  error in HSP processing

2010-07-29 12:58  talioto

	* geneid/: include/geneid.h, src/Translate.c: Fixed bug in
	  Translate.c: unprintable character in AA translation; changed
	  name of the game to geneid_v1.4

2010-06-25 12:20  talioto

	* geneid/include/geneid.h: Changed INFI to 2147483647

2010-06-23 15:43  talioto

	* geneid/: include/geneid.h, src/BuildUTRExons.c,
	  src/CookingGenes.c, src/GetTranscriptTermini-usingslopes.c,
	  src/PeakEdgeScore.c, src/ScoreExons.c, src/geneid.c,
	  src/readparam.c: bug fix: MAXSTRING increased to 600

2010-04-16 12:36  talioto

	* geneid/src/: BuildUTRExons.c, GetTranscriptTermini-usingslopes.c,
	  GetTranscriptTermini.c, PeakEdgeScore.c, ProcessHSPs.c:
	  Added Files:	  software/geneid/src/BuildUTRExons.c
	  software/geneid/src/GetTranscriptTermini-usingslopes.c
	  software/geneid/src/GetTranscriptTermini.c
	  software/geneid/src/PeakEdgeScore.c
	  software/geneid/src/ProcessHSPs.c

2010-04-16 12:08  talioto

	* geneid/: Makefile, include/geneid.h, src/BackupGenes.c,
	  src/BuildAcceptors.c, src/BuildDonors.c, src/BuildSort.c,
	  src/BuildTerminalExons.c, src/BuildU12Acceptors.c,
	  src/CookingGenes.c, src/CorrectExon.c, src/Dictionary.c,
	  src/GetSitesWithProfile.c, src/Output.c, src/PrintExons.c,
	  src/PrintSites.c, src/ReadExonsGFF.c, src/ReadGeneModel.c,
	  src/ReadHSP.c, src/RecomputePositions.c, src/RequestMemory.c,
	  src/ScoreExons.c, src/SearchEvidenceExons.c, src/SortExons.c,
	  src/SortHSPs.c, src/SortSites.c, src/SwitchFrames.c,
	  src/SwitchPositions.c, src/Translate.c, src/account.c,
	  src/beggar.c, src/genamic.c, src/geneid.c, src/manager.c,
	  src/readargv.c, src/readparam.c: Added support for NGS reads

2010-01-04 16:17  talioto

	* geneid/: include/geneid.h, src/BackupGenes.c,
	  src/BuildAcceptors.c, src/BuildU12Acceptors.c, src/PrintExons.c,
	  src/PrintSites.c, src/SortSites.c: added acceptor_profile_score
	  to GFF output. the profile score is the acceptor score before the
	  bp score is added and then scaled.

2009-03-16 14:51  talioto

	* geneid/include/geneid.h: changed filename length and infinity
	  value

2009-03-16 14:40  talioto

	* geneid/: include/geneid.h, src/BuildAcceptors.c: fixed
	  performance issue

2009-03-12 17:16  talioto

	* geneid/: Makefile, src/BuildAcceptors.c: fixed branch point
	  scoring

2008-11-10 15:51  talioto

	* geneid/: Makefile, include/geneid.h: Changed filenamelength to
	  5000

2008-07-17 11:47  talioto

	* geneid/include/geneid.h: MAXGENES set to 40000

2008-07-10 17:25  talioto

	* geneid/include/geneid.h: changed INFI to 3999999999

2008-07-10 11:01  talioto

	* geneid/param/human3isoU12.param: Updated human3isoU12.param

2008-07-10 10:45  talioto

	* geneid/: include/geneid.h, src/BuildAcceptors.c,
	  src/PrintExons.c: Made filename length longer. Improved GFF3
	  output

2008-03-10 16:31  talioto

	* geneid/: include/geneid.h, src/CookingGenes.c, src/PrintExons.c,
	  src/ReadExonsGFF.c, src/SortExons.c, src/genamic.c: modified
	  evidence gff format, takes gff3 optionally

2008-02-11 18:07  talioto

	* geneid/src/PrintExons.c: Fixed printing of forward strand branch
	  point and ppt scores/positions in GFF3 output

2008-02-07 14:30  talioto

	* geneid/src/: BuildAcceptors.c, PrintExons.c, PrintSites.c,
	  ReadExonsGFF.c: Fixed so that U2 branch points scoring less than
	  0 are used. afactor and bfactor for U2 branch points now used.

2007-10-19 15:26  talioto

	* geneid/src/: PrintExons.c, PrintSites.c: Added field 9 tags
	  (donor score, acceptor score, branch point and ppt scores and
	  positions, and coding potential) to GFF3 output for exons,
	  introns and sites.

2007-10-08 15:53  talioto

	* geneid/: param/human.070606.u2branch.ppt.param,
	  src/RequestMemory.c:
	  Added human parameter file with U2 branch point and poly-Py
	  tract. Bug-fix: corrected initialization of nExons.

2007-08-07 19:01  talioto

	* geneid/: include/geneid.h, src/BuildAcceptors.c,
	  src/BuildDonors.c, src/BuildU12Acceptors.c, src/manager.c: Fixed
	  off by one error in BuildDonors and Build(U12)Acceptors to
	  predict splice sites at end of sequence correctly

2007-08-01 15:45  talioto

	* geneid/: include/geneid.h, param/human3isoU12.param,
	  src/CookingGenes.c, src/PrintExons.c, src/Translate.c:
	  Translation/evidence bug fix

2007-07-05 17:21  talioto

	* geneid/include/geneid.h: changed Rsites to 4 to accommodate gc
	  donors

2007-07-05 16:39  talioto

	* geneid/include/geneid.h: changed Rsites to 3 to accommodate gc
	  donors

2007-07-05 16:33  talioto

	* geneid/: include/geneid.h, src/ScoreExons.c: changed LENGTHSi
	  back to 100000

2007-06-22 15:58  talioto

	* geneid/src/Translate.c: Fixed bug in translation of evidence
	  Introns.

2007-06-06 12:26  talioto

	* geneid/: include/geneid.h, src/BuildAcceptors.c: Lengthened locus
	  name length to 500. Removed U2 branch point contribution to
	  score.

2007-04-25 19:20  talioto

	* geneid/: Makefile, include/geneid.h, src/RequestMemory.c,
	  src/ScoreExons.c, src/SortExons.c, src/genamic.c, src/manager.c:
	  Updated Makefile and header file

2007-04-25 11:08  talioto

	* geneid/: Makefile, include/geneid.h, src/CookingGenes.c,
	  src/Translate.c, src/genamic.c: Fixed bug in Translate

2007-04-04 14:40  talioto

	* geneid/: include/geneid.h, src/CookingGenes.c, src/PrintExons.c:
	  Evidence introns can now be printed

2007-04-04 13:11  talioto

	* geneid/src/SortSites.c: Added module to sort sites

2007-04-04 13:10  talioto

	* geneid/src/BuildZeroLengthExons.c: Adding support for RSS sites

2007-04-04 12:25  talioto

	* geneid/: include/geneid.h, src/BuildAcceptors.c,
	  src/BuildU12Acceptors.c, src/readparam.c: BP and PPT distances
	  and related parameters added to profile heading in parameter
	  file.

2007-04-03 14:39  talioto

	* geneid/src/: CookingGenes.c, Translate.c, genamic.c: Fixed
	  printing of genes with evidence introns

2007-04-02 17:50  talioto

	* geneid/src/: PrintExons.c, genamic.c: Bug fix: coordinates fixed
	  for intron evidence given with -R option

2007-03-30 17:09  talioto

	* geneid/: Makefile, include/geneid.h, param/human3isoU12.param,
	  src/CookingGenes.c, src/Output.c, src/PrintExons.c,
	  src/ReadExonsGFF.c, src/RequestMemory.c, src/SortExons.c,
	  src/SwitchFrames.c, src/genamic.c, src/geneid.c, src/readargv.c:
	  prerelease 3: geneid combiner

2007-01-23 15:48  talioto

	* geneid/: include/geneid.h, src/genamic.c, src/geneid.c,
	  src/readparam.c: RSS don and acc cutoffs specified in paramfile

2007-01-11 18:52  talioto

	* geneid/: Makefile, include/geneid.h, param/human.061209.param,
	  src/BuildInternalExons.c, src/CookingGenes.c, src/Output.c,
	  src/PrintExons.c, src/RequestMemory.c, src/ScoreExons.c,
	  src/SortExons.c, src/SwitchPositions.c, src/genamic.c,
	  src/manager.c: Updated RSS prediction feature and Evidence
	  Introns feature

2006-12-21 15:03  talioto

	* geneid/src/geneid.c: [no log message]

2006-12-21 14:56  talioto

	* geneid/: include/geneid.h, src/BuildInitialExons.c,
	  src/BuildInternalExons.c, src/CookingGenes.c, src/PrintExons.c,
	  src/ScoreExons.c, src/genamic.c, src/geneid.c, src/manager.c,
	  src/readargv.c, src/readparam.c: v1.3 Public Preview Release 1

2006-12-18 13:02  talioto

	* geneid/: Makefile, include/geneid.h, src/BackupGenes.c,
	  src/BuildDonors.c, src/CookingGenes.c, src/CorrectExon.c,
	  src/PrintExons.c, src/SwitchFrames.c, src/genamic.c,
	  src/geneid.c, src/manager.c, src/readparam.c: Geneid v1.3 PR3

2006-12-13 12:28  talioto

	* geneid/: Makefile, include/geneid.h, src/BackupGenes.c,
	  src/DumpHash.c, src/GetSitesWithProfile.c, src/GetStopCodons.c,
	  src/RequestMemory.c, src/SortExons.c, src/SwitchFrames.c,
	  src/genamic.c, src/geneid.c, src/manager.c: Version 1.3 PR2

2006-12-11 10:57  talioto

	* geneid/param/human.061209.param: [no log message]

2006-12-11 10:50  talioto

	* geneid/: src/BackupGenes.c, src/BuildAcceptors.c,
	  src/BuildDonors.c, src/BuildInitialExons.c,
	  src/BuildInternalExons.c, src/BuildORFs.c, src/BuildSingles.c,
	  src/BuildSort.c, src/BuildTerminalExons.c,
	  src/BuildU12Acceptors.c, src/ComputeStopInfo.c,
	  src/CookingGenes.c, src/CorrectExon.c, src/Dictionary.c,
	  src/DumpHash.c, src/FetchSequence.c, src/GetSitesWithProfile.c,
	  src/GetStopCodons.c, src/Output.c, src/PrintExons.c,
	  src/PrintSites.c, src/ReadExonsGFF.c, src/ReadGeneModel.c,
	  src/ReadHSP.c, src/ReadSequence.c, src/RecomputePositions.c,
	  src/RequestMemory.c, src/ScoreExons.c, src/SearchEvidenceExons.c,
	  src/SetRatios.c, src/SortExons.c, src/SortHSPs.c,
	  src/SwitchFrames.c, src/SwitchPositions.c, src/Translate.c,
	  src/account.c, src/beggar.c, src/genamic.c, src/geneid.c,
	  src/manager.c, src/readargv.c, src/readparam.c, include/geneid.h:
	  Geneid pre 1.3 release

2006-11-03 15:22  talioto

	* geneid/src/BuildAcceptors.c: Fixed branch point context
	  calculation for U2 branch points.

2006-10-25 11:59  talioto

	* geneid/src/PrintExons.c: Updated to make GFF3 compliant

2006-10-25 11:50  talioto

	* geneid/src/PrintExons.c: Updated to make GFF3 compliant

2006-06-02 11:53  talioto

	* geneid/src/readargv.c: minor fix to usage statement

2006-06-01 23:06  talioto

	* geneid/src/SortExons.c: Added lowerlimit and upperlimit args to
	  properly insert ghost exons.

2006-06-01 23:05  talioto

	* geneid/src/geneid.c: Added lowerlimit argument to Output call and
	  lowerlimit and upperlimit args to SortExons call.

2006-06-01 23:02  talioto

	* geneid/src/PrintSites.c: Added lowerlimit argument to handle
	  overlaps properly.

2006-06-01 22:59  talioto

	* geneid/src/Output.c: Added lowerlimit argument.

2006-06-01 22:58  talioto

	* geneid/include/geneid.h: Updated prototypes for Output,
	  PrintSites with lowerlimit argument.

2006-05-29 17:53  talioto

	* geneid/src/geneid.c: Fixed bugs.

2006-05-29 16:03  talioto

	* geneid/include/geneid.h: Added RU12EXONS and RU12SITES. Changed
	  other values (MAXGENE, MAXNSEQUENCES, MAXSTRING) back to previous
	  geneid v1.2 values.

2006-05-29 16:00  talioto

	* geneid/src/readargv.c: Added U12 option (-U) which must be used
	  along with U12 parameter file.

2006-05-29 15:59  talioto

	* geneid/src/RequestMemory.c: Now uses U12-specific max sites and
	  exons.

2006-05-29 15:58  talioto

	* geneid/src/SetRatios.c: Now calculates U12-specific max sites and
	  exons using RU12SITES and RU12EXONS.

2006-05-29 15:56  talioto

	* geneid/src/BuildU12Acceptors.c: Now uses the MAX number of U12
	  sites.

2006-05-29 15:55  talioto

	* geneid/src/BuildDonors.c: Now takes the MAX number of sites as
	  last argument.

2006-05-29 15:53  talioto

	* geneid/src/: BuildInitialExons.c, BuildInternalExons.c,
	  BuildTerminalExons.c: Now takes the MAX number of exons as last
	  argument.

2006-05-29 15:52  talioto

	* geneid/src/readparam.c: Made string comparison case insensitive
	  to be more tolerant of varied capitalization of headers. Also
	  made backward compatible with mis-spelled param file headers,
	  e.g. 'weigths'.

2006-05-29 15:49  talioto

	* geneid/src/beggar.c: Corrected memory calculation.

2006-05-29 15:47  talioto

	* geneid/src/manager.c: Max number of U12 splice sites and flanking
	  exons passed to Site and Exon builder functions.

2006-05-29 15:46  talioto

	* geneid/src/geneid.c: Memory only allocated for U12 splice sites
	  and flanking exons if needed.

2006-05-26 18:12  talioto

	* geneid/src/RequestMemory.c: Rolled back last change.

2006-05-26 15:33  talioto

	* geneid/src/RequestMemory.c: U12 modification. Only request memory
	  for U12 strucures (sites and exons) if needed.

2006-05-26 15:29  talioto

	* geneid/src/beggar.c: U12 modification. Corrected calculation of
	  MemSites.

2006-05-26 15:28  talioto

	* geneid/include/geneid.h: Reduced size of string for the site
	  subtype to decrease memory footprint.

2006-05-26 01:39  talioto

	* geneid/include/geneid.h: Changed VERSION back to 1.2. We will
	  modify the version number in the future when we decide to make an
	  official tarball release

2006-05-26 01:36  talioto

	* geneid/src/readargv.c: Made usage statement clearer.

2006-05-26 01:07  talioto

	* geneid/src/geneid.c: Bug fix. Calculation of lower and upper
	  bounds fixed to avoid out of bounds error.

2006-05-26 00:58  talioto

	* geneid/src/CookingGenes.c: Bug fix. Fixed error in printing of
	  amino acid length in gene comments.

2006-05-25 19:36  talioto

	* geneid/src/CookingGenes.c: Fixed cDNA printing bug.

2006-05-25 17:47  talioto

	* geneid/param/human3isoU12.param: GeneID parameter file with U12
	  intron support

2006-05-25 17:41  talioto

	* geneid/Makefile: Added BuildU12Acceptors and BuildDonors modules.

2006-05-25 17:39  talioto

	* geneid/include/geneid.h: U12 modifications and new print
	  functions.

2006-05-25 17:16  talioto

	* geneid/src/readparam.c: Added optional reading of U12 parameters
	  and profiles.

2006-05-25 17:04  talioto

	* geneid/src/readargv.c: Added optional protein sequence printing
	  (PSEQ - option A). Added GFF3 printing (GFF3 - option 3). Added
	  lower and upper bounds for prediction on sequence (LOW - option
	  j, HI - option k). Added intron printing (INTRON - option n).

2006-05-25 16:59  talioto

	* geneid/src/manager.c: U12 modification. Added U12 Exon building.
	  GetSitesWithProfile is now only used for Start codons. Support
	  for specification of lower and upper bound coordinates to
	  restrict the sequence on which gene prediction is run.

2006-05-25 16:51  talioto

	* geneid/src/geneid.c: U12 modification. U12 flags initialized.
	  Additional options added: GFF3 output, printing of amino acid
	  sequence, and specification of lower and upper bound coordinates
	  to restrict the sequence on which gene prediction is run.

2006-05-25 16:46  talioto

	* geneid/src/genamic.c: U12 modification. Donor and acceptor
	  subtypes must match and U12 thresholds (exon score and splice
	  site score sums) must be met in order to be compatible.

2006-05-25 16:44  talioto

	* geneid/src/CookingGenes.c: Removed output of GFF3 FASTA directive
	  when no sequences to print.

2006-05-25 16:43  talioto

	* geneid/src/Output.c: Fixed error in format of GFF3 seq_region
	  directive.

2006-05-25 16:35  talioto

	* geneid/src/account.c: U12 modification. Added accounting of U12
	  sites and exons.

2006-05-25 16:32  talioto

	* geneid/src/: SortExons.c, SwitchPositions.c: U12 modification.
	  Support for U12 Exon Types.

2006-05-25 16:31  talioto

	* geneid/src/ScoreExons.c: U12 modification. Support for U12 Exon
	  Types. U12 exon weight supplied in param file is applied.

2006-05-25 16:27  talioto

	* geneid/src/RequestMemory.c: U12 modification. Support for U12
	  splice sites, exons and profiles.

2006-05-25 16:23  talioto

	* geneid/src/RecomputePositions.c: U12 modification. Support for
	  U12 splice sites.

2006-05-25 16:20  talioto

	* geneid/src/PrintSites.c: U12 modification. Added output subtype
	  as well as BP and PPT positions.

2006-05-25 16:18  talioto

	* geneid/src/PrintExons.c: U12 modification. Added output of gene,
	  mRNA and intron gff records. Support for GFF3 output.

2006-05-25 16:15  talioto

	* geneid/src/Output.c: U12 modification. Support for output of U12
	  sites and exons. Support for GFF3 output.

2006-05-25 16:10  talioto

	* geneid/src/GetSitesWithProfile.c: U12/U2 modification. Support
	  for additional U2 subtypes like GC-AG.

2006-05-25 16:08  talioto

	* geneid/src/CorrectExon.c: U12 modification. Support for
	  additional U12 Exon Types.

2006-05-25 16:07  talioto

	* geneid/src/CookingGenes.c: U12 modification. Support for
	  additional U12 Exon Types. Support for GFF3 output. Support for
	  printing of introns in GFF format. Printing of amino acid
	  sequence was made optional.

2006-05-25 16:03  talioto

	* geneid/src/BuildU12Acceptors.c: U12 modification. New module for
	  building U12 acceptor sites. Based on BuildAcceptors.c.

2006-05-25 15:59  talioto

	* geneid/src/: BuildInitialExons.c, BuildInternalExons.c,
	  BuildTerminalExons.c: U12 modification. ExonType not hardcoded.

2006-05-25 15:55  talioto

	* geneid/src/BuildDonors.c:
	  The BuildDonors.c module was not properly added to the cvs
	  repository.  No updates were made to this module since the
	  geneid_v1.2 release.

2006-05-25 15:50  talioto

	* geneid/src/BuildAcceptors.c: Searching of PPT and branch point
	  profiles modified

2006-05-25 15:45  talioto

	* geneid/src/BackupGenes.c: Site subtype and PPT and branch point
	  scores and locations are now backed up

2004-09-16 15:32  eblanco

	* geneid/include/geneid.h: Setting a different config. of memory:
	  MAXHSPs  MAXSEQUENCES

2004-09-16 15:32  eblanco

	* geneid/src/ScoreExons.c: Fixing bug

2004-04-30 18:10  eblanco

	* geneid/src/ScoreExons.c: Fixing the bug in the compatibility
	  blast-geneid frames

2004-04-23 18:22  eblanco

	* geneid/docs/chapter2/index.html: adding comment about X's

2004-04-23 18:12  eblanco

	* geneid/src/ReadHSP.c: removing the requirement about sorting HSPs
	  before input to geneid

2004-04-22 16:15  eblanco

	* geneid/docs/images/SR.jpg: new image

2004-04-22 16:11  eblanco

	* geneid/docs/chapter9/code_html/BuildAcceptors.html: adding the
	  source code explanation

2004-04-22 16:10  eblanco

	* geneid/docs/chapter9/index.html: adding BuildAcceptors

2004-04-22 15:59  eblanco

	* geneid/docs/chapter9/code_html/beggar.html: memory required for
	  current sequence processing

2004-04-22 15:58  eblanco

	* geneid/docs/chapter9/code_html/SortHSPs.html: HSP quick-sort doc

2004-04-22 15:51  eblanco

	* geneid/include/geneid.h: updating defines for MAXHSP and
	  MAXNSEQUENCES

2004-04-22 15:50  eblanco

	* geneid/Makefile: updating gcc path

2004-04-22 15:29  eblanco

	* geneid/Makefile: updating gcc

2004-04-22 15:23  eblanco

	* geneid/include/geneid.h: increasing MAXNSEQUENCES -> 1000

2004-04-22 15:14  eblanco

	* geneid/docs/chapter10/index.html: updating releasing year to 2004

2004-04-22 15:12  eblanco

	* geneid/docs/chapter8/index.html: creating branch point and ppts
	  section

2004-04-22 14:52  eblanco

	* geneid/docs/chapter2/index.html: adding Poly Pyrimidine Tract and
	  BPoints

2004-04-22 14:46  eblanco

	* geneid/include/geneid.h: Adding the ACCEPTOR_CONTEXT to look for
	  branch points

2004-02-12 18:09  eblanco

	* geneid/Makefile: [no log message]

2004-02-03 11:24  eblanco

	* geneid/: src/CookingGenes.c, src/ScoreExons.c, include/geneid.h:
	  [no log message]

2004-02-03 11:18  eblanco

	* geneid/src/Dictionary.c: 'X' substituted for UNKNOWNAA (geneid.h)

2004-02-03 10:54  eblanco

	* geneid/src/SortExons.c: GENE_SCORE TO 0.0 (0, before)

2004-01-27 17:29  eblanco

	* geneid/include/geneid.h: adding new attributes to support the
	  prediction of combined acceptor, branchpoints and pptracts

2004-01-27 17:27  eblanco

	* geneid/src/readargv.c: rewriting help menu messages (force genes)

2004-01-27 17:25  eblanco

	* geneid/src/SortExons.c: insert first and last artificial exons in
	  the prediction

2004-01-27 17:23  eblanco

	* geneid/src/ScoreExons.c: fixing some bugs in the HSP system

2004-01-27 17:23  eblanco

	* geneid/src/ReadGeneModel.c: forcing the creation of ghost exons
	  to start and end the prediction

2004-01-27 17:22  eblanco

	* geneid/src/geneid.c: update calls to HSP routines

2004-01-27 17:20  eblanco

	* geneid/src/SortHSPs.c: quicksort of input HSPs

2004-01-27 17:19  eblanco

	* geneid/src/RequestMemory.c: Request memory for new structures
	  related to acceptor sites

2004-01-27 17:18  eblanco

	* geneid/src/readparam.c: reading branch point & pptracts before
	  acceptor splite profile

2004-01-27 17:16  eblanco

	* geneid/src/ReadHSP.c: Reading HSPs (no order is required)

2004-01-27 17:15  eblanco

	* geneid/src/PrintSites.c: Printing different acceptor site
	  features

2004-01-27 17:13  eblanco

	* geneid/src/BuildAcceptors.c: Detection of acceptors using: -
	  acceptor AG core - PPTract - Branch point

2004-01-15 11:47  eblanco

	* geneid/src/manager.c: Changing GetSitesWithProfile for Acc for
	  BuildAcceptors (using 3 profiles)

2004-01-14 10:44  eblanco

	* geneid/docs/chapter9/index.html: adding SortHSPs.c

2004-01-14 10:29  eblanco

	* geneid/docs/chapter9/code_html/ReadHSP.html: It is not needed
	  that HSPs are ordered

2004-01-14 10:26  eblanco

	* geneid/docs/chapter7/index.html: The requirement of HSPs sorted
	  is not needed

2003-12-04 16:37  eblanco

	* geneid/param/: human3iso.param, plasmodium.param,
	  tetraodon.param, wheat.param: Adding rules for starting/ending
	  predictions...

2003-12-04 16:33  eblanco

	* geneid/param/: dros.param, dictyostelium.param, human1iso.param:
	  Adding rules for starting/ending predictions...

2003-12-03 17:54  eblanco

	* geneid/docs/chapter8/index.html: adding a comment about Begin/End
	  tags in the Gene Model

2003-11-13 16:07  eblanco

	* geneid/src/ReadGeneModel.c: adding single+ and single- when
	  forcing single-gene per sequence prediction

2003-11-05 16:23  eblanco

	* geneid/src/ReadSR.c: update geneid 1.2

2003-11-05 16:14  eblanco

	* geneid/README: update geneid 1.2

2003-11-05 16:09  eblanco

	* geneid/src/: SortExons.c, SwitchFrames.c, SwitchPositions.c,
	  Translate.c: update geneid 1.2

2003-11-05 16:05  eblanco

	* geneid/src/: SearchEvidenceExons.c, SetRatios.c: update geneid
	  1.2

2003-11-05 16:02  eblanco

	* geneid/src/: RequestMemory.c, ScoreExons.c: update geneid 1.2

2003-11-05 15:58  eblanco

	* geneid/src/RecomputePositions.c: update geneid 1.2

2003-11-05 15:54  eblanco

	* geneid/src/: readparam.c, ReadSequence.c: update geneid 1.2

2003-11-05 15:50  eblanco

	* geneid/src/: ReadGeneModel.c, ReadHSP.c: update geneid 1.2

2003-11-05 15:46  eblanco

	* geneid/src/: readargv.c, ReadExonsGFF.c: update geneid 1.2

2003-11-05 15:43  eblanco

	* geneid/src/: CookingGenes.c, GetSitesWithProfile.c,
	  GetStopCodons.c, PrintSites.c: update geneid 1.2

2003-11-05 15:40  eblanco

	* geneid/src/: manager.c, Output.c, PrintExons.c: update geneid 1.2

2003-11-05 15:36  eblanco

	* geneid/src/: geneid.c, GetSitesWithProfile.c, GetStopCodons.c:
	  update geneid 1.2

2003-11-05 15:23  eblanco

	* geneid/src/: FetchSequence.c, genamic.c: update geneid 1.2

2003-11-05 15:20  eblanco

	* geneid/src/: CookingGenes.c, CorrectExon.c, Dictionary.c,
	  DumpHash.c: update geneid 1.2

2003-11-05 15:14  eblanco

	* geneid/docs/: chapter4/sequence/5seqs.fa,
	  chapter4/sequence/tmp.evi, chapter4/sequence/tmp.hsp,
	  images/SR.jpg: update geneid 1.2

2003-11-05 15:10  eblanco

	* geneid/param/: dictyostelium.param, dros.param, human1iso.param,
	  human3iso.param, plasmodium.param, tetraodon.param, wheat.param:
	  update geneid 1.2

2003-11-05 14:39  eblanco

	* geneid/src/: BuildTerminalExons.c, ComputeStopInfo.c: update
	  geneid 1.2

2003-11-05 14:36  eblanco

	* geneid/src/BuildSort.c: update geneid 1.2

2003-11-05 14:32  eblanco

	* geneid/src/: BuildInternalExons.c, BuildORFs.c, BuildSingles.c:
	  update geneid 1.2

2003-11-05 14:27  eblanco

	* geneid/src/BuildInitialExons.c: update geneid 1.2

2003-11-05 14:23  eblanco

	* geneid/src/: BackupGenes.c, beggar.c: update geneid 1.2

2003-11-05 12:55  eblanco

	* geneid/src/account.c: update geneid 1.2

2003-11-05 12:48  eblanco

	* geneid/: include/geneid.h, Makefile: update geneid 1.2

2003-11-05 12:13  eblanco

	* geneid/docs/chapter10/: index.html: update geneid 1.2

2003-11-05 12:07  eblanco

	* geneid/docs/chapter9/: code_html/geneid.h.html, index.html:
	  update geneid 1.2

2003-11-05 11:11  eblanco

	* geneid/docs/chapter9/code_html/SortExons.html: update geneid 1.2

2003-11-05 11:04  eblanco

	* geneid/docs/chapter9/code_html/SearchEvidenceExons.html: update
	  geneid 1.2

2003-11-05 11:00  eblanco

	* geneid/docs/chapter9/code_html/ScoreExons.html: update geneid 1.2

2003-11-04 18:17  eblanco

	* geneid/docs/chapter9/code_html/: RequestMemory.html,
	  ReadHSP.html: update geneid 1.2

2003-11-04 18:13  eblanco

	* geneid/docs/chapter9/code_html/ReadExonsGFF.html: update geneid
	  1.2

2003-11-04 18:00  eblanco

	* geneid/docs/chapter9/code_html/ReadGeneModel.html: update geneid
	  1.2

2003-11-04 17:56  eblanco

	* geneid/docs/chapter9/code_html/ReadExonsGFF.html: update geneid
	  1.2

2003-11-04 17:50  eblanco

	* geneid/docs/chapter9/code_html/readargv.html: update geneid 1.2

2003-11-04 16:43  eblanco

	* geneid/docs/chapter9/code_html/: manager.html, readargv.html:
	  update geneid 1.2

2003-11-04 16:39  eblanco

	* geneid/docs/chapter9/code_html/geneid.html: update geneid 1.2

2003-11-04 16:35  eblanco

	* geneid/docs/chapter9/code_html/BuildInternalExons.html: update
	  geneid 1.2

2003-11-04 16:33  eblanco

	* geneid/docs/chapter9/code_html/BuildInitialExons.html: [no log
	  message]

2003-11-04 16:13  eblanco

	* geneid/docs/chapter8/index.html: update geneid 1.2

2003-11-04 16:02  eblanco

	* geneid/docs/chapter8/index.html: update geneid 1.2

2003-11-04 15:44  eblanco

	* geneid/docs/chapter7/index.html: update geneid 1.2

2003-11-04 15:39  eblanco

	* geneid/docs/chapter7/index.html: update geneid 1.2

2003-11-04 15:36  eblanco

	* geneid/docs/: chapter7/index.html, index.html: update geneid 1.2

2003-11-04 15:28  eblanco

	* geneid/docs/chapter6/index.html: update geneid 1.2

2003-11-04 15:22  eblanco

	* geneid/docs/: chapter4/index.html, chapter5/index.html: update
	  geneid 1.2

2003-11-04 15:10  eblanco

	* geneid/docs/chapter4/samples_html/sr.html: update geneid 1.2

2003-11-04 15:07  eblanco

	* geneid/docs/chapter4/samples_html/: sr.html, genes.html: update
	  geneid 1.2

2003-11-04 15:04  eblanco

	* geneid/docs/chapter4/samples_html/evidences.html: update geneid
	  1.2

2003-11-04 15:01  eblanco

	* geneid/docs/chapter4/samples_html/genes.html: update geneid 1.2

2003-11-04 14:56  eblanco

	* geneid/docs/chapter4/samples_html/exons.html: update geneid 1.2

2003-11-04 14:52  eblanco

	* geneid/docs/chapter4/formats_html/: gff.html, xml.html: update
	  geneid 1.2

2003-11-04 14:49  eblanco

	* geneid/docs/chapter4/: samples_html/acceptors.html,
	  formats_html/geneid.html: update geneid 1.2

2003-11-04 14:45  eblanco

	* geneid/docs/chapter4/formats_html/gff.html: update geneid v 1.2

2003-11-04 14:45  eblanco

	* geneid/docs/chapter4/formats_html/: xml.html, extended.html:
	  update geneid 1.2

2003-11-04 14:20  eblanco

	* geneid/docs/chapter4/formats_html/geneid.html: update geneid 1.2

2003-11-04 12:50  eblanco

	* geneid/docs/chapter3/index.html: update geneid 1.2

2003-11-04 12:46  eblanco

	* geneid/samples/example3.promoter.gff: update geneid v 1.2

2003-11-04 12:42  eblanco

	* geneid/docs/chapter2/index.html: update geneid v 1.2

2003-11-04 12:41  eblanco

	* geneid/docs/chapter1/index.html: update geneid 1.2

2003-11-04 12:37  eblanco

	* geneid/docs/index.html: update geneid  v 1.2

2003-09-15 11:55  gparra

	* geneid/Makefile: The creation of the ./objects and ./bin
	  directories is now included in the make file.

2003-02-26 14:26  eblanco

	* geneid/src/ScoreExons.c: [no log message]

2003-02-26 12:03  eblanco

	* geneid/src/PrintSites.c: adding default brancches in the Switches
	  in PrintSite

2003-02-26 11:59  eblanco

	* geneid/src/DumpHash.c: adding ......exon = NULL; in
	  getExonDumpHash

2003-02-26 11:58  eblanco

	* geneid/src/Dictionary.c: key and aa set to zero in GetKey and
	  GetAA

2003-02-26 11:56  eblanco

	* geneid/src/CookingGenes.c: adding ..... tmpDNA = NULL;

2003-02-26 11:55  eblanco

	* geneid/src/BuildInternalExons.c: LowestLocalExon to 0

2003-02-26 11:50  eblanco

	* geneid/src/BuildInitialExons.c: Setting LowestLocalExon to 0 the
	  first time

2003-02-26 11:48  eblanco

	* geneid/src/geneid.c: three pointers to NULL when they are not
	  used (compiler warnings)

2003-02-26 11:43  eblanco

	* geneid/src/manager.c: adding the value to this counter:

	  allExons->nORFs = 0;

	  if not selected (option Z)

2003-02-26 11:39  eblanco

	* geneid/src/GetStopCodons.c: increasing the dimension of the array
	  dono (+1)

2002-04-16 18:05  eblanco

	* geneid/src/CookingGenes.c: Setting the LOCUS_gene key in both the
	  predicted protein and cDNA

2002-04-11 16:51  eblanco

	* geneid/src/PrintExons.c: Changing the format for exons belonging
	  to genes: LOCUSNAME_number of gene

2002-04-11 16:34  eblanco

	* geneid/src/ReadSR.c: Fixing an error about MAXEVIDENCES instead
	  of MAXSR

2002-03-20 12:26  gparra

	* geneid/docs/: chapter4/formats_html/extended.html,
	  chapter4/formats_html/geneid.html,
	  chapter4/formats_html/gff.html, chapter4/formats_html/xml.html,
	  chapter4/samples_html/acceptors.html,
	  chapter4/samples_html/evidences.html,
	  chapter4/samples_html/exons.html,
	  chapter4/samples_html/genes.html, chapter4/samples_html/sr.html,
	  chapter4/sequence/test.fa, chapter9/code_html/BackupGenes.html,
	  chapter9/code_html/BuildInitialExons.html,
	  chapter9/code_html/BuildInternalExons.html,
	  chapter9/code_html/BuildORFs.html,
	  chapter9/code_html/BuildSingles.html,
	  chapter9/code_html/BuildSort.html,
	  chapter9/code_html/BuildTerminalExons.html,
	  chapter9/code_html/ComputeStopInfo.html,
	  chapter9/code_html/CookingGenes.html,
	  chapter9/code_html/CorrectExon.html,
	  chapter9/code_html/Dictionary.html,
	  chapter9/code_html/DumpHash.html,
	  chapter9/code_html/FetchSequence.html,
	  chapter9/code_html/GetSitesWithProfile.html,
	  chapter9/code_html/GetStopCodons.html,
	  chapter9/code_html/Output.html,
	  chapter9/code_html/PrintExons.html,
	  chapter9/code_html/PrintSites.html,
	  chapter9/code_html/ReadExonsGFF.html,
	  chapter9/code_html/ReadGeneModel.html,
	  chapter9/code_html/ReadSR.html,
	  chapter9/code_html/ReadSequence.html,
	  chapter9/code_html/RecomputePositions.html,
	  chapter9/code_html/RequestMemory.html,
	  chapter9/code_html/ScoreExons.html,
	  chapter9/code_html/SearchEvidenceExons.html,
	  chapter9/code_html/SetRatios.html,
	  chapter9/code_html/SortExons.html,
	  chapter9/code_html/SwitchFrames.html,
	  chapter9/code_html/SwitchPositions.html,
	  chapter9/code_html/Translate.html,
	  chapter9/code_html/account.html, chapter9/code_html/genamic.html,
	  chapter9/code_html/geneid.h.html, chapter9/code_html/geneid.html,
	  chapter9/code_html/manager.html,
	  chapter9/code_html/readargv.html,
	  chapter9/code_html/readparam.html, chapter9/images/V_orange.gif,
	  chapter9/images/V_silver.gif: added newfiles

2002-03-20 12:20  gparra

	* geneid/: GNU_PL, Makefile, README, docs/index.html,
	  docs/chapter1/index.html, docs/chapter10/index.html,
	  docs/chapter2/index.html, docs/chapter3/index.html,
	  docs/chapter4/index.html, docs/chapter5/index.html,
	  docs/chapter6/index.html, docs/chapter7/index.html,
	  docs/chapter8/index.html, docs/chapter9/index.html,
	  docs/images/SR.jpg, docs/images/geneid.jpg, param/dros.param,
	  param/human1iso.param, param/human3iso.param,
	  samples/example1.fa, samples/example2.evidences.gff,
	  samples/example2.fa, samples/example3.EST1.gff,
	  samples/example3.EST2.gff, samples/example3.EST3.gff,
	  samples/example3.fa, samples/example3.promoter.gff: added
	  newfiles

2002-03-20 11:44  eblanco

	* geneid/src/: SearchEvidenceExons.c, SortExons.c: Forcing ci to
	  get rcs files for cvs repository...

2002-03-20 11:32  eblanco

	* geneid/src/SetRatios.c: Initial revision

2002-03-20 11:18  eblanco

	* geneid/include/geneid.h: FINAL VERSION geneid.h for cvs

2002-02-22 14:48  eblanco

	* geneid/src/readargv.c: Display error when unknown option is
	  selected

2002-02-22 14:41  eblanco

	* geneid/src/readargv.c: Improving the manual

2002-02-20 18:22  eblanco

	* geneid/src/RequestMemory.c: Adding a factor for the D-array
	  calloc called FDARRAY

2002-02-13 08:26  eblanco

	* geneid/src/GetStopCodons.c: Changing (msg_err) NUMSITES for
	  RSITES

2002-02-13 08:25  eblanco

	* geneid/src/GetSitesWithProfile.c: Changing (err_msg): NUMSITES
	  for RSITES

2002-02-04 10:13  eblanco

	* geneid/src/Output.c: ## to # sequence (space)

2002-02-04 10:12  eblanco

	* geneid/src/Output.c: Changing from ## sequence... to # sequence
	  ...

2002-01-29 10:48  eblanco

	* geneid/src/CookingGenes.c: Adding PROMOTER feature to print (if
	  needed, extending elements other than F,I,T and S is easy)

2002-01-18 14:41  eblanco

	* geneid/src/Dictionary.c: "?" changed by "X" (AA)

2002-01-16 09:11  eblanco

	* geneid/include/geneid.h: Increasing BASEVALUES_*_LARGE to 100 000
	  and 50 000

2001-12-18 18:20  eblanco

	* geneid/include/geneid.h: geneid v.1.1. final version: parameters
	  set up for chromosome size

2001-12-18 17:28  eblanco

	* geneid/src/geneid.c: geneid v.1.1. final version:

	  * Routines about G+C measurements are placed at ScoreExons *
	  management of calls to predict exons and signals were moved to
	  manager.c * Setratios goes to SetRatios.c * Output GFF exons and
	  genes are directly read as GFF inputs (evidences)

2001-12-18 17:25  eblanco

	* geneid/src/readparam.c: geneid v.1.1. final version:

	  signal profiles are allowed to contain N's whose transitions are
	  computed while reading params

2001-12-18 17:23  eblanco

	* geneid/src/readargv.c: geneid v.1.1. final version:

	  XML, cDNA, beggar to show memory amount and more new options
	  supported

2001-12-18 17:22  eblanco

	* geneid/src/genamic.c: geneid v.1.1. final version:

	  stop codons between 2 exons are not allowed to exist

2001-12-18 17:19  eblanco

	* geneid/src/: beggar.c, manager.c: Initial revision

2001-12-18 17:18  eblanco

	* geneid/src/account.c: geneid v.1.1. final version

2001-12-18 17:17  eblanco

	* geneid/src/Translate.c: geneid v.1.1. final version: cDNA
	  extraction added

2001-12-18 17:14  eblanco

	* geneid/src/SwitchPositions.c: geneid v.1.1. final version

2001-12-18 17:09  eblanco

	* geneid/src/SwitchFrames.c: geneid v.1.1. final version

2001-12-18 17:05  eblanco

	* geneid/src/ScoreExons.c: geneid v.1.1. final score: * score SR is
	  added after Markov score/filter * there is a min length to use
	  Markov penta/hexanucleotides

2001-12-18 17:00  eblanco

	* geneid/src/: RecomputePositions.c, RequestMemory.c: geneid v.1.1.
	  final version

2001-12-18 16:56  eblanco

	* geneid/src/: ReadGeneModel.c, ReadSR.c, ReadSequence.c: geneid
	  v.1.1. final version

2001-12-18 16:54  eblanco

	* geneid/src/ReadExonsGFF.c: geneid v.1.1. final version: exon
	  group can be one string

2001-12-18 16:47  eblanco

	* geneid/src/PrintSites.c: geneid version 1.1. final version:

	  includes printing partial signals (filled with "*"'s)

2001-12-18 16:41  eblanco

	* geneid/src/PrintExons.c: geneid v.1.1. final version:

	  OUTPUT genes support XML format

2001-12-18 16:39  eblanco

	* geneid/src/Output.c: geneid v.1.1. final version:

	  XML format is supported (OUTPUT)

2001-12-18 16:38  eblanco

	* geneid/src/GetStopCodons.c: geneid v.1.1. final version:

	  partial signals and signals containing N's are detected

2001-12-18 16:37  eblanco

	* geneid/src/GetSitesWithProfile.c: geneid v.1.1. final version:

	  partial signals are detected as well as signals containing N's

2001-12-18 16:34  eblanco

	* geneid/src/: DumpHash.c, FetchSequence.c: geneid v.1.1. final
	  version

2001-12-18 16:29  eblanco

	* geneid/src/: CorrectExon.c, Dictionary.c: geneid v.1.1. final
	  version

2001-12-18 16:27  eblanco

	* geneid/src/CookingGenes.c: geneid v.1.1. final version:

	  includes XML output, cDNA and other features

2001-12-18 16:25  eblanco

	* geneid/src/ComputeStopInfo.c: Initial revision

2001-12-18 16:23  eblanco

	* geneid/src/BuildTerminalExons.c: geneid v.1.1. final version:

	  INPUT sequence to avoid stops between 2 assembled exons

2001-12-18 16:18  eblanco

	* geneid/src/BuildSort.c: geneid v1.1. final version

2001-12-18 16:07  eblanco

	* geneid/src/BuildSingles.c: geneid v.1.1. final version

2001-12-18 16:05  eblanco

	* geneid/src/BuildORFs.c: geneid v1.1. final version

2001-12-18 16:03  eblanco

	* geneid/src/BuildInternalExons.c: geneid v1.1. final version:

	  Input the DNA sequence to check there will not build STOPS among
	  exons

2001-12-18 16:02  eblanco

	* geneid/src/BuildInitialExons.c: geneid v1.1. final version:

	  INPUT the sequence to avoid building STOP codons between 2 exons

2001-12-18 15:57  eblanco

	* geneid/src/BackupGenes.c: geneid 1.1. Final version

2001-10-01 16:44  eblanco

	* geneid/src/geneid.c: [no log message]

2001-07-05 09:53  eblanco

	* geneid/src/readargv.c: fixing vocabulary

2001-06-25 17:48  eblanco

	* geneid/src/ReadGeneModel.c: Adding the reserved word "Infinity"
	  to turn off the DMAX requirement in a GM rule

2001-06-25 15:56  eblanco

	* geneid/include/geneid.h: Adding several defines:

	  cDNA string infinity for DMAX isoContext Memory parameters for
	  chromosome-size and normal-size inputs

2001-04-30 16:49  eblanco

	* geneid/src/Translate.c: Set free rs var

2001-04-30 15:03  eblanco

	* geneid/src/Translate.c: tAA is now a double pointer instead of
	  being an array

2001-04-30 15:02  eblanco

	* geneid/src/CookingGenes.c: Vars tAA and info have been changed
	  into pointers instead of being static arrays.

2001-04-25 14:49  eblanco

	* geneid/src/ReadSequence.c: Fixing readsequence

2001-04-25 10:29  eblanco

	* geneid/src/ReadSequence.c: problems with \r instead of \n

2001-04-25 10:28  eblanco

	* geneid/src/geneid.c: Testing bugs (\r)

2001-04-25 10:04  eblanco

	* geneid/src/readparam.c: testing possible bugs

2001-04-23 15:56  eblanco

	* geneid/src/readargv.c: adding incompatibility option (DG)

2001-04-23 15:12  eblanco

	* geneid/src/CookingGenes.c: Adding the capability of writing cDNA
	  from predicted genes

2001-04-23 15:11  eblanco

	* geneid/src/Translate.c: Fixing GetcDNA working

2001-04-23 10:58  eblanco

	* geneid/src/readargv.c: fixing compilation errors

2001-04-23 10:49  eblanco

	* geneid/src/readargv.c: adding cDNA record in the XML DTD

2001-04-23 10:46  eblanco

	* geneid/src/geneid.c: adding cDNA falg

2001-04-23 10:45  eblanco

	* geneid/src/readargv.c: adding cDNA flag

2001-03-08 16:42  eblanco

	* geneid/src/Output.c: Fixing the beginning of XML header

2001-03-08 16:34  eblanco

	* geneid/src/CookingGenes.c: Fixing XML bugs

2001-03-08 16:33  eblanco

	* geneid/src/readargv.c: fixing XML DTD bugs

2001-03-08 16:18  eblanco

	* geneid/src/readargv.c: Adding incompatibility among printing and
	  XML options

2001-03-08 00:00  eblanco

	* geneid/src/Output.c: Adding this tag: </prediction>

2001-03-07 23:55  eblanco

	* geneid/src/CookingGenes.c: Adding XML features

2001-03-07 22:07  eblanco

	* geneid/src/Output.c: fixing compilation error

2001-03-07 22:05  eblanco

	* geneid/src/readargv.c: adding XML options

2001-03-07 21:57  eblanco

	* geneid/src/Output.c: Adding XML routines

2001-03-07 21:44  eblanco

	* geneid/src/geneid.c: Adding XML flag.

2001-02-14 17:58  eblanco

	* geneid/src/Translate.c: Correction for evidence's translation

2001-02-14 17:45  eblanco

	* geneid/src/PrintExons.c: Not displaying AA info in GFF format

2001-02-14 17:00  eblanco

	* geneid/src/geneid.c: more info on skipping evidences

2001-02-14 16:47  eblanco

	* geneid/src/ReadExonsGFF.c: /* Updating sites to the range
	  0..LengthSequence-1 */

2001-02-14 16:46  eblanco

	* geneid/src/PrintExons.c: Adding conditionals for evidence
	  printing

2001-02-14 16:41  eblanco

	* geneid/src/SortExons.c: Fixing the evidences sorting (shifting
	  -COFFSET)

2001-02-14 16:40  eblanco

	* geneid/src/SearchEvidenceExons.c: Definitely, right version of
	  the conditional.

2001-02-14 15:52  eblanco

	* geneid/src/PrintExons.c: [no log message]

2001-02-14 15:47  eblanco

	* geneid/src/SearchEvidenceExons.c: Deleting OFFSET on <= l2

2001-02-13 18:42  eblanco

	* geneid/src/SearchEvidenceExons.c: Changing < l2 by <=l2+COFFSET
	  because evidences are into (1,L).

2001-02-08 10:58  eblanco

	* geneid/src/SortExons.c: Adding more controls over addition of
	  evidences.

2001-02-07 18:45  eblanco

	* geneid/include/geneid.h: New INFI 99 999999 and adding
	  chromosome-sizes defines for sites and exon-types.

2001-02-07 18:37  eblanco

	* geneid/src/SearchEvidenceExons.c: adding comment

2001-02-07 18:36  eblanco

	* geneid/src/geneid.c: Changing parameters for call
	  SearchingEvidence l2 instead of INFI

2001-02-07 18:28  eblanco

	* geneid/src/DumpHash.c: New hash function to be able to process
	  chromosome-size sequences

2000-12-18 10:37  eblanco

	* geneid/src/BuildORFs.c: Initial revision

2000-10-10 17:51  eblanco

	* geneid/src/ScoreExons.c: Erasing order requirements about SR.
	  For each exon, all the SR(HSP) are read and used.

2000-09-27 15:23  adminmonstre

	* geneid/README.software_geneid: Initial draft for README files on
	  each subdirectory

2000-09-08 12:39  eblanco

	* geneid/include/geneid.h: More high evidence value

2000-09-08 12:38  eblanco

	* geneid/include/geneid.h: Set 10000 for evidences

2000-09-08 12:11  eblanco

	* geneid/src/ReadExonsGFF.c: nothing

2000-09-08 12:10  eblanco

	* geneid/src/ReadExonsGFF.c: fixing this concat(strand):

	  /* Concat the strand after the type */   slen = strlen(saux);
	  saux[slen++] = (pv->vExons+i)->Strand;   saux[slen] = '\0';

2000-09-08 12:07  eblanco

	* geneid/src/Output.c: Adding e-mail address geneid@imim.es

2000-09-08 11:54  eblanco

	* geneid/include/geneid.h: Set NUMEVIDENCES > 0

2000-09-05 12:31  eblanco

	* geneid/src/ScoreExons.c: Adding ...

	  [(endexon>OligoLength_1)?endexon-OligoLength_1+1:endexon]

	  to ScoreExons to avoid getting out of range.

2000-09-01 17:54  eblanco

	* geneid/src/PrintSites.c: changing %5.3 to %5.2

2000-09-01 17:53  eblanco

	* geneid/src/PrintExons.c: Changing %5.3f to %5.2f and AA x - AA x
	  to AA x:x

2000-08-22 12:19  eblanco

	* geneid/src/CookingGenes.c: Changing

	  PrintGExon(start,Name,s,dAA,igen,tAA[nExon][0],tAA[nExon][1],nAA);

	  by

	  PrintGExon(end,Name,s,dAA,igen,tAA[nExon][0],tAA[nExon][1],nAA);

	  It isn't important...

2000-08-22 12:12  eblanco

	* geneid/src/CookingGenes.c: Sorted Printing (Extended flag)

	   PrintSite(start->Acceptor,type1,Name,strand,s,p1);

	  PrintGExon(start,Name,s,dAA,igen,tAA[nExon][0],tAA[nExon][1],nAA);
	   PrintSite(start->Donor,type2,Name,strand,s,p2);

2000-08-22 11:44  eblanco

	* geneid/src/ScoreExons.c: Fixing alpha-bug:

	  isochores[currentIsochore]->OligoDistTran[j][(iniexon)?iniexon-1:0];
					       --------------------------

2000-08-16 09:45  eblanco

	* geneid/src/readparam.c: adding geneid@imim.es

2000-08-08 16:25  eblanco

	* geneid/src/readparam.c: if (nIsochores > xxx)

2000-08-08 16:24  eblanco

	* geneid/src/geneid.c: Adding free()

2000-08-08 16:24  eblanco

	* geneid/src/SortExons.c: Improving: handling memory

2000-08-08 16:23  eblanco

	* geneid/src/ScoreExons.c: Initial revision

2000-08-08 16:22  eblanco

	* geneid/src/RequestMemory.c: Adding OligoIni and OligoTran from
	  MarkovScan

2000-08-08 16:22  eblanco

	* geneid/src/ReadSequence.c: Fixing behaviour of this routine with
	  alotoffastasequences files

2000-08-08 16:20  eblanco

	* geneid/src/ReadSR.c: Allow to use SR with
	  a-lot-of-fasta-sequences files

2000-08-08 16:19  eblanco

	* geneid/src/ReadExonsGFF.c: Improving INPUT of data

2000-08-08 16:19  eblanco

	* geneid/src/PrintExons.c: Initial revision

2000-08-08 16:18  eblanco

	* geneid/src/Output.c: Improving output headers

2000-08-08 16:17  eblanco

	* geneid/src/GetStopCodons.c: Including NUMSITES var

2000-08-08 16:17  eblanco

	* geneid/src/GetSitesWithProfile.c: Adding NUMSITES var

2000-08-08 16:16  eblanco

	* geneid/src/DumpHash.c: Improving of freeing dumpnodes

2000-08-08 16:16  eblanco

	* geneid/src/BuildTerminalExons.c: including exon-type ratios

2000-08-08 16:15  eblanco

	* geneid/src/: BuildInternalExons.c, BuildSingles.c: Including
	  exon-type ratios

2000-08-08 16:15  eblanco

	* geneid/src/BuildInitialExons.c: Including exon-type RATIO

2000-08-08 16:14  eblanco

	* geneid/include/geneid.h: new exon-type RATIOS

2000-07-28 12:56  eblanco

	* geneid/src/ReadExonsGFF.c: adding

	  pv->nvSites =0

	  for many-sequences files

2000-07-26 10:25  eblanco

	* geneid/src/BackupGenes.c: ADDING...

	  if (MAXBACKUPSITES && MAXBACKUPEXONS)

2000-07-26 09:59  eblanco

	* geneid/src/RequestMemory.c: [no log message]

2000-07-26 09:55  eblanco

	* geneid/include/geneid.h: Last changes before distribution(ratios)

2000-07-26 09:54  eblanco

	* geneid/src/account.c: Verify LENGTHSi > OVERLAP.

2000-07-21 13:40  eblanco

	* geneid/include/geneid.h: Increasing BACKUP values

2000-07-18 20:03  eblanco

	* geneid/src/geneid.c: Initial revision

2000-07-18 20:00  eblanco

	* geneid/include/geneid.h: Initial revision

2000-07-12 14:09  eblanco

	* geneid/src/genamic.c: Adding this flag for get more speed,

	  if ((pg->Ga[etype][frame]->Strand !='*') &&

	  when DMAX restriction is checked.

2000-07-11 10:54  eblanco

	* geneid/src/genamic.c: change geneId to geneid

2000-07-07 22:28  eblanco

	* geneid/src/PrintSites.c: Do not print the group 0

2000-07-07 12:44  eblanco

	* geneid/src/readparam.c: Initial revision

2000-07-07 12:37  eblanco

	* geneid/src/ReadExonsGFF.c: Initial revision

2000-07-07 10:20  eblanco

	* geneid/src/: BuildInitialExons.c, BuildInternalExons.c,
	  BuildTerminalExons.c, BuildSingles.c: Initial revision

2000-07-05 11:10  eblanco

	* geneid/src/RequestMemory.c: Initial revision

2000-07-05 10:49  eblanco

	* geneid/src/Output.c: New output header

2000-07-05 10:32  eblanco

	* geneid/src/: Translate.c, account.c, genamic.c, readargv.c:
	  Initial revision

2000-07-05 10:26  eblanco

	* geneid/src/: SearchEvidenceExons.c, SortExons.c, SwitchFrames.c,
	  SwitchPositions.c: Initial revision

2000-07-05 10:22  eblanco

	* geneid/src/: ReadGeneModel.c, ReadSR.c, ReadSequence.c,
	  RecomputePositions.c: Initial revision

2000-07-05 10:18  eblanco

	* geneid/src/: Output.c, PrintSites.c: Initial revision

2000-07-05 10:15  eblanco

	* geneid/src/: FetchSequence.c, GetStopCodons.c: Initial revision

2000-07-05 10:12  eblanco

	* geneid/src/: Dictionary.c, DumpHash.c, GetSitesWithProfile.c:
	  Initial revision

2000-07-05 10:08  eblanco

	* geneid/src/: CookingGenes.c, CorrectExon.c: Initial revision

2000-07-05 09:54  eblanco

	* geneid/src/BuildSort.c: Initial revision

2000-07-05 09:46  eblanco

	* geneid/src/BackupGenes.c: Initial revision

```
