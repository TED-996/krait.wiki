# Frequently Asked Questions / How to do X

## Preliminaries: 

* The `site_root` is the directory in which krait is run.
* The `site_root` should contain a directory named `.config` and, for MVC sites, additionally, one usually named `.view` and directories named `.ctrl` and / or `.py`

## How to do X

1. How to create a simple MVC page?  
Let's say you're trying to create an MVC page at `/folder/page`. Obviously, a folder is not necessary, or there cand be more (like `/parent/child/page`)
    * First, create directories `site_root/folder`, `site_root/.py/ctrl/folder` and `site_root/.view/folder` if they don't exist.
	* Then, let's create the controller. Create a file named `site_root/.py/ctrl/folder/page.py` that contains the following code:
		```
		import mvc
		
		class PageController(object):
			def __init__(self, arg1, arg2):  # args: whatever your controller needs to know to show on the page
				self.attr1 = arg1  # set controller attributes to your arguments
				self.attr2 = arg2
				self.attr3 = arg1.attr3  # obviously not only arguments
				# you can also query the DB here, anything that the controller needs to expose to the view
			
			def get_view(self):
				return ".view/folder/page.html"
		```
	* Then let's create the routable page. Create a file named `site_root/folder/page.py` that contains the following code:
		```
		from ctrl.folder import page
		import mvc  # this is not strictly necessary but doesn't hurt

		mvc.set_init_ctrl(page.PageController(arg1, arg2))  # arguments are whaterver the controller expects (for example, the request)
		```
	* Then, let's create the view. Create a file named `site_root/.view/folder/page.html`. This is an usual HTML page that can also reference variables in the controller. See the pyml syntax (TODO) for details. The variable `ctrl` references the object given as an argument to `mvc.set_init_ctrl()` in the routable page (use like `@ctrl.attr1`).  
	**IMPORTANT: The view must set its content-type. This is achieved with the following code:**
		```
		@{set_content_type(ext="html")}
		```
