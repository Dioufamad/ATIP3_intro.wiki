This part poses what we need to engineer, from a relatively extended list of genomic features, a reduced list of features that each one, directly or in synergy with other features, has a certain relevance to the tumor progression. This is feature selection. 

Multiples ways can be borrowed to achieve it. We choose to focus on the ways focusing on deducing the selection from the relevance with the progression observed. Many classes of methods can perform differentially such a task. They will differ in performance in regards to the same set of data treated but also in how complete is the selection they realise. Our objective is to capture the most complete and still interpretable molecular signature in relation to the progression of the tumor; yet for subsequent analysis and routine work, the selection should be as succinct as possible; finally performance issues to be avoid, the solutions proposed should be as efficient as possible also. 

This last point on performance suggest to perform trials on methods from the most easy implementations to the most complex algorithms. In regards to the work (cite), that order could be proposed as such : 
- the class of the univariate tests
- the class of the multivariate tests
- the class exploiting a supervised learning approach
- the class exploiting a previous knowledge based approach
- the class of methods as a joint of some of these

Another step that is important is the optimisation of the solutions. This optimization is two-fold :  

The first aspect is that for each method, we need the best tuning in the proper meaning of the term if the method has ways to be tuned. This, knowing that, this most adequate tuning has to be set for each problem. A problem is the union of the condittions underlying a test : mainly it is the inquiry and the data specificities,  (with a focus to be made on the classes of computationnal problems in it and the completeness of the datasets). The result is a ranking inside each class of the methods when a specific problem is considered.

NB : One should also note that the results can easily vary even with minimal configuration changes. Also, synthetic benchmark results only serve to tell the overall performance of each GPU. The real-world suitability of the workstation notebook for a particular workflow needs to be evaluated before purchasing.

The 2nd aspect is that even though a clear preference usually motivates to go from a class to another when choosing methods (the speed of the univariate tests or the ability of the supervised learning methods to select larger subsets of variables than were not easily put joined when using the univariates), a joint ranking of the methods across the classes studied can provided a more clearer choice. Hence, it is preferred, for a specific problem to rank the methods tuned accross classes of problems.



