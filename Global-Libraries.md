Some JS-Libraries are heavily used by most components of the entire software. They are imported in the main `index.php` file and can be used by every module without caring about import.

Global libraries are stored under `assets/libs`

This libraries are:
- jquery
- bootstrap
- bootstrap-toggle
- ckeditor
- fontawesome
- sweetalert
- stubegru's module loader

All other libraries that are used for one special module should be imported as own modules and [marked as dependencies](Module-dependencies) of the special module.