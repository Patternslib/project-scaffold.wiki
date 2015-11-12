# Setting up a new project

To do what is described in this manual, please make sure your system is setup correctly, as described in [[Setting up your computer]].

## Step 1. Download project scaffold from Github

1. Download zip from: https://github.com/Patternslib/project-scaffold/archive/master.zip
2. Unzip
3. Rename the folder ‘project-scaffold’ to anything you like
4. Open the project folder in a terminal window and enter: `sudo gem install bundler` Enter your system password when asked for it.
5. Enter `bundle install --path .bundle`

You should now have a working Jekyll installed for this project.

## Step 2. Running the prototype

1. Enter the following command to start Jekyll: `bundle exec jekyll serve --watch --baseurl ‘’`

## Step 3. Installing required libraries into your project

The scaffold project has a system in place that can download or update from the latest Patterns version for you. You can easily configure the system such that it only installs the Patterns that you need.

1. Open the project folder in a terminal window and enter: `make all`. You will need to run this command only once. It downloads the Patterns library all the libraries it depends on from patternslib.com and installs it into your project. After a successful install, it will automatically startup Jekyll* and you can view your prototype by entering `localhost:4000` into your browser address bar.    

*Should the process end with a message that includes `getaddrinfo ENOTFOUND`, then one or more libraries were not downloaded, probably due to a network problem. Just run `make all` again until you don't see this error anymore. 

## Step 4. Selecting interaction patterns

…