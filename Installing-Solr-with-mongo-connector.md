All commands are examples from Ubuntu.

## Solr   

1. [Install solr](https://cwiki.apache.org/confluence/display/solr/Installing+Solr) version 5.3.1 or newer and start it.  

    ```bash
    $ sudo bash
    $ service solr start
    $ su solr
    $ cd /opt/solr-5.3.1/bin
    $ ./solr create -c bagger  
    
    Setup new core instance directory:  
    /var/solr/data/bagger  
    
    Creating new core 'bagger' using command:  
    http://localhost:8983/solr/admin/cores?action=CREATE&name=bagger&instanceDir=bagger
    
    {
      "responseHeader":{
        "status":0,
        "QTime":1892},
      "core":"bagger"}
    
    ```  
1. In the created core, replace /var/solr/data/bagger/conf/managed-schema with our [managed schema](https://github.com/phaidra/phaidra-bagger/blob/master/etc/solr/managed-schema)

1. Restart solr
  
## MongoDb replica set
  
At least one MongoDb [replica set](https://docs.mongodb.org/manual/tutorial/deploy-replica-set/) is required for mongo-connector.  

1. Start mongodb from commandline (using the service and /etc/mongod.conf wasn't working)  

    ```bash
    $ sudo mongod --replSet "rs0" --dbpath /var/lib/mongodb
    ```  

1. Log in to mongo and initialize replica set  

    ```bash
    $ mongo
    > rs.initiate()
    ```
1. Check the replica set is configured  

    ```bash
    rs.conf()
    ```  

##  mongodb-connector 

1.  [Install mongodb-connector](https://github.com/mongodb-labs/mongo-connector). 
   
2. Replace /usr/local/lib/python2.7/dist-packages/mongo_connector/doc_managers/solr_doc_manager.py with our [solr_doc_manager.py](https://github.com/phaidra/phaidra-bagger/blob/master/etc/mongo-connector/solr_doc_manager.py) (We need to convert 'update' and 'create' fields time format to iso8601.)    

3. Compile the file    
    
    ```bash
    $ cd /usr/local/lib/python2.7/dist-packages/mongo_connector/doc_managers
    $ python -m py_compile solr_doc_manager.py
    ```

4. Start mongo-connector    
    
    ```bash
    $ mongo-connector -v -m localhost:27017 -t http://localhost:8983/solr/bagger --auto-commit-interval=0 -d solr_doc_manager -n bagger.bags --verbose
    ```    

--auto-commit-interval=0 otherwise it seems as if the updates to mongo records go to solar immediately but the inserts are not.

4.  Check errors in mongo-connector.log

## Notes
Nice tutorial: http://geniuscarrier.com/real-time-search-with-mongodb-and-solr/