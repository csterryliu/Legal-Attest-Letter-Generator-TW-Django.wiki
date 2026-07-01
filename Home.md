# How To Set PYTHONPATH
lal_web/lal_web/generator/lal_module/dep/PyPDF2:lal_web/lal_web/generator/lal_module/dep/reportlab/src

# How To Set gunicorn
gunicorn --pythonpath lal_web lal_web.wsgi

# How to test quickly on localhost
cd lal_web \n
PYTHONPATH="lal_web/generator/lal_module/dep/PyPDF2:lal_web/generator/lal_module/dep/reportlab/src" python manage.py runserver