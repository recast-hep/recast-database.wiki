Welcome to the recast-database wiki!


# User stories
#### e.g. As a [end user role], I want [the desire] so that [the rationale]
As a recast user,
* I want to be able to list all requests associated to a given analysis
         * db.session.query(Request).filter(Request.id == analysis.id).all()
         *
* I want to be able to list the model parameters and their values for a given request
         * request.parameters
* I want to be able to view all analyses I have submitted
         * me = db.session.query(User).filter(User.name == "myname").all()[0]
         * db.session.query(Analysis).filter(Analysis.user == me).all()
       
* I want to be able to view all analyses submitted by other users
          * So all the other analyses but mine
          * me = db.session.query(User).filter(User.name == "myname").all[0]
          * db.session.query(Analysis).filter(Analysis.user == me).all()
        
* I want to be able to view a description and published articles associated with an analysis
* I want to be able to view a description of a given model
           * db.session.query(Model.description_of_model).filter(Model.description_of_model == 
* I want to be able to submit and receive notifications associated to a given request
* I want to be able to easily re-submit a request
           * -> add a request to the db
* I want to be able to update my email and personal information 
           * new_user = db.session.query(User).filter(User.id == id).all()[0]
           * new_user.email = "newEmail@example.com"
           * db.session.add(new_user)
           * db.session.commit()
* I want to be able to receive notifications
* I want to be able to get a result for a given request
         * in other words given a scan request get the response
         * db.session.query(Response).(Response.id == scanRequest.id).all()[0] # this returns a single el.
* I want to be able to get results in a reasonable amount of time
         * 
* I want to be able to view the results with all related attributes
         * db.session.query(BasicResponse).all()
* I want to be able to search for all analyses using the ATLAS detector
         * db.session.query(Analysis).filter(Analysis.description_of_original_analysis.like('%ATLAS%').all()
* I want to be able to search for all recast requests involving the ATLAS detector
         * db.session.query(Request).filter(Request.description_of_model.like('%ATLAS%').all()
* I want to be able to search for all analyses performed by a specific researcher or group
         * db.session.query(Analysis).filter(Analysis.user == user).all()
* I want to be able to search for all recast requests initiated by a specific researcher or group
          * db.session.query(ScanRequest).filter(ScanRequest.user == user).all()
* I want to be able to search for all analyses that do not use the ATLAS detector
          * db.session.query(Analysis).filter(~Analysis.description_of_analysis.like('%ATLAS%').all()
* I want to be able to search for all recast requests that do not specify using the ATLAS detector
          * db.session.query(ScanRequest).filter(~ScanRequest.description_of_model.like('%ATLAS%').all()
* I want to be able to search for all analyses that are/were performed at 7 TeV
          * where will this information if 7 or 8 or 13 Tev -- do we have a dedicated field for that?
          * db.session.query(Analysis).filter(Analysis.description_of_original_analysis.like('%7 TeV%').all()
* I want to be able to search for all recast requests that specify 7 TeV
          * db.session.query(ScanRequest).filter(ScanRequest.
* I want to sign up for a new login to be able to make a new recast request
          * (This schema is not handling this right?)
* I want to make a scan over some parameter points for some model and make point request for each point.
* I want to extend the set of parameter points in a scan.
          * so add more parameter points associated to a scan request
* I want to iterate over the points in the scan.
* I want to find all scan requests for a particular model
* I want to know the status of each request

As a subscriber,
* I want to be notified when new requests have been submitted or processed
*