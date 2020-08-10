# Description #
This is a summery of all enqueued scripts for BGTFWv2. The purpose of this doc is to ease the process of managing all enqueued scripts, and ensure they are properly enqueued, and have all the necessary dependancies, as well as help with the jQuery update process started in WordPress v5.5 

NOTE: This is only summerizing the scripts that are enqueued in wordpress by the boldgrid_theme_framework. This does not include any scripts that may or may not be enqueued by Crio Premium, or by Prime. This does not summarize all the modules and dependancies before they are built in the build process.

## Admin Scripts ##

## Customizer Scripts ##

### boldgrid-theme-helper-brehaut-color-js ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/color-js/color.js
* Dependancies
  * NONE

### boldgird-theme-helper-attributes ###
* Enqueue Method : Boldgrid_Framework_Layouts_Post_Meta::enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-layouts-post-meta.php
* Script File    : boldgrid-theme-framework/assets/js/attributes.js
* Dependancies
  * NONE

### bgtfw-customizer-homepage ###
* Enqueue Method : Boldgrid_Framework_Title::customize_controls_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-title.php
* Script File    : boldgrid-theme-framework/assets/js/customizer/homepage.js
* Dependancies
  * jquery

### boldgird-framework-customizer-color-palette-preview ###
* Enqueue Method : Boldgrid_Framework_Customizer_Colors::enqueue_preview_color_palette()
* Enqueue File   : boldgrid-theme-framework/includes/customizer/class-boldgrid-framework-customizer-colors.php
* Script File    : boldgrid-theme-framework/assets/js/customizer/color-palette-preview.js
* Dependancies
  * jquery
  * customize-preview


### boldgrid-device-preview ###
* Enqueue Method : Boldgrid_Framework_Device_Preview::enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/customizer/class-boldgrid-framework-customizer-device-preview.php
* Script File    : boldgrid-theme-framework/assets/js/customizer/device-preview.js
* Dependancies
  * customize-controls

### boldgrid-background-image-cropper ###
* Register Method : Boldgrid_Framework_Customizer_Background::add_background_crop()
* Register File   : boldgrid-theme-framework/includes/customizer/class-boldgrid-framework-customizer-background.php
* Script File     : boldgrid-theme-framework/assets/js/customizer/background-crop.js
* Dependancies
  * jquery
  * customize-controlswp


### bgtfw-customizer-search-js ###
* Enqueue Method : Boldgrid_Framework_Customizer_Search::enqueue()
* Enqueue File   : boldgrid-theme-framework/includes/customizer/class-boldgrid-framework-customizer-search.php
* Script File    : boldgrid-theme-framework/assets/js/customizer/search.js
* Dependancies
  * NONE


### bgtfw-customizer-widget-meta-controls ###
* Enqueue Method : Boldgrid_Framework_Customizer_Widget_Meta::customize_controls_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/customizer/class-boldgrid-framework-customizer-widget-meta.php
* Script File    : boldgrid-theme-framework/assets/js/customizer/widget-meta/controls.js
* Dependancies
  * customize-widgets

### bgtfw-customizer-widget-meta-title-partial ###
* Enqueue Method : Boldgrid_Framework_Customizer_Widget_Meta::enqueue_preview_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/customizer/class-boldgrid-framework-customizer-widget-meta.php
* Script File    : boldgrid-theme-framework/assets/js/customizer/widget-meta/title-partial.js
* Dependancies
  * customize-preview
  * customize-selective-refresh

## Editor Scripts ##

### bgtfw-gutenberg ###
* Enqueue Method : Boldgrid_Framework_Editor::gutenberg_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-editor.php
* Script File    : boldgrid-theme-framework/assets/js/gutenberg.js
* Dependancies
  * wp-edit-post


## Front End Scripts ##

### bootstrap-scripts ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/boldgrid-bootstrap-shim.js
* Dependancies
  * jquery

### boldgrid-bootstrap-bootstrap ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/bootstrap/bootstrap.js
* Dependancies
  * jquery

### bgtfw-smartmenus ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/smartmenus/jquery.smartmenus.js
* Dependancies
  * jquery

### boldgrid-front-end-scripts ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/front-end.js
* Dependancies
  * jquery

### float-labels ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    :boldgrid-theme-framework/assets/js/float-labels.js/float-labels.js
* Dependancies
  * NONE

### boldgrid-wow-js ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/wow/wow.js
* Dependancies
  * boldgrid-front-end-scripts

### boldgrid-nicescroll-js ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/niceScroll/jquery.nicescroll.js
* Dependancies
  * boldgrid-front-end-scripts

### boldgrid-goup-js ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/goup/jquery.goup.js
* Dependancies
  * boldgrid-front-end-scripts

### theme-js ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : js/theme.js
* Dependancies
  * jquery

### bgtfw-modernizr ###
* Enqueue Method : BoldGrid_Framework_Scripts::boldgrid_enqueue_scripts()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-scripts.php
* Script File    : boldgrid-theme-framework/assets/js/modernizr.js
* Dependancies
  * boldgrid-front-end-scripts

### bgtfw-woo-quantity ###
* Enqueue Method : BoldGrid_Framework_Woocommerce::enqueue()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-woocommerce.php
* Script File    : boldgrid-theme-framework/assets/js/woocommerce/quantity.js
* Dependancies
  * jquery

### bgtfw-woo-tabs ###
* Enqueue Method : BoldGrid_Framework_Woocommerce::enqueue()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-woocommerce.php
* Script File    : boldgrid-theme-framework/assets/js/woocommerce/tabs.js
* Dependancies
  * jquery

### bgtfw-woo-user-login ###
* Enqueue Method : BoldGrid_Framework_Woocommerce::enqueue()
* Enqueue File   : boldgrid-theme-framework/includes/class-boldgrid-framework-woocommerce.php
* Script File    : boldgrid-theme-framework/assets/js/woocommerce/user-login.js
* Dependancies
  * jquery