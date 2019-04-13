_**nsee2**_ is a tool for embedding the various and sundry resources needed for an HTML5/JS based game (images, sounds, CSS, html, data, and code) into a single packed .html file for ease of distribution. Binary data files are encoded as base64 string constants. It supports incremental compilation (so that large projects do not take a very long time to repack when a single change is made.)

### Use

`nsee2 template.html one/ or/ more/ directories/`

Invoking nsee2 as above will generate a packed file, `template.pack.html`, which replaces certain special comments in `template.html` using the embedded resources found in the directories. nsee2 also generates glue code to create an object hierarchy in JavaScript (the _res hierarchy_), so that resources can be trivially accessed from scripts. All resources are guaranteed to be loaded, if applicable, when accessed through the res hierarchy. The names of all files and directories to be included should be valid javascript identifiers (though it is safe to have other files, e.g. swapfiles and invisible files used for source code management, as long as their extensions are not recognized by nsee2 - see below for the list of recognized file extensions.)


Different kinds of files (identified by file extensions) will be integrated into the packed file in different ways:

 * Images (`.png`, `.gif`, `.jpg`) are placed into the res hierarchy as Image (i.e. `<img>` tag) objects. 
 * Audio (`.mp3`, `.ogg`, `.wav`) files are placed into the res hierarchy as Audio (i.e. `<audio>` tag) objects.
 * JSON (`.json`) or YAML (`.yaml`) files are placed into the res hierarchy as JavaScript objects. (Note that YAML is translated at embed-time; it is not necessary to use jsyaml.)
 * HTML (`.html`, `.htm`) or plain text (`.txt`) files are placed into the res hierarchy as strings.
 * JavaScript (`.js`) files are _not_ placed into the res hierarchy, but instead simply included in the packed file. No guarantee is made with the respect to the order in which they will be included, which must be borne in mind.  
 * Class/Instance support: If a directory contains a file named after the directory with a `.js` extension, (e.g. the directory `Map/` contains a file `Map.js`) then rather than all the `.json` or `.yaml` files in the directory being included into the object hierarchy as generic JS objects, they will instead become instances of the class of the same name as the directory. The class must have a constructor that takes no parameters. The new instance will be updated with the values in the JSON/YAML file using Object.assign().)


The files end up in a hierarchy in the global namespace. For example, if I have a file `res/foo/bar.txt`, then, in JavaScript, I will be able to refer to a string called `res.foo.bar` in my code.