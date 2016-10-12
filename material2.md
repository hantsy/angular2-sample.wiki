#Material2

There are several projects to adopt Google Material Design into Angular 2.

* 

There is a official Angular 2 subproject to implements Material Design concept. 

More details, go to [Angular Material 2 project](https://github.com/angular/material2). 

## Install Material 2 components

Open command line window, switch to the root of the project. Type the following command to install three Material 2 components:button, card, core. *core* is a base library.

	npm install -S @angular2-material/button @angular2-material/card @angular2-material/core 
	
Unlike the AngularJS 1.x material directives which only includes one javascript will be added, Material 2 provides small fine-grained npm pakcages for every components.

Check the complete [component package list](https://www.npmjs.com/%7Eangular2-material](https://www.npmjs.com/%7Eangular2-material) currently available in the official NPMJS registry, and install the required components into your project.

## Add material 2 components to angular-cli-build.js

Open *angular-cli-build.js*, add **'@angular2-material/\*\*/\*'** at the end of *vendorNpmFiles*. Finally the file content looks like.

	var Angular2App = require('angular-cli/lib/broccoli/angular2-app');

	module.exports = function(defaults) {
		return new Angular2App(defaults, {
			vendorNpmFiles: [
				'systemjs/dist/system-polyfills.js',
				'systemjs/dist/system.src.js',
				'zone.js/dist/**/*.+(js|js.map)',
				'es6-shim/es6-shim.js',
				'reflect-metadata/**/*.+(ts|js|js.map)',
				'rxjs/**/*.+(js|js.map)',
				'@angular/**/*.+(js|js.map)',
				'@angular2-material/**/*'
			]
		});
	};
	
## Configure SystemJS

Configure material 2 modules in the systemjs config file, and let SystemJS find and load them correctly.

	/***********************************************************************************************
	 * User Configuration.
	 **********************************************************************************************/
	/** Map relative paths to URLs. */
	const map: any = {
	  '@angular2-material': 'vendor/@angular2-material'
	};

	/** User packages configuration. */
	const packages: any = {
	};

	// put the names of any of your Material components here
	const materialPkgs: string[] = [
	  'core',
	  'button',
	  'card',
	  'toolbar',
	  'icon',
	  'list',
	  'tabs',
	  'input',
	  'radio',
	  'checkbox',
	  'grid-list',
	  'progress-bar',
	  'progress-circle',
	  'sidenav',
	  'slide-toggle'
	];

	materialPkgs.forEach((pkg) => {
	  packages[`@angular2-material/${pkg}`] = { main: `${pkg}.js` };
	});

Now Material 2 is ready for the project, and you can import the modules and use them now.	