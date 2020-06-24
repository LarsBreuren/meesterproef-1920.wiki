![0 X0LAkMUbcG5HivR3](https://user-images.githubusercontent.com/43336468/85553432-3acfdb80-b624-11ea-9b0d-5faf79ab83ba.jpg)

# What is gulp even?
Gulp is a task runner build on Node.js and NPM that can automate the following tasks for you:
- Bundle en minify CSS files
- refresh your browser when you save a file
- Less/Sass compilation
- Watch your files

# How to use gulp?

Firstly you have to install the gulp npm package as so:
```javascript 
npm install --save-dev gulp
```

After this you gave to create a  gulp file where you can put in your tasks.
Sample of a basic gulp file: 

```javascriptvar gulp = require('gulp');

gulp.task('hello-world', function() {
  console.log('hello world');
});
```

# How did i use gulp?
When i first learned about gulp i wasnt that enthusiastic about it. But then i started using it in one of my projects to improve my workflow.
And the second i started using it i was very pleased with it. The first function i used was bundling .CSS files, this way i could seperate my styling files. This created a nice overview of what files i had and what they did and in the end gulp bundled them all to use for my website. 
After this started to automate this process, i was tired of starting the gulp function everytime i had to bundle the files.

My function looked something like this:
```javascript
gulp.task('buildCss', () => {
  return gulp.src('public/css/*.css')
  .pipe(concat('style.css'))
});
```

And with the following line added it was automated:
```javascript
gulp.task('watch', function(){
    gulp.watch('public/css/*.css', gulp.series('buildCss'))
});
```

Now to increase performance i added the cleanCSS package to also minify the bundled css file once one of the seperate css files was saved.
The following lines show how i did that ( note that i did at them to my original buildCss function:

```javascript
.pipe(cleanCSS({compatibility: 'ie8'}))
  .pipe(gulp.dest('public/css/minified'));
```

So what i had now was a folder with seperated .CSS files (nav.css, responsive.css, basicStyle.css etc.). And when i saved one of those the .css files were bundled -> minified. This increased performance and my workflow.

This is how my file looked like in the end:
```javascript
const gulp = require('gulp');
const cleanCSS = require('gulp-clean-css');
const concat = require('gulp-concat-css');

gulp.task('buildCss', () => {
  return gulp.src('public/css/*.css')
  .pipe(concat('style.css'))
  .pipe(cleanCSS({compatibility: 'ie8'}))
  .pipe(gulp.dest('public/css/minified'));
});

gulp.task('watch', function(){
    gulp.watch('public/css/*.css', gulp.series('buildCss'))
});
```

What i also did was adding the gulp task to my package.json so when i start the server buildCss is started as well, so the build was always up to date and minified. I did it like this:

```javascript
  "main": "server.js",
  "scripts": {
    "prestart": "npm run build",
    "start": "npx nodemon",
    "predev": "npm run build ",
    "dev": "nodemon index.js",
    "build": "gulp buildCss",
    "watch": "gulp watch"
  },
```

# Some cool stuff i didn't use but gulp does offer
After my last project i've read that gulp can do image tasks af well. What this means is that gulp can optimize images for you! You just have to give the source map and an output folder, run the task and voilá!
Example of the image task:

```javascript
gulp.task('images', function () {
    return gulp.src('images/*.{png,gif,jpg}')
        .pipe(imagemin())
        .pipe(gulp.dest('dist/images/'));
});
```

The same goes fore JavaScript, you can automaticly clean up your code with the following function:
```javascript
// Script task
gulp.task('scripts', function () {
    return gulp.src('scripts/*.js')
        .pipe(uglify())
        .pipe(gulp.dest('scripts/'));
});
```

# Conclusion
At first I was skeptical about fly but in the end I was very satisfied. I will definitely use it in subsequent projects!
I've also seen some more cool features that gulp has, with JavaScript for example. Things like running unit tests and code analysis, 



# Resources
[Bandonclapp article](http://brandonclapp.com/what-is-gulp-js-and-why-use-it/)