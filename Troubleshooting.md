
* View GCP AppEngine errorlog - verify build was successful
* run code in terminal or gitbash to view application logs for other errors aside from build error. 
`gcloud app logs tail -s default`

One time I got error 504 - turns out a dependency missing. fixed by adding to requirements.txt but needed a way to 

Consider adding to build pipeline
pip freeze > requirements.txt

(Final solution - added a pre-commit hook as part of the Continous Integration (CI) process) which adds the gunicorn library to the requirements.txt pre deployment
*** there is a need to update the pre commit hook location to one that can be used by others whoo clone the repo***
<img width="686" alt="Screenshot 2025-03-25 at 23 35 08" src="https://github.com/user-attachments/assets/56fa8ba0-62f9-42ef-807c-a3d8ecc9f598" />

When code is pushed to the repo it deploys as usual
