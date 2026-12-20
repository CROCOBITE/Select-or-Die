Select-or-Die
=============

Yet another jQuery plugin to style select elements. I'll update the reademe file in a couple of days, meanwhile you can find a demo and documentation over at http://vst.mn/selectordie

## Security follow-up for Claude

Please validate and address these audit items:

- In `_src/selectordie.js`, validate option values before using them for navigation (`window.location.href` or `window.open`). Allow only safe relative URLs and `http:`/`https:` destinations; reject executable or unsupported schemes such as `javascript:`, `data:`, `vbscript:`, and `file:`. Add regression tests for malicious values and valid navigation.
- Replace the obsolete jQuery 1.8.0 and 2.1.0 copies under `_demo/!inc/js/` with a maintained supported version, or remove them if they are no longer needed. Update the demo and verify plugin compatibility.

Treat these as items to verify against the current code before changing behavior. Add focused regression tests, preserve intended plugin behavior, and report any item that cannot be reproduced.