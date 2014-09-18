The audio files for WNU are stored on Amazon AWS S3 service.

To use S3 with Heroku, you need to set auth keys:

heroku config:set AWS_ACCESS_KEY_ID=XXXX AWS_SECRET_ACCESS_KEY=YYYY --app ZZZZ

where ZZZZ = your app instance i.e. quiet-cove-8120

[more on this here](https://devcenter.heroku.com/articles/s3)