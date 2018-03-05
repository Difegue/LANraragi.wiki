If you're reading this, you're probably in front of a freshly-unboxed LANraragi installation.  
Here are a few guidelines to make the most out of it.

## First Steps and Configuration

The first step you'll probably do is head to the Configuration page to change/disable the default password.  

When logged in as Admin in LRR, you have access to the full functionalities of the app.  
Unlogged users can only read (and download) archives that are already on the server.  

If you're running the app on a server that's potentially accessible by others, I recommend leaving password protection enabled and changing the default password. (Although there's already a big red popup to remind you of that you can't really say it enough)  

Besides password protection, the Configuration page has a few detailed lesser settings you can tweak at will.  

## Adding and Reading Archives

One of LRR's core concepts is the **content folder.**  
This folder contains all the user-generated data:  
- Archives (in zip/rar/targz/lzma/7z/xz/cbz/cbr format)  
- Thumbnails for said archives
- The Redis database (_Docker/Vagrant only_)  

By default, this folder is placed at the root of the LRR installation, but you can configure it to use any folder on your machine instead.  

You can add archives to the application by either copying them to the content folder, or using the built-in uploader tool.  
They'll be automatically indexed and added to the database.  
Plugins will also be ran automatically to try and fetch metadata for them, if enabled. (See the category below for more information.)

When reading an archive, it is automatically extracted to a temporary folder.  
This folder is then simply loaded into the built-in Reader.  
You can click the information icon on the right-side of the Reader to know more about its controls.

## Importing Metadata (Plugins)

LANraragi supports the use of **Plugins** to fetch tags for your archives.  
Said Plugins can be used in two different ways:

- On a per-archive basis
- Automatically on every newly added archive.  

To use a plugin on a single archive, you need to access its **editing** page by clicking the pencil icon on the main view.  
[Add Screenshot here]  

To use plugins automatically, you need to enable the option in Configuration first.  
[Screenshot 2]  
Once this is done, you can use the **Plugin Configuration** page to choose which plugins will be automatically executed, and set their options if they need any.

## Other Options

### Themes

### Database Backup/Restore

### Statistics

### Logs

