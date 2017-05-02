Hey there, nice to see you step by. Here's how you use this:

Installation:

Drop the compiled jar into your plugins folder. Boom. You're set! Start your server and the plugin will create all necessary configs and save files for you. Keep in mind that as of Version 3.2 the modules are still contained in the jar by default, however as of 3.3 (yet to be released), the modules will no longer be contained by default but they'll be located in /plugins/JavaUtils/classes/[path]

The config file JavaUtils.yml will contain an autoload section where you add the classpath to any modules you want to be loaded automatically on startup. Version 3.1 upwards support this feature.

To load a module on runtime, simply use "/modules load [path]" - be aware however that this will halt the server until the loading was finished to keep everything thread safe. Also unloading modules currently is not possible without a server restart.

Coding:

Modules have to implement Module and be annotated with the @Version annotation which will be checked on load to ensure compatibility. Version 3.1 upwards grants compatibility for Modules of Version 2.x as of now.

Further info to be following