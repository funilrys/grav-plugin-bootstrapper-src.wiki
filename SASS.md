# Edit bootstrap SASS files and Generate `.css`

## Warning
* Do not delete the `gulpfile.js` file.
* Do not edit the `gulpfile.js` if you don't know what you do

## Installing dependencies
**Be sure that you execute the following before trying to do anything.**

*Assuming you're on the `user/plugins/bootstrapper/` directory.*
``` bash
cd src/sass
npm install
bower install
```

## Edition

### Structure

#### File used to build `bootstrap.css` and `bootstrap-theme.css`

By defaut the [**Bootstraper Plugin**](https://github.com/getgrav/grav-plugin-bootstrapper) is delivered with `bootstrap.css` and `bootstrap-theme.css` which are located in the `css` directory.

We're doing the same with our basic files `base.scss` and `theme.scss`.
#### Important
* **`base.scss` is used to generate `bootstrap.css`**
* **`theme.scss` is used to generate `bootstrap-theme.css`**

#### Bootstrap original files
You can find bootstrap original files under 
```
/srs/sass/bower_components/bootstrap-sass/assets/stylesheets/bootstrap/
```

## Full Exemple of usage
#### What I want to do ?
I want to change the defaut font size of body. 
#### Where can I do that ?

The bootstrap variable for that is `$font-size-base` and is located under :

```
/srs/sass/bower_components/bootstrap-sass/assets/stylesheets/bootstrap/_variable.scss
```
### How I change what I want ?

I **first** have copy the original file I want to edit in the base folder. 

*Assuming you are in the `src/sass/` directory*

In command line we copy with the following :
```bash
cp bower_components/bootstrap-sass/assets/stylesheets/bootstrap/_variables.scss .
```

**Then** we add the `@import` variable to `base.scss` above `@import "bootstrap";`

So we get `base.scss`:
``` scss
@import "variables"; // Naming convention : _navbar.scss = @import "navbar"
@import "bootstrap";
```

Finally we can edit the file `src/sass/_variables.scss` which is gonna be used when we build bootstrap because we declare it with `@import "variables";`

## Generate Bootstap files

To generate simply execute the following under the `src/sass/` directory

```
gulp
```

### File generated after execution of `gulp`

```
bootstrapper/
├── css/
│   ├── bootstrap.css
│   ├── bootstrap.min.css
│   ├── bootstrap-theme.css
│   └── bootstrap-theme.min.css
└── fonts/
    ├── glyphicons-halflings-regular.eot
    ├── glyphicons-halflings-regular.svg
    ├── glyphicons-halflings-regular.ttf
    └── glyphicons-halflings-regular.woff
    └── glyphicons-halflings-regular.woff2
```