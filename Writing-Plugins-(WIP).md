- [How To Write a Plugin for LRR](#docker-installation-recommended)
  * [Available Language and Modules](#building-your-own)
  * [Plugin Metadata](#cloning-the-base-lrr-image)
  * [Expected Input](#cloning-the-base-lrr-image)
  * [Global and One-Shot Arguments](#cloning-the-base-lrr-image)
  * [Expected Output](#cloning-the-base-lrr-image)
  * [Installing and Testing your Plugin](#cloning-the-base-lrr-image)
- [Boilerplate and Frequently used API functions](#native-linux-installation)
  * [Plugin Template](#a-small-fyi-about-vendor-perl)
  * [API functions](#needed-dependencies)


## How To Write a Plugin for LRR

LANraragi supports a Plugin system for importing metadata from various sources: External Web APIs, embedded text files, etc.  
This part of the documentation aims at giving pointers to would-be Plugin developers. 

### Available Language and Modules

Plugins are expected to be [Perl Modules](http://www.perlmonks.org/?node_id=102347).  
Only one subroutine needs to be implemented for the module to be recognized: `get_tags`, which contains your working code.  You're free to implement other subroutines for cleaner code, of course.

Once the module is recognized, it will be available for use in LANraragi.  
All Perl features are available for use, as well as all installed CPAN Modules and LRR API functions present.  
Basically, _as long as it can run, it will run_.  

**A Small Warning**: As you might've guessed, Plugins run with the same permissions as the main application.  
This means they can modify the application database at will, delete files, and execute system commands.  
None of this is obviously an issue if the application is installed in a proper fashion (Docker/Vagrant, or non-root user on Linux _I seriously hope you guys don't run this as root_).  

Still, as said in the User Documentation, be careful of what you do with Plugins.

### Plugin Metadata  

### Expected Input 

The following section deals with writing the `get_tags` subroutine.  


### Global and One-Shot Arguments

Besides information about the archive, LRR can also transmit to your plugin two arguments: A Global argument and a One-Shot Argument.  

The **Global Argument** can be set by the user in Plugin Configuration, and is transmitted every time.  
Typical uses for it include login credentials for a remote website, configuration options, etc. Basic stuff.

The **One-Shot Argument** can be set by the user every time he uses your Plugin on a specific file, through LRR's Edit Menu.  
It's more meant for special overrides you'd want to use for this specific file:  
For example, in E-Hentai and nHentai plugins, it can be used to set a specific Gallery URL you want to pull tags from. 

If you want the user to be able to enter those arguments, the `global_arg` and `oneshot_arg` fields must be present in metadata, and contain brief descriptions of what your arguments are for.

### Expected Output

Once you're done and obtained your tags, all that's needed for LRR to handle them is to return a hash containg said tags:

<pre>return ( tags => "my tags" );</pre>

If you couldn't obtain tags for some reason, you can tell LRR that an error occurred by returning a hash containing an "error" field:

<pre>return ( error => "my error :(" );</pre> 

If you do this, no tags will be added for this archive, and the error will be logged/displayed to the user.

### Installing and Testing your Plugin

Installing a Plugin is as simple as dropping the .pm file in LANraragi's Plugin directory.  
Restart the app, and your Plugin's name should appear on the initial listing.  

Once this is done, you can test your plugin by simply using it, either by enabling it for Auto-Tagging or on individual archives.  
If LANraragi is running in Debug Mode, debug messages from your plugin will be logged. 

## Boilerplate and Frequently used API functions

### Plugin Template

Examples speak better than words: The code below is a fully-working plugin stub. 
<pre>package LANraragi::Plugin::MyNewPlugin;

use strict;
use warnings;

#Plugins can freely use all Perl packages already installed on the system 
#Try however to restrain yourself to the ones already installed for LRR (see tools/cpanfile) to avoid extra installations by the end-user.
use Mojo::UserAgent;

use LANraragi::Model::Plugins;

#Meta-information about your plugin.
sub plugin_info {

    return (
        #Standard metadata
        name  => "Plugin Boilerplate",
        namespace => "dummyplug",
        author => "Hackerman",
        version  => "0.001",
        description => "This is base boilerplate for writing LRR plugins.",
        #If your plugin uses/needs custom arguments, input their name here. 
        #This name will be displayed in plugin configuration next to an input box for global arguments, and in archive edition for one-shot arguments.
        global_arg => "This is a global argument that will be used on all executions of this plugin",
        oneshot_arg => "This is a one-shot argument that can be entered by the user when executing this plugin on a file"
    );

}

#Mandatory function to be implemented by your plugin
sub get_tags {

    #LRR gives your plugin the recorded title for the file, the filesystem path to the file, and the custom arguments if available.
    shift;
    my ($title, $thumbhash, $file, $globalarg, $oneshotarg) = @_;

    #Use the logger to output status - they'll be passed to a specialized logfile and written to STDOUT.
    my $logger = LANraragi::Model::Utils::get_logger("My Cool Plugin","plugins");

    #Work your magic here - You can create subroutines below to organize the code better
    $logger->info("Gettin' tags");
    my $newtags = &get_tags_from_somewhere #To be implemented
    my $error = 0;

    #Something went wrong? Return an error.
    if ($error) {
        $logger->error("Oh no");
        return ( error => "Error Text Here");
    }

    #Otherwise, return the tags you've harvested.
    return ( tags => $newtags );
}

sub get_tags_from_somewhere {
    
    #Tags are expected to be submitted as a single string, containing tags split up by commas. Namespaces are optional.
    return "my:new, tags:here, look ma no namespace"; 
}

1;</pre>

### API Functions 

This section contains a few bits of code for things you'd want to be doing with Plugins.

* **Write messages to the Plugin Log**

* **Make requests to a remote WebService**

* **Read values in the LRR Database**

* **Extract files from the archive being examined**
