```
--- client/app/vendors/angular-material/angular-material.js	2014-11-18 18:31:34.000000000 +0100
+++ /Users/himmelattack/Downloads/material-0.0.3/dist/angular-material.js	2014-11-18 17:07:36.000000000 +0100
@@ -1010,7 +1010,7 @@
     // function.
     attr.type = 'checkbox';
     attr.tabIndex = 0;
-    inputDirective.link.pre(scope, {
+    inputDirective.link(scope, {
       on: angular.noop,
       0: {}
     }, attr, [ngModelCtrl]);
```
