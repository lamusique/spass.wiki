# Features to be delivered

1. ✅MVP
    1. ✅Respond with a fixed response in SOAP POST anytime.
1. SOAP mock
    1. ✅Respond with a response in SOAP POST matched with an expected request XML.
    1. matching expectations
        1. ✅exact matching
        1. partial matching
            1. 🔺✅regex
            1. 🔲traversing XPath
    1. ✅Recongnise either SOAP 1.1 or 1.2 strictly.
1. REST mock
    1. ✅Respond with a response in GET matched with an expected URI structure and an ID.
        1. Switch Content-Type
            1. 🔺✅XML/JSON based on URI
            1. ✅XML/JSON based on Accept header
    1. ✅Respond with a response in every method.
    1. 🔺✅Get a terminal of a URI to have not only an item but also a collection.
    1. 🔺✅GET method with query strings
    1. ✅Respond with as conditional a response as SOAP
    1. 🔽🔲Recognise Content-Type for a request and Accept for a response separately.
1. Classic GET mock
    - Respond with a response to a GET URI with query strings
    1. ✅Respond with a JSON response, as well as an XML response.
    1. 🔺✅Respond with a response in GET matched with only an expected parameters.
1. 🔲Total Generic mock
    1. One mock URI acts all kinds of APIs.
1. 🔽Persistent data mock
    1. 🔽🔲A request really changes data like in a real web service with a database
    1. 🔽🔲Respond with `Created` to POST creating an entity rather than `Ok`.
1. Logging
    1. 🔺✅Fully cover a request and a response.
    1. 🔺✅Log distinct readable communications.
    1. 🔽🔲Record requests and responses in a database
1. Performance
    1. 🔲Matching expected files can be speeded up with in-memory and monitoring file changes.
1. Web UI❓
    - for running not on the local but on the remote, where one can't edit files directly.
    1. 🔲Configure on the browser.
    1. 🔲Store configuration in a database.

