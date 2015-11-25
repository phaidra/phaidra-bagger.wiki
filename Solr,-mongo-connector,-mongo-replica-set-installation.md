1. Solr

   1.1 Install Solr version 5.3.1 or newer ( https://cwiki.apache.org/confluence/display/solr/Installing+Solr ) and start it(on ubuntu: solr start). Create solr core at http://localhost:8983/solr/#/~cores/ e.g. my_sorl_core. 
Notice: Pay attention to create a directory in solr root directory with same name as core (e.g. /Documents/solr-5.3.1/server/solr/my_sorl_core), inside this directory create empty 'data' directory(e.g. /Documents/solr-5.3.1/server/solr/my_sorl_core/data) and for default solr configuration copy config directory from demo core to your core directory. Demo core directory is in solr root directory)

   1.2 Add in sorl schema file(on ubuntu: installation_directory_of_solr-5.3.1$ vim server/solr/my_sorl_core/conf/managed-schema) following configuration:
https://github.com/phaidra/phaidra-bagger/blob/master/etc/solr/managed-schema

   1.3. Save it and restart Solr(on ubuntu: solr stop and after that solr start)
  
2.  MongoDb replica set

   For mongo-connector is required at least one MongoDb replica set.
    https://docs.mongodb.org/manual/tutorial/deploy-replica-set/ 
   Close existing mongoDb if runing! and then start replica set
   (on ubuntu: /srv/mongodb$ mongod --port 27017 --dbpath /srv/mongodb/rs0-0)
3.  Mongodb-connector 

   Install it from: https://github.com/mongodb-labs/mongo-connector 
   
   Modify&Compile solr_doc_manager.py,We need do convert 'update' and 'create' fields time format to iso8601
   
   3.1. Modify file solr_doc_manager.py (on ubuntu: /usr/local/lib/python2.7/dist- packages/mongo_connector/doc_managers/solr_doc_manager.py) to look like this:
       https://github.com/phaidra/phaidra-bagger/blob/master/etc/mongo-connector/solr_doc_manager.py

   3.2. Save and compile it(on ubuntu: python -m py_compile solr_doc_manager.py)

   3.3. Start mongo-connector (on ubuntu: mongo-connector -v -m localhost:27017 -t http://localhost:8983/solr/my_solr_core --auto-commit-interval=0 -d solr_doc_manager -n bagger.bags --verbose)

   3.4  Find errors in mongo-connector.log

Nice tutorial: http://geniuscarrier.com/real-time-search-with-mongodb-and-solr/