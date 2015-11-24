1. Solr

   1.1 Install Solr version 5.3.1 or newer ( https://cwiki.apache.org/confluence/display/solr/Installing+Solr ) and start it(on ubuntu: solr start). Create solr core at http://localhost:8983/solr/#/~cores/ e.g. my_sorl_core. 
Notice: Pay attention to create a directory in solr root directory with same name as core (e.g. /Documents/solr-5.3.1/server/solr/my_sorl_core), inside this directory create empty 'data' directory(e.g. /Documents/solr-5.3.1/server/solr/my_sorl_core/data) and for default solr configuration copy config directory from demo core to your core directory. Demo core directory in solr root directory)

   1.2 Add in sorl schema file(on ubuntu: installation_directory_of_solr-5.3.1$ vim server/solr/my_sorl_core/conf/managed-schema) in the schema node following configuration:
https://github.com/phaidra/phaidra-bagger/blob/master/etc/mongo-connector/solr_doc_manager.py

   1.3. Save it and restart Solr(on ubuntu: solr stop and after that solr start)
  
2. Install MongoDb replica set(for mongo-connector is required at least one)
   ( https://docs.mongodb.org/manual/tutorial/deploy-replica-set/ )
   Close existing mongoDb if runing! and then start replica set
   (on ubuntu: /srv/mongodb$ mongod --port 27017 --dbpath /srv/mongodb/rs0-0)
3. Install mongodb-connector ( https://github.com/mongodb-labs/mongo-connector )
   
  
   Modify&Compile solr_doc_manager.py,We need do convert 'update' and 'create' fields time formtat to iso8601
   
   3.1.  Open solr_doc_manager.py (on ubuntu: /usr/local/lib/python2.7/dist- packages/mongo_connector/doc_managers/solr_doc_manager.py)
   
   3.2. Modify function _clean_doc to look like this(pay attention to indentation in python!):
            

        def _clean_doc(self, doc, namespace, timestamp):
            """Reformats the given document before insertion into Solr.

            This method reformats the document in the following ways:
              - removes extraneous fields that aren't defined in schema.xml
              - unwinds arrays in order to find and later flatten sub-documents
              - flattens the document so that there are no sub-documents, and every
                value is associated with its dot-separated path of keys
              - inserts namespace and timestamp metadata into the document in order
                to handle rollbacks

            An example:
              {"a": 2,
               "b": {
                 "c": {
                   "d": 5
                 }
               },
               "e": [6, 7, 8]
              }

            becomes:
              {"a": 2, "b.c.d": 5, "e.0": 6, "e.1": 7, "e.2": 8}

            """

            # Translate the _id field to whatever unique key we're using.
            # _id may not exist in the doc, if we retrieved it from Solr
            # as part of update.
        
            """mf mongo-connector extension"""
            if 'created' in doc:
                if isinstance( doc['created'], int ):
                    utc_dt = datetime(1970, 1, 1) + timedelta(seconds=doc['created'])
                    doc['created'] = utc_dt.strftime('%Y-%m-%dT%H:%M:%S.%fZ')
            if 'updated' in doc:
                if isinstance( doc['updated'], int ):
                    utc_dt = datetime(1970, 1, 1) + timedelta(seconds=doc['updated'])
                    doc['updated'] = utc_dt.strftime('%Y-%m-%dT%H:%M:%S.%fZ')
            """end mf mongo-connector extension"""
        
            if '_id' in doc:
                doc[self.unique_key] = u(doc.pop("_id"))

            # Update namespace and timestamp metadata
            if 'ns' in doc or '_ts' in doc:
                raise errors.OperationFailed(
                    'Need to set "ns" and "_ts" fields, but these fields already '
                    'exist in the document %r!' % doc)
            doc['ns'] = namespace
            doc['_ts'] = timestamp

            # SOLR cannot index fields within sub-documents, so flatten documents
            # with the dot-separated path to each value as the respective key
            flat_doc = self._formatter.format_document(doc)

            # Only include fields that are explicitly provided in the
            # schema or match one of the dynamic field patterns, if
            # we were able to retrieve the schema
            if len(self.field_list) + len(self._dynamic_field_regexes) > 0:
                def include_field(field):
                    return field in self.field_list or any(
                        regex.match(field) for regex in self._dynamic_field_regexes
                    )
                return dict((k, v) for k, v in flat_doc.items() if include_field(k))
            return flat_doc

   3.3. Save and compile it(on ubuntu: python -m py_compile solr_doc_manager.py)

   3.4. Start mongo-connector (on ubuntu: mongo-connector -v -m localhost:27017 -t http://localhost:8983/solr/my_solr_core --auto-commit-interval=0 -d solr_doc_manager -n bagger.bags --verbose)

   3.5  Find errors in mongo-connector.log