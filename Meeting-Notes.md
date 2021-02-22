- [Initial Stats before Sequencing](https://docs.google.com/spreadsheets/u/1/d/1cM6nhRrUKnQcvcTmS2nZ1lNUeYKa9WHmS3UbRELYxeI/edit?usp=drive_web&ouid=103815885618833534680)
- [Centrifuge Stats](https://docs.google.com/spreadsheets/u/1/d/11go67Dql56dhhBo1JlUH7nulwTDp2iDw1IhnIql3CwQ/edit?usp=drive_web&ouid=103815885618833534680)
- [Assembly Stats](https://docs.google.com/spreadsheets/d/18px8Unlwzny7Mnu992Y85ujnlOxSAIqyKWWtMOivWUA/edit#gid=0)

**22nd February Update**
- [x] Ran flye versions 2.4.2, 2.5 and 2.8 with flongle+promethion runs
Error message: Duplicate IDs

`[2021-02-21 11:20:52] DEBUG: Running with minimum overlap 5000`
`[2021-02-21 11:20:52] DEBUG: Metagenome mode: N`
`[2021-02-21 11:20:52] INFO: Reading sequences`
`[2021-02-21 11:28:02] ERROR: The input contain reads with duplicated IDs. Make sure all reads have unique IDs and restart. The first problematic ID was: bd4ee7bf-ada1-49db-bd5b-919fdf8cd44f`
`-----------End assembly log------------`
`[2021-02-21 11:28:10] root: ERROR: Command '['flye-assemble', '--reads', '/projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/centrifuge/ppyriforme_all_reads.fastq', '--out-asm', '/projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/flye/flye_2.5/00-assembly/draft_assembly.fasta', '--genome-size', '550000000', '--config', '/isg/shared/apps/flye/2.5/Flye/flye/config/bin_cfg/asm_raw_reads.cfg', '--log', '/projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/flye/flye_2.5/flye.log', '--threads', '20', '--min-ovlp', '5000', '--kmer', '17']' returned non-zero exit status 1`

- [x] Ran flye versions 2.4.2, 2.5, and 2.8 with promethion runs
Error message: Not able to open input files (?) I used chmod 775, and tried chmod a+rw!
`[2021-02-22 07:40:18] root: INFO: Starting Flye 2.5-release`
`[2021-02-22 07:40:18] root: DEBUG: Cmd: /isg/shared/apps/flye/2.5/Flye/bin/flye --nano-raw /projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/centrifuge/abv_fungi_unclassified_reads_from_centrifuge/2020NOV11_Goffinet_3798A_PAG01750_all_unclassified.fastq --out-dir flye_2.5 --threads 20 --genome-size 550m`
`[2021-02-22 07:40:18] root: ERROR: Can't open /projects/EBP/Wegrzyn/Moss/ppyriforme/assembly/centrifuge/abv_fungi_unclassified_reads_from_centrifuge/2020NOV11_Goffinet_3798A_PAG01750_all_unclassified.fastq`

**14th February Update**
- [x] Run Flye using only the full nanopore run (excluding the flongle data)
Results in a new error message. Error file [here](https://docs.google.com/document/d/1oPEs3NoWKdqqQg1PMPTYGtvmIZQBaaf8Uw_SRc23WjE/edit)

**11th February Update**
- [ ] Run Flye with one version older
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




