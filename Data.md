## Backups

Automating MongoDB backups using Node.js. Mongodump is a MongoDB utility to create a backup of the content of a database. The procedure primarily involves two steps: leveraging the mongodump utility for data backup and scheduling these backups with the cron job scheduler.

The initial step requires the use of MongoDB’s inbuilt utility, mongodump, to generate a backup of the entire database. This backup, also known as a “dump,” is saved in a backup folder that houses your database collections.

To kick off, construct a backup directory named ‘database-backup’ to hold the archive produced by mongodump.

## References

- https://www.mongodb.com/docs/manual/tutorial/backup-and-restore-tools/

- https://www.mongodb.com/docs/database-tools/mongodump/#mongodb-binary-bin.mongodump

- https://medium.com/@rupaak/mongodb-dump-and-restore-using-mongodump-and-mongorestore-18ebb02b60f9

- https://levelup.gitconnected.com/how-to-set-up-scheduled-mongodb-backups-with-a-bit-of-node-js-b81abebfa20