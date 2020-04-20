When a new blog post is published for code.gov (currently on [Medium](https://medium.com/codedotgov)), the post should also be added to the News section on the site home page. Below are instructions to add this to the front-end:

1. Clone and install the site locally following the [Getting Started](https://github.com/GSA/code-gov-front-end#getting-started) instructions in the README.md file.
1. Create a new branch following our [Git Workflow](https://github.com/GSA/code-gov-front-end/wiki/Git-workflow). Typically we will name this branch using the `initials-update-news-date` pattern, like `sc_update-news-11202019`.
1. Add the image for the new News item to the `assets/img/news` folder. (This can be pulled from the blog post directly.)
1. Locate the `news` array in the [site.json](https://github.com/GSA/code-gov-front-end/blob/master/config/site/site.json) file. See the example of this array below.
1. Remove the last news item from the `news` array list in site.json. The News widget on the home page should only display the 3 most recent items.
1. Add the metadata for the News item you'd like to add in the `news` array in the site.json file as the first item (0th location) in the array. Items will be displayed on the home page in the order they are listed in this array. 
1. Save these changes and view the home page in your local browser.
1. When you're satisfied with the update, commit the site.json and news image file to the repository. 
1. Run `npm run test -- -u` from the command line. This will run our test package and also update the [Jest snapshot](https://jestjs.io/docs/en/snapshot-testing#updating-snapshots) to use the new home page display.
1. Commit the updated snapshot file. 
1. Run `npm run test:cypress` from the command line. This will run our [end-to-end tests](https://github.com/GSA/code-gov-front-end#testing) to be sure no unexpected changes have happened. 
1. Push your local branch to GitHub and submit a PR to merge the changes. After the PR is merged, code-gov-front-end must [release to production](https://github.com/GSA/code-gov-front-end/wiki/Front-end-release-management) in order for the News to update.



Here's an example of the `news` array in the site.json file:
```
 "news": [
        {
          "title": "Happy 3rd Birthday Code.gov!",
          "description": "For our 3rd trip around the sun, we wanted to share where we’ve been, where we are going, and the implementation of the federal source code policy...",
          "url": "https://medium.com/codedotgov/happy-3rd-birthday-code-gov-3b9171ceb88e",
          "date": "11/20/2019",
          "image": "/assets/img/news/bday.jpeg",
          "alt": "Happy Birthday"
        },
        {
          "title": "Developing with a Security Mindset",
          "description": "As a developer consuming open source dependencies, you must keep it secure. It is imperative that you set up the tools and processes that will help you stay safe, and help raise awareness of secure development practices throughout your organization...",
          "url": "https://medium.com/codedotgov/watching-your-back-end-and-your-front-end-developing-with-a-security-mindset-ed5d73615688",
          "date": "9/30/2019",
          "image": "/assets/img/news/security.jpeg",
          "alt": "An open padlock"
        },
        {
          "title": "New Guidance for Enterprise Data and Source Code Inventories (.pdf)",
          "description": "OMB releases new guidance for tagging Artificial Intelligence (AI) digital assets…",
          "url": "/assets/data/ai_inventory-guidance.pdf",
          "date": "8/5/2019",
          "image": "/assets/img/news/ai.jpg",
          "alt": "Brain outlined in half circuits"
        }
      ],```

Gotchas:
- Be sure that the first 2 items in the array are separated by commas. (after the closing bracket)
