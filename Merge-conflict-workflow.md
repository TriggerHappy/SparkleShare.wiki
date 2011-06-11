##Merge Conflict Workflow Idea #1

When conflicts occur, for example between SparkleShare/folder/file.txt and SparkleShare/folder/file.txt' instead of leaving these files in their existing directory they are moved to a non-synced local directory on each host called Merge-Conflicts.

The top level subdirectories of Merge-Conflicts are timestamp ordered. Second level directories contain descriptive generated names, third level directories are revision ordered, fourth level directories retain content. For example,  
  
Merge-Conflicts/2011-03-15/folder-file.txt/A/file.txt  
Merge-Conflicts/2011-03-15/folder-file.txt/B/file.txt  
  
Merge-Conflicts/2011-05-10/web-index.html/A/index.html  
Merge-Conflicts/2011-05-10/web-index.html/B/index.html  
  
When a user notices the removal of a file into the Merge-Conflicts directory, the resolution of the conflict is achieved by dragging the correct file back into it's correct location within the SparkleShare/ directory. 

No data is lost as all hosts retain a local time-ordered copy of conflicted data. The process facilitates file system organisation and decreases redundancy/confusion with a contextual timeline narrative for modified files. 