
# Introduction to GitHub 

 

## Table of Content 

Introduction 

What is GitHub? 

Git vs GitHub 

Cloning in GitHub 

Pull Request 

Commit  

GitHub vs GitHub CLI 

Conclusion 

 

## Introduction 

Hey there, fellow coders and friends! Welcome to the awesome world of GitHub – the ultimate spot where coders unite, share ideas, and make cool stuff happen! 

If you are new and you have no idea what GitHub is, well... imagine GitHub as a massive virtual hangout for coders worldwide. It's like a bustling coffee shop where people chat, swap coding tips, and team up on awesome projects. It's where the magic of coding happens, bringing ideas to life in a fun and collaborative way! 

In this article, I am going to be your tour guide as we explore all the cool stuff you can do on GitHub. Whether you're a total newbie or a seasoned pro, think of this as your backstage pass to the coolest coding party ever! 

We'll start with the basics like what GitHub is. Then, we'll dive into some cool tricks like sharing your work with others and working together on projects.  And hey, I will even show you some essential tricks – like cloning, committing, and pull requests. I call them tricks they work a great deal of magic which makes it all exciting! 

So, grab your snacks, fire up your computer, and get ready for an epic coding adventure with GitHub. It's going to be a blast – trust me! 

 

## What is GitHub?   

According to Wikipedia, GitHub is ‘a developer platform that allows developers to create, store, manage and share their code’.  

To explain in layman's terms - Imagine you and your friends are working on a big art project together. GitHub is like a giant virtual art studio where you can keep track of all the changes and ideas for your project. It's like having a magic box that helps you organize everything: who can work on the project, keep track of any problems (like if someone accidentally paints over someone else's work), ask for new ideas or changes, keep a to-do list of what needs to be done next, make sure all the different parts of the project fit together smoothly, and even have a special notebook where you can write down important information about your project. It's a super helpful tool for teams working on projects together!  

 

It uses Git software to keep track of code changes. It offers features like controlling who can access the code, tracking bugs, requesting new features for software, managing tasks, integrating code changes seamlessly, and providing wikis for documentation, all within one place – called a ‘repository or repo’ for each project. 

Note that a repository typically contains source code files, documentation, images, and other assets that are relevant to a software project or any other collaborative endeavor. 

Think of it as a centralized hub where all the files and history of a project are stored, allowing multiple contributors to work together, track changes, and manage different versions of the project 

 

## Git vs GitHub   

Git is like a mastermind organizing a heist – it is a distributed version control software, which means it's all about saving changes to your code over time without losing any previous versions.  

But here's the kicker: it's not just about saving changes locally; every developer working with Git gets their own copy of the entire project. That means they've got access to every commit, every branch, every file – it's like having the ultimate backup of your code, ready for action whenever you need it! 

We've confirmed that Git serves as a version control system, Now, what sets GitHub apart? While Git operates primarily through command-line usage, which is typing commands into a text-based interface to perform tasks on your computer or within a particular program, instead of clicking buttons or using menus with a mouse. Here, developers not only store their projects but also connect and collaborate with peers who share similar interests. 

 

 

## GitHub Repositories 

A repository, often shortened to "repo," is a place where all the files for a specific project are stored. Each project has its own repository, which can be accessed via a unique URL. 

To create a repository on GitHub, you'll first need to sign up for an account and log in. Follow the instructions on the main GitHub page for more details. 

If you already have a GitHub account, you can create a new repository by clicking on the plus (+) icon next to your profile picture in the upper right corner of the screen and selecting "New repository," as illustrated in the screenshot below. 

![Creating a new Repository](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893391/k5tv6fpuxd5kgqbwwqeh.png)
![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893391/qbrkmixs1drsvw3czllq.png)
 

 

 

 

## Cloning in GitHub 

Cloning in GitHub is like making a copy of a project from the GitHub website to your computer. It's a way to bring the entire project, including all its files and history, onto your local machine so you can work on it without needing to be connected to the internet.  

When you clone a repository, you're creating your version of it on your computer, allowing you to make changes, experiment with code, and contribute to the project. It's a fundamental step in collaborating on GitHub projects and a handy way to get started with working on code from others. 

 

To clone your GitHub repo: 

1. Go to the GitHub website and find the repository you want to clone. 

2. Click on the green "Code" button. 

3. Copy the URL of the repository. 

 ![Cloning with an SSH](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718969260/3_rzislt.png)


![Cloning with an HTTPS](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718969293/4_rmox0v.png)
 

 

 

4. Open your terminal or command prompt on your computer. 

5. Navigate to the directory where you want to clone the repository. 

6. Type "git clone" followed by the repository URL. 

7. Press Enter. 

For more clear and concise information on this, check out this website :[3 Ways to Clone a Repository on GitHub - wikiHow](https://www.wikihow.com/Clone-a-Repository-on-Github)  

 

## Commit 

Committing in Git is a critical step in the version control process. It involves saving your changes to the local repository with a descriptive message. Here’s a detailed guide on how to perform commits effectively. 

### 1. Check the Status of Your Repository 

Before committing, you should check the status of your repository to see which files have changed. 

### Step-by-step: 

1. Open your terminal or command line. 

2. Navigate to your project directory: 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893392/ytsunh7vjfiykyqysmms.png)
 
 

Run the following command to check the status: 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893391/scpiaekpss02xyd6a16o.png)
 

