# Day 1

## Questions:

* curiosity: how to we implement the curiosity level bar when recommending books? 
  * Potential suggestion: When curiosity is 5, we suggest neighbor 5-7

* in order to avoid having the same book but another edition being recommended (as KNN would be the closest here, we could do the following:
  * if first word of the title is the same then move to the next closest neighbor
  * or otherwise do not recommend the same author 