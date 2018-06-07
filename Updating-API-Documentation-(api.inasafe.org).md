# Update API Documentation

To update http://api.inasafe.org

1. Run `make apidocs` from inasafe root directory. It will generate the API documentation in `[InaSAFE root directory]/docs/_build`.
2. Run `cd [InaSAFE root directory]/docs/_build` to go to the build directory
3. Run `rsync -av html inasafe.org:/home/data/api.inasafe.org/html` to upload the generated html.

Note:
- You need to have access to inasafe.org server.