The steps to estimate the rating are:
1. Define _active user_ (subscript a) and his/her _movie_ (subscript j) to be rated.
2. Initiate _estimation_ as the mean of _active user_ votes
3. Get all users' ID from the training set 
4. For each user, do:
    - Get his/her votes (set of logs)
    - If he/she voted in the _movie_ defined above, do:
        - Get Movies both users (active one and training one) voted in and, if this set is not empty:
          - calculate ```w(a,i)``` and the difference between the user vote on the iterating movie and his/her average.
5. If there is correlations:
    - Compute normalizing factor _k_.
6. If there are correlations and differences:
    - Add weighting factor to the estimate of active user rate on _movie_.
7. Return estimation