No matter which stage you decide to open a repository for @black-boys-code, every repository should include the following documentation:

* [Open source license](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/licensing-a-repository#where-does-the-license-live-on-my-repository)
* [README](https://docs.github.com/en/github/getting-started-with-github/create-a-repo#commit-your-first-change)
* [Contributing guidelines](https://docs.github.com/en/github/building-a-strong-community/setting-guidelines-for-repository-contributors)
* [Code of conduct](https://opensource.guide/code-of-conduct/)

As a maintainer, these components will help you communicate expectations, manage contributions, and protect everyone’s legal rights (including your own). They significantly increase your chances of having a positive experience.

If your project is on GitHub, putting these files in your root directory with the recommended filenames will help GitHub recognize and automatically surface them to your readers.

## Choosing a license

An open source license guarantees that others can use, copy, modify, and contribute back to your project without repercussions. It also protects you from sticky legal situations. **You must include a license when you launch an open source project**.

Legal work is no fun. The good news is that you can copy and paste an existing license into your repository. It will only take a minute to protect your hard work.

[MIT](https://choosealicense.com/licenses/mit/), [Apache 2.0](https://choosealicense.com/licenses/apache-2.0/), and [GPLv3](https://choosealicense.com/licenses/gpl-3.0/) are the most popular open source licenses, but [there are other options](https://choosealicense.com/) to choose from.

When you create a new project on GitHub, you are given the option to select a license. Including an open source license will make your GitHub project open source.

![repository-license-picker](https://user-images.githubusercontent.com/68785163/88577251-b9011280-d014-11ea-8b02-3f14f32b5119.png)

If you have other questions or concerns around the legal aspects of managing an open source project, [we’ve got you covered](https://opensource.guide/legal/).

## Writing a README

READMEs do more than explain how to use your project. They also explain why your project matters, and what your users can do with it.

In your README, try to answer the following questions:

* What does this project do?
* Why is this project useful?
* How do I get started?
* Where can I get more help, if I need it?

You can use your README to answer other questions, like how you handle contributions, what the goals of the project are, and information about licenses and attribution. If you don’t want to accept contributions, or your project is not yet ready for production, write this information down.

>![tracymakes](https://user-images.githubusercontent.com/68785163/88577296-c8805b80-d014-11ea-85c7-6a6e67f07344.jpeg)
> 
> Better documentation means more users, less support requests, and more contributors. (…) Remember that your readers aren’t you. There are people who might come to a project who have completely different experiences.
>
> — **@tracymakes**, “[Writing So Your Words Are Read (video)](https://www.youtube.com/watch?v=8LiV759Bje0&list=PLmV2D6sIiX3U03qc-FPXgLFGFkccCEtfv&index=10)”

Sometimes, people avoid writing a README because they feel like the project is unfinished, or they don’t want contributions. These are all very good reasons to write one.

For more inspiration, try using:

* **@dguo**’s [“Make a README” guide](https://www.makeareadme.com/) or 
* **@PurpleBooth**’s [README template](https://gist.github.com/PurpleBooth/109311bb0361f32d87a2) to write a complete README.

When you include a README file in the root directory, GitHub will automatically display it on the repository homepage.

## Writing your contributing guidelines
A CONTRIBUTING file tells your audience how to participate in your project. For example, you might include information on:

* How to file a bug report (try using [issue and pull request templates](https://github.com/blog/2111-issue-and-pull-request-templates))
* How to suggest a new feature
* How to set up your environment and run tests

In addition to technical details, a CONTRIBUTING file is an opportunity to communicate your expectations for contributions, such as:

* The types of contributions you’re looking for
* Your roadmap or vision for the project
* How contributors should (or should not) get in touch with you

Using a warm, friendly tone and offering specific suggestions for contributions (such as writing documentation, or making a website) can go a long way in making newcomers feel welcomed and excited to participate.

For example, [Active Admin](https://github.com/activeadmin/activeadmin/) starts [its contributing guide with:](https://github.com/activeadmin/activeadmin/blob/HEAD/CONTRIBUTING.md)
> First off, thank you for considering contributing to Active Admin. It’s people like you that make Active Admin such a great tool.

In the earliest stages of your project, your CONTRIBUTING file can be simple. You should always explain how to report bugs or file issues, and any technical requirements (like tests) to make a contribution.

Over time, you might add other frequently asked questions to your CONTRIBUTING file. Writing down this information means fewer people will ask you the same questions over and over again.

For more help with writing your CONTRIBUTING file, check out:

* **@nayafia**’s [contributing guide template](https://github.com/nayafia/contributing-template/blob/HEAD/CONTRIBUTING-template.md) or
* **@mozilla**’s “[How to Build a CONTRIBUTING.md](https://mozillascience.github.io/working-open-workshop/contributing/)”.

Link to your CONTRIBUTING file from your README, so more people see it. If you [place the CONTRIBUTING file in your project’s repository](https://help.github.com/articles/setting-guidelines-for-repository-contributors/), GitHub will automatically link to your file when a contributor creates an issue or opens a pull request.

![Contributing-guidelines](https://user-images.githubusercontent.com/68785163/88577300-ca4a1f00-d014-11ea-8090-02f766bc3f5a.jpg)

## Establishing a code of conduct

>![mlynch](https://user-images.githubusercontent.com/68785163/88577308-ccac7900-d014-11ea-92f2-f8fe115537a3.jpeg)
>
> We’ve all had experiences where we faced what was probably abuse either as a maintainer trying to explain why something had to be a certain way, or as a user…asking a simple question. (…) A code of conduct becomes an easily referenced and linkable document that indicates that your team takes constructive discourse very seriously.
>
> — **@mlynch**, “[Making Open Source a Happier Place](https://medium.com/ionic-and-the-mobile-web/making-open-source-a-happier-place-3b90d254f5f)”

Finally, a code of conduct helps set ground rules for behavior for your project’s participants. This is especially valuable if you’re launching an open source project for a community or company. A code of conduct empowers you to facilitate healthy, constructive community behavior, which will reduce your stress as a maintainer.

For more information, check out our [Code of Conduct guide](https://opensource.guide/code-of-conduct/).

In addition to communicating how you expect participants to behave, a code of conduct also tends to describe who these expectations apply to, when they apply, and what to do if a violation occurs.

Much like open source licenses, there are also emerging standards for codes of conduct, so you don’t have to write your own. The [Contributor Covenant](https://contributor-covenant.org/) is a drop-in code of conduct that is used by [over 40,000 open source projects](https://www.contributor-covenant.org/adopters), including Kubernetes, Rails, and Swift. No matter which text you use, you should be prepared to enforce your code of conduct when necessary.

Paste the text directly into a CODE_OF_CONDUCT file in your repository. Keep the file in your project’s root directory so it’s easy to find, and link to it from your README.