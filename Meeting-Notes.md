**25th May**
- updated git
- first centrifuge run on 14813 [link](https://docs.google.com/spreadsheets/d/1UXej1TpQt0CWniMv8EHpsC5AXMeVzUHcoRjtWJMRFyg/edit?usp=sharing)
-the .out file [link](https://drive.google.com/file/d/1n3hM8bjpbIJshiQWyWmd1khNG4PfQHnG/view?usp=sharing)

**10th April**
- Good news on the promethion run!
- Working with minimap as we wait for the other runs (short+long reads)
1. incorporated changes in the command line script while running minimap2 for ont reads
2. I was still running into the truncated file error: would use --bam-fix work from [here](https://github.com/philres/ngmlr/issues/75)?


**26th April**
- Re-running minimap and samtools- problem with these, not the raw reads (currently running!)
- Centrifuge before and after reports are the same- re-ran shasta with this input, BUSCO score before polishing is C:59.5%[S:47.5%,D:12.0%],F:8.5%,M:32.0%,n:425
- Ran redbean(wtdbg2), got ~1Gb as assembly size
- Running flye with additional polishing

From the [Flye manual](https://github.com/fenderglass/Flye)

`Flye 2.8 release (04 Aug 2020)`

`Improvements in contiguity and speed for PacBio HiFi mode
Using the --meta k-mer selection strategy in isolate assemblies as well. This strategy is more robust to drops in coverage/contamination and reqires less memory
1.5-2x RAM footprint reduction for large assemblies (e.g. human ONT assembly now uses 400-500 Gb)
Genome size parameter is no longer required (it is still needed for downsampling though --asm-coverage)
Flye now can occasionally use overlaps shorter than "minOverlap" parameter to close disjointig gaps
Various improvements and bugfixes`

Looking at this, I think the meta flag is to just make it more robust in assembly, but not bin potential contaminants.

**18th April**

- The raw reads don't map to flye/shasta+promethion reads
- Ran a QC check on the unclassified centrifuge output 
[Centrifuge stat](https://docs.google.com/spreadsheets/d/1dP9y-3flTyNhfmaKZOK45OC5iAiRfZo9EIfqhqbUwi8/edit?usp=sharing)
- BUSCO 5 running on unclassified output

**12th April**

- Quast comparison of Flye_2.4.2 and Flye_2.8:
1. [executable file](https://docs.google.com/document/d/1xWNStzQdzgL_h4GJnhco14o16382x1eKSWoEFt65ONQ/edit)
2. [.out file](https://docs.google.com/document/d/1MEiITAhRbrlFLkBK28Emo8tQgZ0yfzSK9hDTeyOa_ko/edit)
3. [report.txt](https://docs.google.com/document/d/1SvUFTiV4buoqheyGntxg1EwaRYWD_-I8w--aq8_1Ef0/edit)
4. all output /projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/flye/promethion_only/quast_flye_2.4.2_and_2.8/quast_comparison3

- Quast comparison of Flye_2.4.2  and Flye_2.8 with 'conserved-genes-finding' flag
1. [executable file](https://docs.google.com/document/d/1pV6ofHsPMqiqJFeZzA4tMmRTOfU6C-jEFoHUAD-iGSo/edit)
2. [.out file](https://docs.google.com/document/d/1M4PuY742JEnpc7Y7ihzJGosZOzrT092dAFASClrm41c/edit)

- BUSCO of flye 2.8: 
1. Eukaryota: C:98.4%[S:60.8%,D:37.6%],F:1.2%,M:0.4%,n:255
2. Viriplantae: C:88.9%[S:60.7%,D:28.2%],F:2.4%,M:8.7%,n:425
- Medaka polishing:
1. Eukaryota: C:99.2%[S:58.0%,D:41.2%],F:0.8%,M:0.0%,n:255
2. Viridiplantae: C:87.5%[S:58.6%,D:28.9%],F:3.5%,M:9.0%,n:425
- Minimap results

Assembler | Input reads | Alignment rate
-- | -- | --
Flye | Flongle | 99.69 %
Flye | Promethion | truncated file
Shasta | Promethion | truncated file
Shasta | Flongle | 95.23 %

**5th April**
- [Quast comparison of flye 2.4.2 and 2.8](https://drive.google.com/drive/u/0/folders/1q1vVv60VGKPy6rOcbSxf_pC56v62vlqX)

- Busco for flye 2.4.2 results:
        C:69.2%[S:54.8%,D:14.4%],F:12.9%,M:17.9%,n:425
        294     Complete BUSCOs (C)
        233     Complete and single-copy BUSCOs (S)
        61      Complete and duplicated BUSCOs (D)
        55      Fragmented BUSCOs (F)
        76      Missing BUSCOs (M)
        425     Total BUSCO groups searched

- [Nanoplot on unclassified reads](https://docs.google.com/spreadsheets/d/11go67Dql56dhhBo1JlUH7nulwTDp2iDw1IhnIql3CwQ/edit#gid=1486835272)

Total number of bases: 41,304,195,499

Genome size | Coverage 
-- | --
500Mb	| 82X 
1Gb |	41X 
1.5Gb	|27X
2Gb	|20X

- BUSCO - unexpected errors?
- Medaka running on flye_2.8
- minimap running (for flye, flongle reads matched 99.6%, waiting on others)

**29th March**

1. Flye 2.4.2- genome size: 2178938013 (Quast); busco: C:81.9%[S:63.9%,D:18.0%],F:12.2%,M:5.9%,n:255 (eukaryota)
2. Flye 2.8- genome size: 2246771060; busco:  C:98.4%[S:60.8%,D:37.6%],F:1.2%,M:0.4%,n:255
3. Flye 2.8, promethion, meta- ran into a memory error, rerunning currently with himem
4. Flye 2.8, promethion+flongle (separate reads), meta- no contigs formed, error message says: “please check if the read type and genome size parameters are correct”

In comparison, quast analysis on the Shasta run with just promethion reads: 507886931


**22nd March Update**
- There was confusion between input files for the flye runs. We figured out what the two input files were, and changed the flye runs accordingly. This would most likely be the reason behind the varied statistics on the different flye runs. 
- Renamed and performed nanoplot on another centrifuge run
- Currently running

    1. Flye 2.4 + promethion

    2. Flye 2.8.3 + promethion + flongle

    3. Flye 2.8.3 + promethion + meta

    4. Flye 2.8.3 + promethion + flongle + meta

- The Shasta assembly was run with promethion input, which could explain why this didn't end in an error of duplicate IDs, and had good/reasonable assembly
- Why/How did the flye assemblies get an inflated genome size as a result of adding flongle reads?

**18 March Update**
- [x] Busco results with viridi for Flye 2.7 are not good: C:9.4%[S:8.9%,D:0.5%],F:21.6%,M:69.0%,n:425

**14 March Update**
- [x] Flye 2.7 was successful with nanopore data without flongle data. 
- [x] Quast results for 2.7 available [here](https://docs.google.com/document/d/1Atupo175RKeSGnYZIgomzaPDorSMHvy5RcG-eP7waMg/edit)
- [x] BUSCO results for flye 2.4.2: `C:78.1%[S:62.4%,D:15.7%],F:15.7%,M:6.2%,n:255 (euk)`
- [x] BUSCO results for flye 2.4.2: `C:68.7%[S:52.0%,D:16.7%],F:11.5%,M:19.8%,n:425(viridi)`
- [x] QUAST results: 


***

`Assembly                    assembly`

`# contigs (>= 0 bp)         29328`

`# contigs (>= 1000 bp)      29189`

`# contigs (>= 5000 bp)      28840`

`# contigs (>= 10000 bp)     27704`

`# contigs (>= 25000 bp)     24149`

`# contigs (>= 50000 bp)     15077`

`Total length (>= 0 bp)      2184453503`

`Total length (>= 1000 bp)   2184358930`

`Total length (>= 5000 bp)   2183365246`

`Total length (>= 10000 bp)  2174783735`

`Total length (>= 25000 bp)  2111304240`

`Total length (>= 50000 bp)  1770575041`

`# contigs                   29309`

`Largest contig              7196962`

`Total length                2184446541`

`GC (%)                      45.84`

`N50                         96880`

`N75                         57623`

`L50                         5217`

`L75                         12618`

`# N's per 100 kbp           0.06`

***


**1st March Update**
- [x] Flye version 2.4.2 was successful with Promethion

*Things to do*
- [ ] do the polishing with flye, use flongle header names that Niki made
- [ ] run it again with the newest version of flye
- [ ] compare to shasta BUSCO, QUAST
- [ ] align back to the genome (minimap)
- [ ] check BUSCO for duplications


**22nd February Update**
- [x] Ran flye versions 2.4.2, 2.5 and 2.8 with flongle+promethion runs
> Error message: Duplicate IDs

> ``[2021-02-21 11:28:02] ERROR: The input contain reads with duplicated IDs. Make sure all reads have unique IDs and restart. The first problematic ID was: bd4ee7bf-ada1-49db-bd5b-919fdf8cd44f``

- [x] Ran flye versions 2.4.2, 2.5, and 2.8 with promethion runs
> Error message: Not able to open input files (?) I used chmod 775, and tried chmod a+rw!

> ``[2021-02-22 07:40:18] root: ERROR: Can't open /projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/centrifuge/abv_fungi_unclassified_reads_from_centrifuge/2020NOV11_Goffinet_3798A_PAG01750_all_unclassified.fastq``

- [ ] nanoplot on unclassified fastq
- [ ] check with the newest flye version
- [ ] use --debug flag

**14th February Update**
- [x] Run Flye using only the full nanopore run (excluding the flongle data)
Results in a new error message. Error file [here](https://docs.google.com/document/d/1oPEs3NoWKdqqQg1PMPTYGtvmIZQBaaf8Uw_SRc23WjE/edit)

**11th February Update**
- [x] Run Flye with one version older
- [x] Run Flye using only the full nanopore run (excluding the flongle data)
- [ ] Run Flye using SeqIds that are more standard 

**8th February Update**
- [x] medaka polishing of the shasta assembly
- BUSCO before medaka polishing against viridiplantae: C:60.0%[S:46.8%,D:13.2%],F:7.1%,M:32.9%,n:425
- BUSCO after medaka polishing against viridiplantae: C:65.9%[S:51.5%,D:14.4%],F:5.2%,M:28.9%,n:425
- [x] BUSCO running for the shasta assembly

**25th January Update**
- [ ] medaka polishing of the shasta assembly
- [ ] BUSCO running for the shasta assembly
- [ ] flye debugging- zero errors found

Possible solutions- may be contaminants? python errors? 

- [Initial Stats before Sequencing- Flongle data](https://docs.google.com/spreadsheets/u/1/d/1cM6nhRrUKnQcvcTmS2nZ1lNUeYKa9WHmS3UbRELYxeI/edit?usp=drive_web&ouid=103815885618833534680)
- [Centrifuge Stats](https://docs.google.com/spreadsheets/u/1/d/11go67Dql56dhhBo1JlUH7nulwTDp2iDw1IhnIql3CwQ/edit?usp=drive_web&ouid=103815885618833534680)
- [Assembly Stats](https://docs.google.com/spreadsheets/d/18px8Unlwzny7Mnu992Y85ujnlOxSAIqyKWWtMOivWUA/edit#gid=0)


