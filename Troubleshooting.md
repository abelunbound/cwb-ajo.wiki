
View GCP AppEngine errorlog - verify build was successful
run code in terminal or gitbash to view application logs for other errors aside from build error. one time I got err
gcloud app logs tail -s default

One time I got error 504 - turns out a dependency missing. fixed by adding to requirements.txt

Consider adding to build pipeline
pip freeze > requirements.txt