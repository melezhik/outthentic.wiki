Outthentic FAQ Pages.

# What is Outthentic ?

Outthentic is a script development framework. You can write new scripts from the scratch or port existed scripts to Outthentic.

# On which languages I can write scripts in Outthentic ?

Outthentic supports 4 languages: `Perl5, Bash, Ruby and Python`, you can write your scripts on one of the languages listed.

# I have existed Perl script, how can I port it to Outthentic ?

1. rename your script to story.pl: `cp script.pl story.pl`
2. run story runner to execute script in Outthentic environment: `strun`

For example:

![port-perl-script](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/port-perl-script.png)

# Why you call the framework Outthentic?

Word "Outthentic" is "made of" two words: `Authentic` means true or genuine and `Out` - relates to program stdout. Outthentic paradigm is to run scripts and validate its work by checking script's stdout by some check rules.

# What is console tool named `strun`?

Strun is a [S]tory [R]unner - console client to execute outthentic scripts. 

# What does term `story` mean?

In short, story is elementary unit in Outthentic system. _Usually_ story is an abstraction for the script to run and its check rules to validate script's stdout.

# How does Outthentic validate script output?

There is [Outthentic DSL](https://github.com/melezhik/outthentic) - a language to validate a text against formal rules. Mostly these are rexeg patterns. If file named `story.check` exists Outthentic read this file and validate script's stdout.

For example:

![check](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/story-check.png)

# What is check file ?

Check file is filed named `story.check` where you put some check rules to validate script's stdout.

# How does Outthentic identify that script succeed?

There are 2 simple steps:

* Script exit code should be `0`
* If check files exists, all checks in this file should pass when match against script's stdout. 

If one of this steps is not true Outthentic generates overall status as `FAILURE`.

Here is example of script failure due to none zero exit code:

![script fail](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/script-fail.png)

Here is example of script failure due to checks do not pass:

![script fail2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/script-fail2.png)


# Can I use Perl modules inside outthentic scripts?

Yes, as Outthentic scripts are Perl scripts, you can do everything as you normally do with your Perl script.

Moreover Outthentic provides some helpers to make Perl5 libraries usage more easy. For example you can place your custom Perl modules to the `lib/` directory at the top of Outthentic project and they will accessible inside your script:

![Perl modules usage](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/perl-modules-usage.png)

# I have more than one script in my project. Sometimes I call one script from another, sometimes I run scripts independently. But these are all the scripts related to the same task and I want to keep them in one place. Is it possible in Outthentic? 

Definitely! Outthentic is script oriented framework and that means it work smoothly with scripts in many ways.

There are two scenarios here.

1. You have a set of related script, that you run independently, for example a suite of scripts related to a one task.

Just place every script into different sub directory under the top of root directory  and run them independently by using `--story` option:

![multi scripts](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/multi-scripts.png)


2. You have one main script and many helper scripts ( libraries ) which you call from this one.

Just place your main script at the top of directory and then place helpers scripts under `modules/` directory. Then you can call helpers script _before_ the main script using hooks:

![multi scripts2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/multi-scripts2.png)

# What are the hooks?

Hooks are scripts that get run _before_ story script. Every story might have a hook. There are many things you can do with hooks, however usually you want use hooks to _run one story before another_ ( see also the question about multiple scripts )

# Can I pass arguments to my scripts?

Yes you can. There are two cases here.

1. You want to pass arguments to script being called via hook.

If you run script  by hook, then you use `run_story($name,\%args)` function to pass some arguments to. These arguments are accessible by using `story_var()` inside script being called:

![echo](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/echo.png)


2. You pass command line arguments to your script.

All command line parameters are accessible by `config()` function inside your scripts:

![your name](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/your-name.png)


# Can I create default configuration for my script ? 

Yes you can. You defined file named `suite.yaml` at the top of the root directory where you set configuration parameters in YAML format:

![config](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/config.png)
 

# Can you other formats when define script configuration files?

Yes, you have choice of three formats:

* YAML
* JSON
* [Config::General](https://metacpan.org/pod/Config::General)

