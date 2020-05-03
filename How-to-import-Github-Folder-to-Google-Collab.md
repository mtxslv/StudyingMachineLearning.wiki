Sometimes is useful to import gihub folder to google collab, because our code is already on github.
Suppose we want to use ```MtxslvNode()``` class. Then you must copy and paste the next cell:
```
#this is for the purpose of getting MtxslvNode file
%cd /content/
%rm -r StudyingMachineLearning/
!git clone https://github.com/mtxslv/StudyingMachineLearning.git
% cd StudyingMachineLearning/PaulGAllenSchool/DecisionTrees/codes
``` 

Notice I also erase previous folders with same name. It is important to do that to avoid importing the same folder repeatedly.
* ```%cd /content/```: open the _content_ folder (imported files stay there, when you're using collab)
* ```%rm -r StudyingMachineLearning/```: remove non-empty StudyingMachineLearning previous directory
* ```% cd StudyingMachineLearning/PaulGAllenSchool/DecisionTrees/codes```: open folder with desired file