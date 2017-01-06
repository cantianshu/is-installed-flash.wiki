Welcome to the is-installed-flash wiki!


(function() {
	var ie_flash;
	try {
		ie_flash = (window.ActiveXObject && (new ActiveXObject("ShockwaveFlash.ShockwaveFlash")) !== false)
	} catch (err) {
		ie_flash = false;
	}
	var _flash_installed = ((typeof navigator.plugins != "undefined" && typeof navigator.plugins["Shockwave Flash"] == "object") || ie_flash);
	return _flash_installed;
})()