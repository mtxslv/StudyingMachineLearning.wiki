For an example, let's suppose the following data:
* There are 6 products (R1,R2,R3,R4,R5 and R6);
* There are 3 "training set" users (Bob, Chris and Diana);
* The query instance is Alice's ratings on the 5.

| User/Product | R1 | R2 | R3 | R4 | R5 | R6 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
| Alice  | 2  | - | 4 | 4 | - | 5 |
| Bob | 1 | 5 | 4 | - | 3 | 4 |
| Chris  | 5 | 2 | - | 2 | 1 | - |
| Diana | 3 | - | 2 | 2 | - | 4 |

But the data does not come in this table format. Actually, let's imagine a log file where each row are: _movieID_, _customerID_,_rating_.

Our data, then, come in the following format:
| _movieID_ | _customerID_ | _rating_ |
| :---: | :---: | :---: |
| 1 | 2 | 1 |
| 2 | 2 | 5 |
| 3 | 2 | 4 |
| 5 | 2 | 3 |
| 6 | 2 | 4 |
| 1 | 3 | 5 |
| 2 | 3 | 2 |
| 4 | 3 | 2 |
| | | |
| | | |
| | | |
| | | |