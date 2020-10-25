## For Gatsby powered websites

You need to create a OAuth application as mentioned in the project's README. Create one [here](https://github.com/settings/applications/new).

Install the plugin `gatsby-plugin-gitalk` from [here](https://github.com/suziwen/gatsby-plugin-gitalk)

Next, update `gatsby-config.js` and add the plugin.

```js
// gatsby-config.js
module.exports = {
 ...
 plugins: [
   ...
   {
     resolve:  'gatsby-plugin-gitalk',
     options: {
       // Options
      }
    }
  ]
}
```

In your template file, use the component `Gitalk` from `gatsby-plugin-gitalk`, not `GitalkComponent` from `gitalk`.

```jsx
// BlogTemplate.tsx

import Gitalk from 'gatsby-plugin-gitalk';

<Gitalk options={{
  clientID: process.env.GATSBY_GITALK_CLIENT_ID,
  ...
  }}
/>
```

### Note:
Also read [this blog post](https://calpa.me/2018/03/10/gitalk-error-validation-failed-442-solution/) if you faced errors due to length of the `id` option.

## Options

Use options in gatsby-config.js in the following format:

```js
// gatsby-config.js
module.exports = {
  ...
  plugins: [
  ...
   {
    resolve: `gatsby-plugin-gitalk`,
    options: {
      clientID: 'GitHub Application Client ID',

      clientSecret: 'GitHub Application Client Secret',

      // The repository of store comments, example: my-example-repo (dont't use URL form, like 
      //  https://github.com/YourGitHubAccountID/my-example-repo.git)
      repo: 'GitHub repo',

      owner: 'GitHub repo owner', // example: 'YourGitHubAccountID'

      admin: ['GitHub repo owner and collaborators, only these guys can initialize github issues'], // Example: ['YourGitHubAccountID']

      id: location.pathname,      // Ensure uniqueness and length less than 50

      distractionFreeMode: false  // Facebook-like distraction free mode
      }
    }
  ]
}

```

## Important

For security reasons, consider storing the sensitive details like `GitHub Client ID` and `GitHub client secret` in a `.env.*` file, and access using the `dotenv` package.

```
// .env
GITHUB_CLIENT_ID=1234567890abcde
GITHUB_CLIENT_SECRET=ddoiqneiu12i1ii1
```

```js
// gatsby-config.js
require("dotenv").config({
  path: `.env`,
})

module.exports = {
  ...
  plugins: [
   ...
    {
      resolve: `gatsby-plugin-gitalk`,
      options: {
        clientID: process.env.GITHUB_CLIENT_ID,
        ...
      }
      ...
  ]
}
```