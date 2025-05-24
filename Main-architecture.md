
Although simple, we have several components:

- Wollok Kernel which is the main entrypoint for Jupyter, and it's built in Python
- a Wollok Bridge uses Pythonmonkey to integrate Python environment with a Mozilla Spidermonkey VM
- A Wollok wrapper (`wollok.js`) calls the REPL interpreter from Wollok (available in `node_modules` folder via `package.json` dependency). It is also responsible for sanitizing the stack trace and dealing with errors and successful responses
- Since Spidermonkey it's a JS VM slightly different than Node, we need to add some polyfills to recreate Node native objects and function, like `crypto` or `process` (for environment variables)

![Wollok Jupyter Kernel](https://github.com/user-attachments/assets/36187416-895b-426b-9e17-8659a93737a5)
