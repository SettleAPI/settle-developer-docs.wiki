**Netlify CMS** is an open source content management system for your [Git workflow](https://guides.github.com/introduction/flow/) that enables you to provide editors with a friendly UI and intuitive workflows. You can use it with any static site generator to create faster, more flexible web projects. Content is stored in your Git repository alongside your code for easier versioning, multi-channel publishing, and the option to handle content updates directly in Git.

At its core, **Netlify CMS** is an open-source React app that acts as a wrapper for the [Git workflow](https://guides.github.com/introduction/flow/), using the **GitHub**, GitLab, or Bitbucket API. This provides many advantages, including:

- **Fast, web-based UI:** With rich-text editing, real-time preview, and drag-and-drop media uploads.
- **Platform agnostic:** Works with most static site generators.
- **Easy installation:** Add two files to your site and hook up the backend by including those files in your build process or linking to our Content Delivery Network (CDN).
- **Modern authentication:** Using **GitHub**, GitLab, or Bitbucket and JSON web tokens.
- **Flexible content types:** Specify an unlimited number of content types with custom fields.
- **Fully extensible:** Create custom-styled previews, UI widgets, and editor plugins.

### How it works

**Netlify CMS** allows a user to enter content through an intuitive and easy to use interface which will then get used by **Vuepress** to create the appropriate pages. When saving content on **Netlify CMS**, the data gets saved into this git repository as markdown files.