### 2. Add Changes to the Staging Area 

To prepare your changes for a commit, add them to the staging area. 

Step-by-step: 

1. Add a single file to the staging area:
 
![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893391/hhbf8jw8wbpwdeqtbjot.png)

 
 

2. Or, add all changed files: 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893392/tqwieyv74wv3osxcxvzb.png)

 


 

### 3. Commit Your Changes 

After staging your changes, you can commit them to your local repository. 

Step-by-step: 

1. Commit with a message: 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893389/dc7iebfyjdcgikpl4ayc.png)
 

**Example of a good commit message:** 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893393/xealko4rsajashh6ktuv.png)

 
 




 

### 4. Write Descriptive Commit Messages 

A good commit message should be concise yet descriptive, explaining the purpose of the changes. 

_Best Practices:_ 

* Use the imperative mood (e.g., "Fix bug" not "Fixed bug"). 

* Capitalize the first letter. 

* Keep the message under 50 characters. 

* Provide more detail in the body if necessary (use git commit without the -m option to open the default editor for a multi-line commit message). 



 

### 5. View Your Commit History 

After committing, you can view your commit history to ensure everything is recorded correctly. 

Step-by-step: 

Run the following command to view the commit history: 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893393/dhrekhekprzrxstw8pz6.png)

 

 

### 6. Amend the Last Commit 

If you need to make changes to your last commit, you can amend it. 

Step-by-step: 

1. Make the necessary changes. 

2. Stage the changes:

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893393/lyflsi1rhymornlvreqm.png)
 

 
 

 

3. Amend the commit: 
 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893393/otkd0lug2tbee6hl9mgy.png)


 

### 7. Push Your Commits 

Once your commits are ready, you can push them to a remote repository. 

_Step-by-step: _

Push the commits: 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893389/zzmnysnewxbfxxiauasz.png)

 

 

## Pull Request  

You've made a great update to a project you've forked from someone else's repository, and you want the original developers to see it and maybe add it to the official project. You can do this by creating a pull request. A pull request lets the original project authors review your changes and decide if they want to include them. GitHub makes it easy for you and the project maintainer to discuss the changes directly. 

 

### How to Make a Pull Request on GitHub 

Making a pull request on GitHub allows you to propose changes to a project that you’ve forked. Here’s a step-by-step guide on how to do it: 

### 1. Fork the Repository 

First, you need to fork the repository you want to contribute to. 

Step-by-step: 

1. Go to the GitHub repository you want to fork. 

2. Click the "Fork" button at the top right of the page. 

 

Image: Fork button on a GitHub repository page 

 

