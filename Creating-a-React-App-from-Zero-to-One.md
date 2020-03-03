1. `npx create-react-app <project name> --template typescript`
1. Create a repo on github, push files to github (create react app already setup local git for you)
1. Setup routing `npm install react-router-dom @types/react-router-dom -S`, then [refer to react router basic example](https://reacttraining.com/react-router/web/guides/quick-start) and replace contents in `App.tsx`.
1. Prepare for github page deployment. `npm i -D gh-pages`, then set two script commands in `package.json`: `"predeploy": "npm run build"`, and `"deploy": "gh-pages -d build"`. [Refer to facebook github page deployment](https://create-react-app.dev/docs/deployment/#github-pages), [also refer to this repo page if needed](https://github.com/gitname/react-gh-pages#procedure).
1. Ready to deploy to github page with custom domain. [Follow these steps](https://github.com/rivernews/appl-tracky-spa/issues/40#issue-493813496).

## More
- [Creating forms by Formik](https://jaredpalmer.com/formik/)