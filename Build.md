* Initial end to end flow was good and successful
* There were few changes that were needed to get the best results, and henceforth the changes are made wherein we faced few challenges as well
* Elastic Search was implemented and configuring that according to requirement was a bot tricky
* Topic modelling needs to get automated, so we implemented auto LDA using coherence score for automation
* Snippets to map with previous articles was also important to eliminate the duplicity issues. This was implemented using similarity method.
* Flow was tweaked a bit to introduce the category importance as a filter, which when passed through each category first and formed snippets then.
* Deployment was also been challenging, faced many issues with Heroku, solved them accordingly.
* Similarity checker was iterating over many times for more time as there were many combinations to check, so descoped a bit of this functionality
* There are challenges with directly adding the scripts to the tasks of the worker. Scripts that run perfectly fine locally might not immediately work on Heroku without some changes.
* One change that was needed is switching the LDA model training from a multicore process to a single core process since Heroku did not allow for child processes to be performed.
* The original redis that was implemented used 5Mb, but we were receiving warnings of exceeded memory quota. This was upgraded to one with 25Mb of memory. Despite this, we are still getting this warning. However, it does not affect the data being pulled. It only affects the efficiency at which this is done. Other redis that have more memory are no longer free to implement.
* Duplication of snippets was an issue. This was solved by addressing it before snippets are actually being made. Article content is checked before being inserted into the database.
* Since deployment on Heroku takes about 30 minutes to build, each change needs that amount time to ensure that it works. To make this easier, a local version was created for testing general inputs and outputs.