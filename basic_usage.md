#Basic Usage
## Install
1. Copy the `lc-wpgenconf` folder in your `wp-content/plugins` folder.  
2. In the administration interface, activate the plugin.  

## Configure
1. Define an id for your plugin  
Usually the name of your plugin, wpgenconf-demo in this documentation
2. In your plugin, define a function named yourid_configuration_definition()  
```
function wpgenconf_demo_configuration_definition()
```
_Note_: hyphens in the name of your plugin are converted to underscores.  
3. This function shall return an array describing your configuration  
See [Configuration array](configuration_array).

## Execute  
1. Call `lc_wpgenconf()`
```
$html = lc_wpgenconf('wpgenconf-demo', wpgenconf_demo_configuration_definition());  
```
_Note_: `lc_wpgenconf()` accepts a third boolean argument, if set to `true` the html chunk will also be echoed.  

_Note_: It may be a good idea to check if the plugin has been correctly loaded before calling it and fail nicely if not. For example : 
```
if(function_exists('lc_wpgenconf') {
  lc_wpgenconf('wpgenconf-demo', wpgenconf_demo_configuration_definition(), true);
} else {
  echo 'lc-wpgenconf not loaded';
}
```
