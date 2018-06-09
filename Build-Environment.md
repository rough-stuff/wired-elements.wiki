Here's how to set up your build environment if you're tinkering with wired-elements. 

**wired-elements** is a monorepo for the individual element packages. `lerna` is used to manage these packages, and they need to be bootstrapped. 

After you have cloned the repository, navigate to the wired-elements folder and bootstrap the packages:
```
npm run bootstrap
```

This will install all the npm dependencies and hoist all the individual packages.

### Serving the packages

Start the dev server:

```
npm run dev
```

This will start a local server to serve all the packages with resolved relative paths. It will output the address where the server is hosted. 

Open the browser and navigate to the `host-url/examples/basic.html`. For example:
```
http://127.0.0.1:8000/examples/basic.html
```

You can create your own test html pages to test out all components. Use [basic.html](https://github.com/wiredjs/wired-elements/blob/master/examples/basic.html) as a template to try them out.