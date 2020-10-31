1. Basic sketch of the skeleton helped us.
2. We didn't spend more time selecting the technologies to use, instead, we used the ones which worked better previously from our experience.
3. Heroku was new to most of us, one of our team members took charge of that and we learned it very quickly.
4. Doing automated deployment of the GitHub repository on Heroku was a challenge to perform via the Enterprise version, as the actions tab that is required for the CI/CD deployment was not available in the Enterprise version.
5. Created a script for a crawler to scrape the news from selected sources of websites and automated this task by deploying on Docker and saving the raw data in MongoDB.
6. The initial idea was to have separate collections for each category of news but this may be changed and all the raw data will be stored in one db and collection.
7. Spent a lot of time for research on techniques for Article Curation and Article Aggregation.
8. There was a certain confusion for the requirement from us as a team but we were able to clear that out.
9. Deployment of the Docker image using Github's actions was surprisingly easy to do initially. Timeout issues came up due to the task of web scraping which takes longer than 500ms.
10. Deploying a task that requires more than 500ms will not run properly on Heroku. Due to this, the connection would timeout when web scraping was performed. To fix this, the task of web scraping needed to be delegated to a worker. Deployment took longer than expected due to having to learn how to create workers. The worker used in the end was created with Celery.
11. To queue the tasks of the worker, Redis was integrated with the Heroku app.
12. Creation of the worker was more complicated than what is found in the usual documentation since we are including it in a CI/CD workflow. The difficulty with the CI/CD workflow comes from having a second Docker image to specifically run the worker. An additional Dockerfile needed to be added to the repo.
13. Having to create two Docker images to run the application and the worker caused an issue with the connection to MongoDB. This was solved by initializing the MongoDB in the context of the Docker image of the worker.

![API_Docker_Heroku](https://github.com/nervecentergarage/structured-journalism-article-production/blob/main/Documentation/Solution/API_Docker_Heroku.png?raw=true)

Current Flask Heroku application workflow

- The deployment is done through Github Actions through docker.yml. This pushes two Docker images. One for the web application and one for the worker. Once deployed, the web application will send jobs to the Job Queue. Once enqueued, jobs will be sent to the worker to perform. This allows us to avoid the timeout issue faced with Heroku.

