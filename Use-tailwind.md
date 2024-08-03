Since this plugin boilerplate comes pre-shipped and configured with [bud.js](https://bud.js.org/) you are good to got to use tailwind.

First you need to install bud´s tailwind module as described here: https://bud.js.org/extensions/bud-tailwindcss#configuring-tailwind-with-budtailwind

Next we need to tell bud to process our css file configured to be used along with tailwind. This is especially needed since the plugin is shipped by default with a scss file for each frontend and backend. In this tutorial, we assume you only want to use tailwind for the frontend. So we need to modify the bud.entry() part of our bud.config.js file.

```js
bud.entry({
    "demo-plugin-frontend": [`/frontend/js/app.js`, `/frontend/css/app.css`],
    "demo-plugin-admin": [`/admin/js/app.js`, `/admin/scss/app.scss`]
})
```

With this little modification, we are now loading an app.css file inside `/resources/frontend/css/app.css`. Put the css part of tailwinds installation instructions inside the new `app.css` .

To tell tailwind which contents to process add this line to bud´s config file:
```js
/**
 * Tell tailwind which contents to process
 */
bud.tailwind.setContent([bud.path(`@src/**/*.{ts,js,tsx,twig,php,blade.php}`)])
```
