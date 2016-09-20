# Define a new shared model

The instructions assume the name of the new model is 'MyModel'.

 1. Create a file `common/models/my-model.json`, put the model definition there.
  Use `common/models/todo.json` as an example, see
  [loopback-boot docs](http://apidocs.strongloop.com/loopback-boot) for
  more details about the file format.

 2. (Optional) Add `common/models/my-model.js` and implement your custom model
  methods. See `common/models/todo.js` for an example.

 3. Add an entry to `rest/models.json` to configure the new model in the REST
  server:

    ```json
    {
      "MyModel": {
        "dataSource": "db"
      }
    }
    ```

 4. Define a client-only model to represent the remote server model in the
  client - create `client/loopback/models/my-model.json` with the following content:

    ```json
    {
      "name": "RemoteMyModel",
      "base": "MyModel"
    }
    ```

 5. Add two entries to `client/loopback/models.json` to configure the new models
  for the client:

    ```json
    {
      "MyModel": {
        "dataSource": "local"
      },
      "RemoteMyModel": {
        "dataSource": "remote"
      }
    }
    ```

 6. Use lbclient anywhere (even in your polymer elements code):

    ```js
    var lb = require('lbclient');
    lb.models.MyModel.method();
    ```
