## Contributing to development
If you're thinking of working on the code base for the website, this is the page for you! These steps assume you're a member of the Cal Raijin Taiko GitHub organization, though there aren't too many differences if you're not. (A brief outline: fork the repo, set up the upstream remote, and then submit pull requests when you've got something.)

### Initial Setup
First things first: you'll only be able to work on the website using a Mac or Linux machine. Sorry PC lovers! As far as I know, Windows doesn't support the most recent versions of Ruby, so you're out of luck. That being said, you could always run a Linux VirtualBox if you really wanted to ([instructions](http://www.psychocats.net/ubuntu/virtualbox)).

#### Installing Dependencies
1. Install rvm by following [these](https://rvm.io/rvm/install) instructions
1. Install the correct version of ruby:

    ```bash
    rvm install ruby-2.2.0
    rvm use ruby-2.2.0
    ```

    to download ruby v2.2.0 and begin using it.

    **Note:** if you encounter the error

    ```
    RVM is not a function, selecting rubies with 'rvm use ...' will not work
    ```

    try running the commands

    ```bash
    source ~/.rvm/scripts/rvm
    type rvm | head -n 1
    ```

    If that outputs `rvm is a function`, then run the command

    ```bash
    echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"' >> ~/.bashrc
    ```

    And you should be all good! If you're getting this problem on Ubuntu, try following [these](https://rvm.io/integration/gnome-terminal) instructions

1. Install [Bundler](http://bundler.io/) by running the command `gem install bundler`
1. Install [Imagemagick](http://www.imagemagick.org/):

    **On Mac:**

    Install Homebrew with the following command:

    ```bash
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

    Once Homebrew is installed, run

    ```bash
    brew install imagemagick
    ```

    **On Ubuntu:**

    ```bash
    sudo apt-get install imagemagick
    ```

#### Setting up your local version of the website
1. Clone the repo:

    Navigate into the directory where you'll want the project to live, then run the command 

    ```bash
    git clone git@github.com:calraijintaiko/caltaiko.git
    ```

1. Run the command

    ```bash
    bundle install
    ```
    to install all of the project's gems

1. Run the commands
    
    ```bash
    rake db:schema:load
    rake db:seed
    ```

    to set up the test and development databases, as well as populate them with some fake data.