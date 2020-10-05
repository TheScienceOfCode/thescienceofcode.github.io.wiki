Base theme: https://github.com/kakawait/hugo-tranquilpeak-theme

## Code changes

Every code change to the theme (Folder *./themes/tranquilpeak/*) must be tagged using comments: 
* **// Begin TSOC modification** 
* **// EndTSOC modification**

  ```js
  . 
  .
  .

  // Begin TSOC modification
  Modified code...
  .
  .
  // End TSOC modification
  .
  .
  . 
  ```

Example: https://github.com/TheScienceOfCode/thescienceofcode.github.io/commit/d2c42396df8b968490d3e9794309a62b43888f50

## Other changes

* Install *grunt-exec*. 

  ```
  cd .\themes\tranquilpeak
  npm install grunt-exec --save-dev
  ```