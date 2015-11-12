# Setting up a new project

To do what is described in this manual, please make sure your system is setup correctly, as described in [[Setting up your computer]].

## Step 1. Download project scaffold from Github

1. Download zip from: https://github.com/Patternslib/project-scaffold/archive/master.zip
2. Unzip
3. Rename the folder ‘project-scaffold’ to anything you like
4. Open the project folder in a terminal window and enter: `sudo gem install bundler` Enter your system password when asked for it.
5. Enter `bundle install --path .bundle`

You should now have a working Jekyll installed for this project.

## Step 2. Running Jekyll

1. Enter the following command to start Jekyll: `bundle exec jekyll serve --watch --baseurl ‘’`

## Step 3. Adding Patterns

The scaffold project has a system in place that can download or update from the latest Patterns version for you. You can easily configure the system such that it only installs the Patterns that you need.

1. Go to the project in the command