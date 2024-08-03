It is easily possible to use shadcn/ui with this boilerplate. The boilerplate expects all js,ts,jsx,tsx,css,scss and sass files to be onside of the resources folder. To make this work with shadcn we need to tell it about the paths.

## 1. Add Tailwind Support
Since shadcn uses tailwind, we first need to add tailwind support. We have a dedicated guide for that: https://github.com/JUVOJustin/wordpress-plugin-boilerplate/wiki/Use-tailwind

## 2. Tell typescript about the changed "@" path
To tell typescript where to find the components and therefore also configure where to install them, we need to change the path resolution of "@". Throw this part inside your tsconfig.json:

```
"paths": {
  "@/*": ["resources/*"]
}
```

## 3. Go ahead with the cli install
Follow the cli installation guide here: https://ui.shadcn.com/docs/cli

The only thing different from the default installation is the locations of our CSS file. In the tailwind guide, you should have configured your app.css file to be located at `resources/frontend/css/globals.css`. So when asked for the CSS file location, enter this path. 

Since server components cannot be used without an advanced setup, you should answer with "no". All the other questions can be answered with the default answers or your personal preference.
