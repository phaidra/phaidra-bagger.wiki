1. Install Solr and start it(on ubuntu: solr start)
   https://cwiki.apache.org/confluence/display/solr/Installing+Solr
2. Install MongoDb replica set(for mongo-connector is required at least one)
   https://docs.mongodb.org/manual/tutorial/deploy-replica-set/
   Close existing mongoDb if runing! and then start replica set
   (on ubuntu: /srv/mongodb$ mongod --port 27017 --dbpath /srv/mongodb/rs0-0)
3. Install mongodb-connector https://github.com/mongodb-labs/mongo-connector
   Modify&Compile solr_doc_manager.py
   We need do convert 'update' and 'create' fields time formtat to iso8301

   3.1. Open doc_managers (on ubuntu: /usr/local/lib/python2.7/dist-  packages/mongo_connector/doc_managers/solr_doc_manager.py)