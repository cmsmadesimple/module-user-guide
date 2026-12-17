# UserGuide

Create a guide for editors inside the CMS Made Simple admin panel. Organize instructions into tabs, add videos and print the finished guide from the browser.

## Create a guide

1. Give readers **UserGuide - Use** and grant **UserGuide - Manage** to the people responsible for maintaining the guide.
2. Add a page for each task. Include a Vimeo or YouTube video, a local video file or embed code where a demonstration helps.
3. Drag the tabs into the order readers should follow. Check which pages are active and mark administrator instructions **Admin only**.
4. Review the guide with an editor account. Readers with the Use permission cannot see administrator-only pages.

## Customize and print

Choose the module name and admin menu section in the options. Add styles to `assets/module_custom/UserGuide/custom.css` and scope them to `.guide`. If Smarty processing is enabled, wrap literal examples in `{literal}` and `{/literal}`.

Use the browser's Print command to print the guide. Enable headers and footers in the print dialog if needed.

## Transfer a guide

Export the pages as XML. If you select an image folder, the export includes all images in that folder and restores them to the same location on import. Imported pages follow existing pages, and the site's options stay unchanged.

If UserGuide2 or UsersGuide is installed, use the separate migration option to bring across its content and settings.
