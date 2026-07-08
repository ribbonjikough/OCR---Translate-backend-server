#  run_server OCR + Translator

> **Last modified:** 28/8/2024

> **Repository Status**  
> This repository acts as an archive for future reference or just in case situation.

---

<br>

##  Preview taken completely from extension in Mozilla Firefox

[**Preview of OCR + Translate**](https://addons.mozilla.org/en-US/firefox/addon/ocr_extension/)

---

##  What is this?

A browser extension for running in-place translation of images in an active tab.

##  How does this work?

> **This is not a standalone tool!!!**

The extension, when activated on a tab, will grab all existing and new images and send them to a [backend server](https://github.com/Crivella/ocr_translate), that will perform the OCR and translation.

The server will reply with a list of textboxes, that the extension will overlay on top of the image.

The idea behind this project, is to have a self-hosted instance of the [backend server](https://github.com/Crivella/ocr_translate), which, by using pre-downloaded or self-generated/fine-tuned models is capable of running without any internet connection.

##  Why do you need to access your data on all the websites you visit?

This permission is required to allow the extension to inject its content script on all pages.

This is necessary to be able to grab all images and send them to the server for processing.

## 📚 Documentation Links

-  [Addon usage documentation](https://github.com/Crivella/ocr_extension?tab=readme-ov-file#usage)
-  [Server readme](https://github.com/Crivella/ocr_translate?tab=readme-ov-file#ocr_translate)
-  [Server detailed documentation](https://crivella.github.io/ocr_translate/)

##  Privacy Policy

[Privacy policy](https://addons.mozilla.org/en-US/firefox/addon/ocr_extension/privacy/)

This tool does not collect any data from the user.

Depending on the plugin used , part of the box/ocr/tsl pipeline could be ran on outside services (This will be highlighted in the plugin description)

---

#  TLDR

1. Install the extension.
2. Download and run the server.
3. Open the extension popup menu and use the **"Plugins"** section to install plugins in the server. Different plugins will enable different type of models.
4. Select the source and destination language in the first form and hit submit.
5. Select the BOX/OCR/TSL models and click submit (could take some time especially the first time if the server has to download them).
6. Use the page action (icon in the URL box) to activate the extension on a page.

---

##  Repository 🔗

[**ocr_translate by Crivella**](https://github.com/Crivella/ocr_translate)
