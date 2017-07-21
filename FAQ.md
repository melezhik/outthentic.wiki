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

![port-perl-script](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/story-check.png)

# What is check file ?

Check file is filed named `story.check` where you put some check rules to validate script's stdout.

# How does Outthentic identify that script succeed?

There are 2 simple steps:

* Script exit code should be `0`
* If check files exists, all checks in this file should pass when match against script's stdout. 

If one of this steps is not true Outthentic generates overall status as `FAILURE`

Here is example of script failure due to none zero exit code:

![port-perl-script](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/script-fail.png)

Here is example of script failure due to checks do not pass:

![port-perl-script](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/script-fail2.png)





 