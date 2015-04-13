The audio files for WNU are stored on Amazon AWS S3 service.

To use S3 with Heroku, you need to set auth keys:

heroku config:set AWS_ACCESS_KEY_ID=XXXX AWS_SECRET_ACCESS_KEY=YYYY --app ZZZZ

where ZZZZ = your app instance i.e. quite-retreat

[more on this here](https://devcenter.heroku.com/articles/s3)

Once set-up, the audio files need to match the sound-config.json that is auto-generated from _/sound.html