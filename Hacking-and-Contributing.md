

### Environment Setup and Debug Mode

Once you've got a running LANraragi instance, you can basically dive right into the files to modify stuff to your needs. As you need raw access to the files, a native OS install is needed! I recommend a Linux or WSL install, as the _morbo_ development server only works on Linux.  

Said development server can be ran with the `npm run dev-server` command.  
The major difference is that this server will automatically reload when you modify any file within LANraragi.  

**Hot Tip** : Due to being a separate process, the Background worker will not auto-reload. If modified, you'll have to kill/restart the entire server by hand.

You'll also probably want to enable **Debug Mode** in the LRR Options, as that will allow you to view debug-tier logs, alongside the raw Mojolicious logs.


### Codebase Architecture and Style

LRR is written in Perl on the server-side with the help of the [Mojolicious](http://mojolicious.org/) framework, with basic JQuery on the clientside. No real frameworks are being used at this time.  

**npm** is used for JavaScript dependency management and basic shortcuts, while **cpanm** is used for Perl dependency management.

## Coding Style  



## Background Worker

## Installation Script 


For PRs, as long as I can read it, it's fine! Which [might be easier said than done](https://www.perl.com/pub/2000/01/10PerlMyths.html/#Perl_looks_like_line_noise). 






<pre>
- root/
    - content/ <- Empty folder, present as a default for adding archives to the app.
    - functions/ <- Core application code, split into files for each part of the app.
        - functions_config.pl <- This one in particular contains the default configuration values as well as Redis database settings.
    - img/ <- Media and thumbnail storage
    - js/ <- Core application JavaScript
    - styles/ <- Theme storage and core application CSS
    - templates/ <- HTML files used by the matching core pages. 
    - tests/ <- Tests. Ran by npm when executing the command npm test. 
    - tools/ <- Deployment files and scripting for Docker/Vagrant.
    - *.pl files <- Core pages:
        - ajax.pl <- API functions used by JavaScript for various small operations (metadata saving, thumbnail generation, etc.)
        - backup.pl <- Database Backup page.
        - config.pl <- Webapp Configuration page.
        - edit.pl <- Metadata Edition page.
        - index.pl <- Landing page, archive list. 
        - login.pl <- Login page.
        - random.pl <- "Give me a random archive" page.
        - reader.pl <- Archive Reader.
        - stats.pl <- Database Statistics page. 
        - tags.pl <- Mass Tagging page. 
        - upload.pl <- Archive Uploader. 


</pre>