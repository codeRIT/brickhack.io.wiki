Steps to download resumes for Sponsor book:

```
dokku enter brickhack-prod web
mkdir /app/tmp/resumes/
rails c
qs = Questionnaire.where("can_share_info = 1").where("can_share_info = 1")
qs.each { |q| q.resume? && q.resume.copy_to_local_file('original', "tmp/resumes/#{q.id}-#{q.resume_file_name}") }
^C # 
