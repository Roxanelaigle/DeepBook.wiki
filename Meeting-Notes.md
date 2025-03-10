# Day 1

## Questions:

* curiosity: how to we implement the curiosity level bar when recommending books? 
  * Potential suggestion: When curiosity is 5, we suggest neighbor 5-7

* in order to avoid having the same book but another edition being recommended (as KNN would be the closest here, we could do the following:
  * if first word of the title is the same then move to the next closest neighbor
  * or otherwise do not recommend the same author 


## Decisions 

* curiosity: we are using 3 levels for now
  * level 1: same genre, closest neighbor using CamemBERT for the description (instead of word2vector) 
  * level 2: any genre, closest neighbor using CamemBERT for the description (instead of word2vector) 
  * level 3: different genre, KNN of 5%
  * --> important: potentially add an if function if the first word of the title is the same to avoid choosing the same book which is just a different version (see question in the second bullet point above)

