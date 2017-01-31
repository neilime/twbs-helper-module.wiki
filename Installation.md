# Retrieve __TwbsHelper__ module

## With composer (the faster way)

Add this project in via composer require :

    ```bash
    $ composer require neilime/neilime/zf-twbs-helper-module
    ```

## By cloning project (manual)

Clone this project into your `./vendor/` directory.

# Enable __TwbsHelper__ module 

## With Component Installer for Zend Framework 3 Applications  (the faster way)

[Component Installer for Zend Framework 3 Applications](https://github.com/zendframework/zend-component-installer) add automatically the module in your `application.config.php` file
 
## Manually

Enable __TwbsHelper__ module in your `application.config.php` file (Manual)

    ```php
    return array(
        'modules' => array(
            // ...
            'TwbsHelper',
        ),
        // ...
    );
    ```

# Include Twitter Bootstrap assets

## With __AssetsBundle__ module (easy way)

* Install the [AssetsBundle module](https://github.com/neilime/zf2-twb-bundle/tree/1.0)(1.0)
* Install [Twitter Bootstrap](https://github.com/twbs/bootstrap/tree/v2.3.2) (v2.3.2)
* Edit the application module configuration file `module/Application/config/module.config.php`, adding the configuration fragment below:
 
    ```php
    return array(
        //...
         'assets_bundle' => array(
             'assets' => array(
                 'less' => array('@zfRootPath/vendor/twitter/bootstrap/less/bootstrap.less'),
             ),
         ),
         //...
     );
     ```
* Edit layout file `module/Application/view/layout/layout.phtml`, to render head scripts :
 
    ```php
    //...
    echo $this->headScript();
    //...
    ```

## Manually

* Copy `bootstrap.css` file (available on [Twitter Bootstrap website](https://github.com/twbs/bootstrap/archive/v3.0.0.zip)) into your assets folder and add it in your head scripts