# 1.1.0 ([RELEASED](/Webstrates/Webstrates/releases/tag/v1.1.0))
- **Revert**  
 	Revert a document to a former version. Calling `/<id>?revert=<version>` will revert document `id` to `version` and redirect the user to  `/id`. This will apply operations on the current verison until the desired version is reached and will therefore not break, but only add additional operations.
 	
- **Delete**  
  Delete a document by calling `/<id>?delete`. The document (including operation log) will be removed and the user will be redirected to `/frontpage`.
  
- **Better version retrieval**  
  The current version retrieval system (e.g. calling `/<id>?v=<version>`) returns a non-interactive copy of a document. The server will no longer return non-interactive copies and `/<id>?v=<version>` will instead become shorthand for `/new?prototype=<id>&version=<version>&id=<id>-<version>-<random string>`.

- **Transient tag**  
  A `<transient>` tag lets users create DOM trees that are not being synced by Webstrates. That is to say, any changes made to the contents of a `<transient>` element (or the element itself) will not be persisted or shared among the other clients. Useful especially for storing data received through signaling.
 
# 1.2.0 ([RELEASED](/Webstrates/Webstrates/releases/tag/v1.2.0))
- **Signaling**  
  Subscribe to signals on DOM elements (`DOMElement.webstrates.on('signal', fn)`) and receive messages from other clients sending signals on the DOM element (`DOMElement.webstrate.signal(msg[, recipient])`). Useful especially for huge amounts of data that will be expensive to continuously publish through the DOM (e.g. sensor data).

# 1.3.0 ([RELEASED](/Webstrates/Webstrates/releases/tag/v1.3.0))
- **Semantic Versioning**  
  Both manual and automatic versioning. Users can manually label versions by calling `webstrate.tag(name)`. Additionally, operations will automatically and continuously be analyzed to create versions before and after activity bursts.

# 1.4.0 ([RELEASED](/Webstrates/Webstrates/releases/tag/v1.4.0))
- **File management API**  
  Users can upload assets (scripts, audio, video, etc.) that will stored on the server.

# 1.5.0 ([RELEASED](/Webstrates/Webstrates/releases/tag/v1.5.0))
- **Signaling streaming using WebRTC**  
  Peer-to-peer data streaming between users using WebRTC-based signaling.

# 1.6.0 ([RELEASED](/Webstrates/Webstrates/releases/tag/v1.6.0))
- **Completely rewritten in a modular fashion**  
  Access tokens, DOM Manipulation events and messaging.

# 1.7.0
- API for creation of webstrates (from files and URLs).
- Activity history on the webstrate user object.
- Full text search in the Webstrates database.

# Way later...
- **Dashboard**  
  A dashboard that allows users to better manage their webstrates and see activities. The dashboard will provide an interface where users can see connected (and previously connected) clients, as well as delete and revert documents. The dashboard will also include a "time machine" where users can visually navigate the version history and monitor activity. Lastly, the dashboard will provide an interface for managing uploaded files.

- **Identity management**  
  Lets users manage the webstrates they participate in and configure which webstrates will be allowed access to the client's credentials, etc. For instance, a user may decide to allow his GitHub (passport) account information to be visible to users of one document while remaining anonymous to the users of another document.

- **Transclude tag**  
  A better way of transcluding elements without relying on an `<iframe>`. Will also allow for transclusion of subtrees and cross-domain transclusion. Will include both a seamless mode where just the contents of a webstrate's `<body>` tag is transcluded into another webstrate, as well as common transclusion functionality akin to how it works today.
  
- **Secure peer-to-peer signaling**  
  Users can establish secure connections among each other and transmit signals and signal streams without the data going through the Webstrates server.