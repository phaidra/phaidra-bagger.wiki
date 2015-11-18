1. Install Solr and start it(on ubuntu: solr start)
   https://cwiki.apache.org/confluence/display/solr/Installing+Solr
2. Install MongoDb replica set(for mongo-connector is required at least one)
   https://docs.mongodb.org/manual/tutorial/deploy-replica-set/
   Close existing mongoDb if runing! and then start replica set
   (on ubuntu: mongod --port 27017 --dbpath /srv/mongodb/rs0-0 --replSet rs0)
2.