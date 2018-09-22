# Outthentic FAQ Pages.

## What is Outthentic ?

Outthentic is a script development framework. You can write new scripts from the scratch or port existed scripts to Outthentic.

## In which languages can I write scripts for Outthentic ?

Outthentic supports 4 languages: `Perl5, Bash, Ruby and Python`, you can write your scripts on one of the languages listed.

## I have an existing Perl script, how can I port it to Outthentic ?

1. rename your script to story.pl: `cp script.pl story.pl`
2. run story runner to execute script in Outthentic environment: `strun`

For example:

![port-perl-script](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/port-perl-script.png)

## Why is the framework named Outthentic ?

Word "Outthentic" is "made of" two words: `Authentic` means true or genuine and `Out` - relates to the script stdout. Outthentic paradigm is to run scripts and validate its work by checking script's stdout by some check rules.

## What is console tool named `strun` ?

Strun is a [St]ory [R]unner - console client to execute outthentic scripts. 

Outthentic scripts never run directly but they get parsed by strun, then get complied into internal format and finally get executed.

## What does term `story` mean ?

In short, story is elementary unit in Outthentic system. _Usually_ story is an abstraction for the script to run and some check rules to validate the script's stdout.

## How does Outthentic validate script's output ?

There is [Outthentic DSL](https://github.com/melezhik/outthentic) - the language to validate a text against formal rules. Mostly these are rexeg patterns, but Outthentic::DSL provides even more features. If file named `story.check` exists Outthentic reads this file and validates the script's stdout against the rules taken from this file.

For example:

![check](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/story-check.png)

## What is the check file ?

Check file is filed named `story.check` where you put some check rules to validate script's stdout. Check files are optional, script might not have a check file. 

## How does Outthentic identify that a script succeeds ?

There are 2 simple checks performed:

* Script's exit code should be `0`.
* If check files exists, all checks in this file should pass when matched against script's stdout. 

If at least one of this steps is not true, Outthentic generates overall status as `FAILURE`.

Here is an example of a script's failure because of none zero exit code of a script:

![script fail](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/script-fail.png)

Here is an another example of a script's failure when script's stout did not pass checks from the check file:

![script fail2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/script-fail2.png)

## What is Outthentic project ( or suite ) ?

Outthentic project or suite is a set of related scripts (stories), see also the question "Multiple scripts support".

Technically speaking Outthentic project is just a directory at the top of which you run story runner. 

This is directory is could be also referred as the project root directory.

A typical layout of the Outthentic project is script named `story.pl` on the top of project root directory and
possible other stories and modules inside. Every script _might_ be accompanied with check file ( `story.check` ).

![project2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/project2.png)


## Can I use Perl modules inside outthentic scripts ?

Yes, as Outthentic scripts are Perl scripts, you can do everything as you normally do with Perl scripts.

Moreover, Outthentic provides some helpers to make Perl5 libraries usage easier. For example, you can place your custom Perl modules to the `lib/` directory at the top project root directory and they will accessible inside your script ( as `$project_root_dir/lib/` is included into @INC ):

![Perl modules usage](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/perl-modules-usage.png)

## Multiple scripts support

> I have more than one script in my project. Sometimes I call one script from another. Sometimes I run scripts independently. But these are all the scripts related to _the same task_ and I want to keep them in _one place_. Is it possible in Outthentic? 

Definitely! Outthentic is script oriented framework and that means it work smoothly with scripts in many ways.

There are two scenarios here.

1. You have a set of related script, that you run independently, for example a suite of scripts related to the same task.

Just place every script into different sub directory under the top of project root directory and run them independently by using `--story` option:

![multi scripts](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/multi-scripts.png)


2. You have one main script and many helper scripts ( libraries ) which you call from this one.

Just place your main script at the top of project root directory and then place helpers scripts under `modules/` directory. Then you can call helpers script _before_ the main script using hooks:

![multi scripts2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/multi-scripts2.png)

See also the question "What is Outthentic project ( or suite ) ?"

## What are the hooks?

Hooks are scripts that get run _before_ your story script. Every story might have a hook. There are many things you can do with hooks, however usually you want use hooks to _run one story before another_ ( see also the question "Multiple scripts support" )

## Can I pass ( command line ) arguments to my scripts ?

Yes you can. There are two cases here.

1. You want to pass arguments to script being called via hook.

If you run script  by hook, then you use `run_story($name,\%args)` function to pass some arguments to. These arguments are accessible by using `story_var()` inside script being called:

![echo](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/echo.png)


2. You pass command line arguments to your script.

Use `strun --param $name=$value --param $name=$value` notation to pass parameters to your scripts via command line.

All the parameters are accessible by `config()` function inside cripts:

![your name](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/your-name.png)

## Can I create default configuration for my script ? 

Yes you can. Create a file named `suite.yaml` at the top of the root directory where you set configuration parameters in YAML format:

![config](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/config.png)
 

## Can you other formats when define script configuration files?

Yes, you have choice of three formats:

* YAML
* JSON
* [Config::General](https://metacpan.org/pod/Config::General)

Just name your configuration file as `suite.yaml`, `suite.json` or `suite.ini` respectively.


## How can I share my scripts using Outthentic ?

You can distributes your Outthentic scripts by using [Sparrow](https://github.com/melezhik/sparrow) - scripts manager.

It's extremely easy as Outthentic is fully integrated with Sparrow. Just a create sparrow meta file and upload the script into [SparrowHub](http://sparrowhub.org) repository:

![sparrow](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/sparrow.png)

## How users can install and run my scripts ?

Outthentic scripts are distributed by Sparrow - script manager. See the question "How can I share my scripts using Outthentic?" on how to share outthentic scripts.

Having your script uploaded to SparrowHub, other can easily install, configure and run it:

![sparrow2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/sparrow2.png)

## Where can I find examples Outthentic scripts ?

A lot of scripts could be found at [SparrowHub](http://sparrowhub.org) - Outthentic script repository.

## Creating wrappers for external scripts.

> I have an external script which I want to use inside my Outthentic scripts, however script's command line arguments are incompatible with Outthentic format ( `--param name=value` and  then `config()->{name}` ). What should I do?

You can use so called free style command line arguments to create Outthentic Bash wrappers for external script.

Use function `cli_args()` which just transparently pass everything comes after `--` in strun invocation:

![external2](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/external2.png)


There is also "magical" coercion of `args` array in configuration file which results in calling external program with its "native" command line arguments:
 
![external3](https://raw.githubusercontent.com/melezhik/outthentic/master/faq/images/external3.png)

Read more about this at Outthentic documentation pages, section [Free style command line parameters](https://github.com/melezhik/outthentic#free-style-command-line-parameters).

## Porting Perl scripts which consumes command line parameters in Getopt::Long and friends format.

> I have already have script which gets parameters using standard Perl modules like Getopt::Long
> so rewriting my script to use Outthentic input parameters format ( `--param name=value` and  then `config()->{name}` ) seems quite demanding. What would you suggest?

This is very close to the previous question "Creating wrappers for external scripts". 

You've got two options here:

1. Rewrite your script to make it compatible with Outthentic input parameters format
2. Create wrapper and use free style command line parameters to call your script inside wrapper.

## How can I declare CPAN dependencies in my scripts by using Outthentic ?

You can create a cpanfile in the project root directory to declare CPAN dependencies for your script and then upload the script to SparrowHub, see the question "How can I share my scripts using Outthentic ?". After that when your script gets installed by Sparrow, CPAN dependencies will be installed as well and so will be accessible in your script.