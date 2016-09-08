# Serve / watch

```sh
gulp serve
```

This outputs an IP address (for client and server) you can use to locally test and another that can be used on devices connected to your network.

# Run tests

```sh
gulp test:local
```

This runs the unit tests defined in the `client/test` directory through [web-component-tester](https://github.com/Polymer/web-component-tester).

To run tests Java 7 or higher is required. To update Java go to http://www.oracle.com/technetwork/java/javase/downloads/index.html and download ***JDK*** and install it.

# Build & Vulcanize

```sh
gulp
```

Build and optimize the current project, ready for deployment. This includes vulcanization, image, script, stylesheet and HTML optimization and minification.