---
name: devvit
description: Development using the devvit platform. Use when user wants to build features or fix bugs on the devvit platform for reddit.
---

# Reddit for Developers

## Docs

- [Forms](./forms.md): A form lets your app ask users to input and submit data. Forms can be defined with a simple form object that takes a list of fields, and return user responses directly as promises.
- [Menu actions](./menu-actions.md): Add an item to the three dot menu for posts, comments, or subreddits. Menu actions can perform immediate client effects or trigger server processing followed by client effects.
- [Navigation](./navigation.md): Use navigation functions to redirect users to Reddit content or external websites in response to user actions, such as button clicks. You can redirect to a url string or to objects such as Subreddit, Post, or Comment.
- [Client Overview](./overview.md): Client-side effects enable your Devvit app to provide interactive feedback and navigation to users. These effects include showing toasts, displaying forms, navigating to different pages, and more.
- [Toasts](./toasts.md): Display temporary notification messages to users at the bottom of the screen.
- [Creating a Custom Post](./creating_custom_post.md): Redditors interact with your app through custom posts. To create a custom post, you’ll define the entry points in devvit.json, then use submitCustomPost to create a post that references one of those entry points.
- [Configure your app](./devvit_web_configuration.md): The devvit.json file serves as your app's configuration file. Use it to specify entry points, configure features like event triggers and scheduled actions, and enable app functionality such as image uploads. This page covers all available devvit.json configuration options. A complete devvit.json example file is provided here.
- [Devvit Web](./devvit_web_overview.md): Devvit Web includes an easy way to build Devvit apps using a standard web stack.
- [Overview](./interactive_posts_overview.md): Interactive posts are the core of Reddit Dev Platform apps, enabling rich, engaging experiences that go beyond static content. There are three essential features for creating an interactive post using the Reddit API :
- [Overview](./overview.md): Create live and event-driven interactive posts. Realtime provides a set of primitives that lets you build interactive posts that are:
- [Cache helper](./cache-helper.md): Cache helper lets you build a more performant app by reducing the number of server side calls for the same data. You can create a short-term cache that stores JSON objects in your Devvit app for a limited amount of time. This is valuable when you have many clients trying to get the same data, for example a stock ticker value or a sports score.
- [HTTP Fetch](./http-fetch.md): Make requests to allow-listed external domains.
- [HTTP Fetch Policy](./http-fetch-policy.md): When requesting domains to be allow-listed, they fall into three categories:
- [View Modes, Launch Screens, and Entry Points](./launch_overview.md): Devvit’s interactive framework gives you powerful ways to shape how users experience apps, from launch screen to expanded screen viewing. With view modes, HTML-based launch screens, and multiple entry points, you can design apps that feel native and respond to how users interact across the Reddit platform.
- [Launch Screen Customization](./launch_screen_customization.md): Creating Your Launch (Preview) Screen
- [Setting up view modes and entry points](./view_modes_entry_points.md): View modes
- [Media Uploads](./media-uploads.md): Apps can only display media hosted on Reddit
- [Server Overview](./overview.md): Devvit offers a wide variety of features that help you integrate your app with Reddit's APIs, scale your app free of charge using Reddit's backend, and more. The features in this section are executed on the server side. They can be imported in Devvit Web applications, as well as Mod Tools.
- [Post data](./post-data.md): You can attach small amounts of data (2KB) to a post when creating it and update this data using the postData capability. This enables dynamic, stateful experiences available on posts without a server call. Post data is scoped to the post, not users.
- [Reddit API Overview](./reddit-api.md): The Reddit API allows you to read and write Reddit content such as posts / comments / upvotes, in order to integrate your app's behavior with the content of the community it's installed in.
- [Redis](./redis.md): You can add a database to your app to store and retrieve data. The Redis plugin is designed to be fast, scalable, and secure. It supports a subset of the full Redis API, including:
- [Scheduler](./scheduler.md): The scheduler allows your app to perform actions at specific times, such as sending private messages, tracking upvotes, or scheduling timeouts for user actions. You can schedule both recurring and one-off jobs using the scheduler.
- [Settings and Secrets](./settings-and-secrets.md): Configure your app with settings that can be customized per subreddit or globally across all installations. Settings allow moderators to customize app behavior for their subreddit, while secrets enable secure storage of sensitive data like API keys.
- [Text Fallback](./text_fallback.md): Text fallback lets you specify alternative text content for your interactive post, enabling:
- [Triggers](./triggers.md): Triggers allow your app to automatically respond to specific events or actions within a Reddit community. Use triggers to build automation, moderation, and engagement features that react to user or moderator activity.
- [User Actions](./userActions.md): User actions allow your app to submit posts, submit comments, and subscribe to the current subreddit on behalf of the logged in user. These actions occur on the logged in user's account instead of the app account. This enables stronger user engagement while ensuring user control and transparency.
- [Add payments](./payments_add.md): The Devvit payments API is available in Devvit Web. Keep reading to learn how to configure your products and accept payments.
- [Manage Payments](./payments_manage.md): Once your app and products have been approved, you’re ready to use Reddit’s production payments system. Real payments will be triggered automatically when invoked from approved app versions. No code changes are required.
- [In-App Purchases Overview](./payments_overview.md): Add products to your app and get paid for what you sell. The payments plugin lets you prompt users to buy premium features that you build into your app, like in-game items, additional lives, or exclusive features into your app.
- [Publish your app](./payments_publish.md): The Developer Platform team reviews and approves apps and their products before products can be sold.
- [Test Payments](./payments_test.md): Use the payments sandbox environment to simulate payment transactions. All apps automatically start in the payments sandbox.
- [Support this app](./support_this_app.md): You can ask users to contribute to your app’s development by adding the “support this app” feature. This allows users to support your app with Reddit Gold in exchange for some kind of award or recognition.
- [Template library](./template-library.md): Here are some starter projects and templates for your Devvit projects
- [Devvit CLI](./devvit_cli.md): The Devvit CLI enables you to create, upload, and manage your apps. It's the bridge between your codebase and Reddit.
- [Testing Your App](./devvit_test.md): The @devvit/test package provides utilities to write unit and integration tests for your backend logic with Vitest.
- [Logs and Debugging](./logs.md): Stream log events from your installed app to your command line to troubleshoot your app. You can see 5,000 logs or up to 7 days of log events.
- [Multiple Developers](./multiple_developers.md): Multiple developers working on a single app can clash with each other's uploads during playtesting. This is due to the same playtest subreddit and app name being used.
- [Playtest](./playtest.md): You can use playtest to see how your app works on Reddit.
- [Vite Plugin](./vite.md): The Devvit Vite plugin is an opinionated (and 100% optional) plugin for Devvit Web that unifies your client and server builds into a single command using Vite's Environment API.
