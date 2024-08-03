It is easily possible to use shadcn/ui with this boilerplate. The boilerplate expects all js,ts,jsx,tsx,css,scss and sass files to be onside of the resources folder. To make this work with shadcn we need to tell it about the paths.

## 1. Tell typescript about the changed "@" path
To tell typescript where to find the components and therefore also configure where to install them, we need to change the path resolution of "@". Throw this part inside your tsconfig.json:

```
"paths": {
  "@/*": ["resources/*"]
}
```