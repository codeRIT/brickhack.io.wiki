Steps to download resumes for Sponsor book:

```bash
# SSH into the box
dokku enter brickhack-prod web
mkdir /app/tmp/resumes/
rails c
```

Once in the Rails console:

```ruby
qs = Questionnaire.where("can_share_info = 1").where("can_share_info = 1")
qs.count # Verify the number of questionnaires that checked in & shared info
qs.each { |q| q.resume? && q.resume.copy_to_local_file('original', "tmp/resumes/#{q.id}-#{q.resume_file_name}") }
# Will print log of each file downloaded
exit
```

Back in the shell session, still inside the `brickhack-prod` container:

```bash
zip -r /app/tmp/resumes.zip /app/tmp/resumes/
# Take note of the container ID in the hostname - e.g., "c06fe90506ab" in "herokuishuser@c06fe90506ab:~$"
exit
```

Back in the original shell session:

```bash
sudo su dokku
docker cp container_id:/app/tmp/resumes.zip ~/resumes.zip
exit
```

Then, just copy the file at /home/dokku/resumes.zip to your machine.