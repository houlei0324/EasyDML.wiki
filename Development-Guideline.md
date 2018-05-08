Welcome to the EasyDML wiki!

# Style
EasyDML follows Google Python style.  
[Google Python Style (中文版)](http://zh-google-styleguide.readthedocs.io/en/latest/google-python-styleguide/python_style_rules/#comments)

# Documentation
You can use Sphinx to generate documentation automatically.  
[Sphinx](http://www.sphinx-doc.org/en/stable/) is a tool that makes it easy to create intelligent and beautiful documentation, written by Georg Brandl and licensed under the BSD license.  
**How to use:**  
* use `pip install sphinx` to install.
* after installation, create a folder and in this folder  
in cmd(for windows) or shell(for linux): `sphinx-quickstart `to start sphinx and do some configures according to the prompt.
* then there will be `source` and `build` folders, you should config `source/conf.py` and add the path of EasyDML in:  
`sys.path.insert(0, os.path.abspath('D:\\Projects\\EasyDML'))`  
`sys.path.insert(0, os.path.abspath('D:\\Projects\\EasyDML\\src'))`
* finally, use `make html` to generate the html documentation, the results will be saved in `build` folder.