qooxdoo is making great strides towards the release of version 6. As previously announced, we're working on finalizing the NodeJS-based compiler and command-line interface, and are currently working on a fresh presentation of the already excellent documentation plus a new website. 

The new release is trying to achieve two things at the same time: deliver great new functionality and be as backwards-compatible as possible. Browsers have changed quite a bit since the latest release of version 5 was published, and it is not possible for us to maintain the legacy version anymore. We will therefore have to ask people to upgrade to version 6. The developers will be there to help, but of course the process might not go completely painless for everybody. 

There are a few things that are still in flux and need to settle before we go into Beta with the new framework code and the new toolchain, so if you aren't keen on living on the bleeding edge, you might want to wait for the Beta-releases to be published before you dive into the world of version 6. We will make sure to have tutorials ready that describe the upgrade process. 

The remainder of this post is for people who have already been working with the recent Alpha releases and contains information about what has already changed and what will likely change before Beta. We will put deprecation notices in the code, too.

# NPM package name changes

As anyone familiar with the current master branch knows, we're in the process of moving the qooxdoo build toolchain from the python code which has historically been shipped with the framework itself to a NodeJS-based library and CLI distributed via NPM. We're not fully there yet, and we will leave the python code in the framework until version 7, although we won't actively support it any longer. 

So far, there have been three different NPM packages: "qooxdoo", which contains qooxdoo features which can be used on the server (such as the qooxdoo class and property system), "qooxdoo-sdk", which contains the framework code, and "qooxdoo-compiler". As of today, we have repackaged that code in two scoped NPM modules: 

 - `@qooxdoo/framework`: the framework classes and the built server package which can be used in NodeJS-scripts via `require("@qooxdoo/framework");`
 - `@qooxdoo/compiler`: the compiler and the CLI


...

What else has changed recently?