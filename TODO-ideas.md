--
Extend esl-ssplit.pl so that it can replicate esl-sqfile-randomize.pl which is just too slow for practical use for very large datasets (100s of Gbs, like nt): 
- run esl-seqstat -a to get all sequence names in the file
- run esl-selectn -n N on the esl-seqstat -a output where N is the number of sequences, so all sequence names are output in random order to a new file, then parse that output the way esl-ssplit does, keeping track of lengths to create M new sfetch files, then output a script that will submit the M sfetch jobs to create all files in parallel? Will this make it faster, or not? I'd have to experiment running this strategy in serial vs this strategy in parallel vs esl-ssplit.pl vs esl-sqfile-randomize.pl. 
--