### 2. Clone the Forked Repository  

Next, clone the forked repository to your local machine. 

Step-by-step: 

Navigate to your forked repository on GitHub. 

Click the "Code" button and copy the URL. 

Open your terminal or command line and run: 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893394/u4n6m2myinjjoahrqf8n.png)

 

 

 

### 3. Create a New Branch 

It's good practice to create a new branch for your changes. 

Step-by-step: 

1. Navigate to the repository directory on your local machine: 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893394/udu71c4ptao9ah9pa57q.png)

 
 

2. Create and switch to a new branch:

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893389/xxk17bv0bpprysphfhcr.png) 

Fig 2 & 2.1: creating a new branch 

 

 

### 4. Make Your Changes 

Edit the files in your local repository to make the changes you want. 



 

### 5. Commit Your Changes 

Once you’ve made your changes, commit them to your new branch. 

Step-by-step: 

1. Add the changes to the staging area: 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893389/jcciwbvsopunxzyp8csr.png)
 

 

2. Commit the changes with a meaningful message: 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893389/dc7iebfyjdcgikpl4ayc.png)

 
 



 

### 6. Push the Changes to GitHub 

Push your new branch with the changes to your forked repository on GitHub. 

Step-by-step: 

1. Push the branch: 

![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893389/zzmnysnewxbfxxiauasz.png)

 
 

 

### 7. Create a Pull Request 

Now, you can create a pull request to propose your changes. 

Step-by-step: 

1. Go to your forked repository on GitHub. 

2. Click the "Compare & pull request" button next to your new branch. 

3. Add a title and description for your pull request. 

4. Click "Create pull request". 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893391/levdjwos9nofr0w3iki0.png)



 

### 8. Discuss and Update 

Once your pull request is created, you and your team can discuss it. You might be asked to make additional changes. 



 

### 9. Merge the Pull Request 

If your team approves your changes, your pull request will be merged into the main repository. Sometimes, the maintainers will merge it for you, but in some projects, you might be permitted to merge it yourself. 

 

 ![](https://res.cloudinary.com/dmg8ctvrw/image/upload/v1718893391/r7iko571mzze7usgoamd.png)



 

 

## GitHub vs GitHub CLI   

GitHub, the widely used web-based platform, offers a user-friendly interface for managing and collaborating on projects using Git. Through its website, users can easily create repositories, manage branches, review pull requests, and monitor project progress with insightful visual tools. The platform's intuitive design makes it accessible for beginners, allowing them to navigate through repositories, view commit histories, and collaborate with others by discussing issues directly on the platform. GitHub's web interface is also complemented by integrations with various tools and services, enhancing the overall development workflow and productivity. 

On the other hand, GitHub CLI (Command Line Interface) provides developers with a powerful, scriptable interface to interact with GitHub directly from the command line. This tool is particularly advantageous for those who prefer working in terminal environments, enabling them to perform tasks such as creating pull requests, managing issues, and viewing repository details without switching context to a web browser. The CLI supports a more streamlined and automated workflow, allowing users to integrate GitHub commands into their existing shell scripts and development processes. By leveraging the CLI, developers can achieve a faster, more efficient workflow, especially for repetitive tasks and automation, while still having access to the full range of GitHub's features. 

 

 

## Conclusion 

In conclusion, GitHub has revolutionized the way developers collaborate, manage projects, and contribute to open-source communities. Its user-friendly web interface, with features such as pull requests, issue tracking, and project boards, simplifies the development process and fosters seamless collaboration among team members. By providing a centralized platform where code can be shared, reviewed, and integrated, GitHub ensures that projects can scale efficiently and maintain high-quality standards. 

I hope you found this article helpful and that it provided a clear understanding of how to make pull requests on GitHub, effectively use ‘git commit’, and the differences between GitHub and GitHub CLI. If you feel more confident in navigating these tools and incorporating them into your workflow, then this guide has achieved its purpose. Your feedback is invaluable, so please let me know if this article met your expectations and if there are other topics you’d like to see covered in future posts.

