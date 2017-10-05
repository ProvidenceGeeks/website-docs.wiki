# Welcome
The goal of the Providence Geeks website project is not only to help foster and build a website for the local tech community, but to be inclusive, respectful, helpful, and of course have fun!  To that end, it is important to provide a solid understanding of the some of the fundamental tools, concepts, and workflows used throughout this project, so here is that place!

And just a reminder, this information should be helpful to anyone, no matter what capacity you can contribute in, be it code, documentation, or new ideas for the website!

## The Team
The Providence Geeks website and supporting projects contained within this organization are being designed, documented, and developed in the open through a collaboration between Providence Geeks and [Kenzan](http://kenzan.com/), a software consulting services company headquartered in Pawtucket, RI.  The hope is to build up a great community and to encourage the long-term continued development of the project to _come from_ the community.  Below are some points of contact if you need some help directing any questions you have, or finding your way around the project.

### Providence Geeks
* Brian Jepson (**@bjepson**): Co-Founder
* Joel Evans: Co-Founder

### Kenzan
* Jon Stockdill (**@jon077**): CTO
* Owen Buckley (**@thescientist13**): Director of Engineering
* Kate Pisano (**@kpisano**): Training and Development Manager

## Contributing Guidelines
As best as possible, all projects will follow a similar structure for contributions and workflows, in particular adopting a single CoC (Code of Conduct).  All this information will be documented and maintained here and then each project will be required to include a [Contributing Guidelines](https://github.com/blog/1184-contributing-guidelines) document (CONTRIBUTING.md) that will link to this section of documentation, and then can additionally opt to provide any project specific guidelines, if they are warranted.

In general, the maintainers of this project will do their best to apprise all contributors (via Slack) of any meaningful changes to the Contributing Guidelines.

### Code of Conduct
For now, the project will adopt the [Contributor Covenant](https://www.contributor-covenant.org/version/1/4/code-of-conduct.html) as its default CoC.

### Teams / Permissions
There will be two general classifications of teams in this organization, with the only primary distinction being an ability to merge into a repository's `master` branch.

#### Contributors
By default, anyone invited into the organization will be put on the [**Contributors**](https://github.com/orgs/ProvidenceGeeks/teams/contributors) team.  This allows all invited participants to freely clone repositories, create and share, push their changes up, etc.  The only restriction here is that pushing directly to `master` or any other identified protected branch in a repo will be blocked, and require a maintainer's approval in the form of PR, in order to be merged.

#### Maintainers
There are currently two **Maintainer** teams, one for [frontend](https://github.com/orgs/ProvidenceGeeks/teams/frontend-maintainers) and one for [backend](https://github.com/orgs/ProvidenceGeeks/teams/backend-maintainers).  These maintainer teams will be primarily responsible for ensuring contributor practices are followed for reviewing, approving, merging PRs, release management tasks, and in general helping the overall development and inflow of contributions into the project.

### GitHub Workflows
Given the above team permissions, all contributors will be able to push branches to a repo, and so will be expected to follow the feature branch workflow as detailed [here](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow).

#### Pull Requests
Please consider these steps when opening a PR
1. Your PR has an issue created for it (please make one if it doesn't exist 🙏 )
1. Your branch name follows the expected naming convention `{issueType}/issue-{issueNumber}-description`, e.g. _bug/issue-111-fix-button-style_.  Issue type will be determined by the label added to the issue in GitHub by a maintainer.
1. Unit tests have been added for code changes.
1. There are no merge conflicts after having rebased against `master`.
1. The entire body of work from the issue has been completed.
1. If applicable, make sure the project's README or other relevant documentation is kept up-to date.
1. All repositories will make use of GitHub's [issue and pull request templates](https://github.com/blog/2111-issue-and-pull-request-templates) feature.  Please follow and answer all these prompts to the best of your ability when opening a PR.
1. After opening a PR, please be mindful of feedback and questions from reviewers.  Maintainers will assign a PR back to the author in the event further action items are needed
1. As a general rule of 👍 for commit messages:
    * Use the present tense ("Add feature" not "Added feature")
    * And the imperative mood ("Move cursor to..." not "Moves cursor to...")
    * Also, limit the first line to 72 characters or less.  

#### Project Management
Important tasks and efforts will be captured and tracked using GitHub's [Project](https://help.github.com/articles/about-project-boards/) and [Milestone](https://help.github.com/articles/about-milestones/) features.  In the context of an agile like approach, the following interpretations will be applied:
* Project - Equivalent to a Sprint in agile, and should be used to track specific, timeboxed units of work, that result in the completion of a greater Milestone.  These can also be made at the organizational level, to capture work spanning multiple projects (like an Epic).
* Milestone - Akin to a "fix version", or the sum of the work of a few sprints, like an MVP release, 2.x release, refactor, etc.  Milestones can span multiple sprints.

## Local Development
As a good overview of all the technology used in the project is captured in the [Technical Architecture](https://github.com/ProvidenceGeeks/website-docs/wiki/Onboarding-Guide) wiki page, this section will focus just on how to setup a local development environment for developing either on the frontend or backend.

### Frontend
For frontend projects, the common setup will be based around [NodeJS](https://nodejs.org/) and leveraging it exclusively as the runtime environment for local development.  Although this should be covered in the project's README, general setup steps will include
1.  Install NodeJS / npm
1.  Install yarn `npm install -g yarn@^1.0.0`  // might require `sudo`
1.  Install project dependencies with `yarn install`

Frontend projects will leverage:
* [webpack](https://webpack.js.org/) for module bundling
* [webpack-dev-server](https://webpack.js.org/configuration/dev-server/) for local development with file watching / live reload
* [babel](https://babeljs.io/) to write ES2015+ JavaScript, and transpile down to supported ES5 JavaScript

### Backend (API)
To develop any of the backend APIs, you will need a couple of things to get started, including installing Java, Maven, and picking an IDE for your development.

#### 1) How to install Java
JRE (Java Runtime) is needed for running Java programs. JDK (Java Development Kit), which includes JRE plus the development tools (such as compiler and debugger), is need for writing as well as running Java programs. Hence, install JDK, which includes JRE.

JDK installation steps on Mac OS (Version 8)

Step 1. Check if JDK has been Pre-Installed    
Open a "Terminal" (Search "Terminal"; or Finder ⇒ Go ⇒ Utilities ⇒ Terminal) and issue this command:

`javac -version`

If a JDK version number is returned (e.g., JDK 1.x.x), then JDK has already been installed. If the JDK version is prior to 1.7, proceed to Step 2 to install the latest JDK.
If message "command not found" appears, JDK is NOT installed. Proceed to the "Step 3: Install JDK".
If message "To open javac, you need a Java runtime" appears, select "Install" and follow the instructions to install JDK. 

Step 2. Download JDK

Goto Java SE download site [http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Under "Java Platform, Standard Edition" ⇒ "Java SE 8u{xx}" ⇒ Click the "JDK Download" button
Check "Accept License Agreement" 
Choose your operating platform, e.g., "Mac OS X" (jdk-8u{xx}-macosx-x64.dmg). Download the installer.

Step 3. Install JDK/JRE

1. Double-click the downloaded Disk Image (DMG) file. Follow the screen instructions to install JDK/JRE.  
2. Eject the DMG file.  
3. To verify your installation, open a "Terminal" and issue these commands.  

`// Display the JDK version`      
`javac -version`   
`javac 1.x.x_xx`
 
`// Display the JRE version`    

`java -version`   
`java version "1.x.x_xx"`   
`Java(TM) SE Runtime Environment (build 1.x.x_xx-xxx)`   
`Java HotSpot(TM) Client VM (build 22.1-b02, mixed mode, sharing)` 
 
`// Display the location of Java Compiler`   
`which javac`   
`/usr/bin/javac`   
 
`// Display the location of Java Runtime`   
`which java`   
`/usr/bin/java`   


#### 2) How to install Maven
[Maven](https://maven.apache.org/) is a build tool for Java projects and is usually executed through the binary command `mvn`.  For this website project through, all API repositories will come with two files at the root of the project, _mvncw_ and _mvnw.cmd_.  These files are wrappers for the Maven binary and allow you to run the Maven project without having Maven installed and present on the path. It downloads the correct Maven version if it's not found.

To install the latest version of Maven:

`brew update`   
`brew install maven`

Copy the version number (3.3.9) to your Clipboard.  
Verify install: `mvn -version`     
Confirm the path: `which mvn`    

Basic Operations with Maven:

create java project: `mvn archetype:create -DgroupId=org.yourcompany.project -DartifactId=application   `   
create web project:  
`mvn archetype:create -DgroupId=org.yourcompany.project -DartifactId=application`
`-DarchetypeArtifactId=maven-archetype-webapp`     
clean project:    `mvn clean`     
validate project: `mvn validate `    
compile project:  `mvn compile `   
test project:     `mvn test`   
package project:  `mvn package`     
verify project:   `mvn verify`   
install project:  `mvn install`   
deploy project:   `mvn deploy`   



#### 3) IDE
Java development on any platform often benefits from the use of an Integrated Development Environment (IDE), which provides a more fluid workflow between writing, compiling, running, debugging, and packaging Java code than a simple text editor and the command line. Different IDEs offer unique features and are often suited for different kinds of Java development. These IDEs are industry leaders and offer substantial support for OS X:
- [Eclipse IDE](http://www.eclipse.org) for Java Developers is a free download.
- [Netbeans IDE](http://www.netbeans.org) is a free download.  
- [Jetbrains IntelliJ IDEA](http://www.jetbrains.com/idea/) requires a license for continued use after a trial period.  
- [Xcode](http://developer.apple.com/tools/xcode/) is a free download with a free account from the Apple Developer Connection.

## Links / References
* Slack: providencegeeks.slack.com
* [Generating an SSH Key](https://help.github.com/articles/connecting-to-github-with-ssh/)
* [Comparing Git Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
* Best Practices for Managing an OSS Project in GitHub [blog post](http://techblog.kenzan.com/managing-open-source-project-github/) | [slides](https://docs.google.com/presentation/d/1DLP9PdopMO1Atg_IamTLCpucIMDdvVaR-SlsuC76zmI/)