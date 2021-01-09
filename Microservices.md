Resources:
* [Introduction to Microservices, Docker, and Kubernetes](https://www.youtube.com/watch?v=1xo-0gCVhTU)
* [64) Python Microservices Web App (with React, Django, Flask) - Full Course - YouTube](https://www.youtube.com/watch?v=0iB5IPoTDts&feature=youtu.be)

Notes:

* [django-cors-headers](https://pypi.org/project/django-cors-headers/) allows in-browser requests to your Django application from other origins. Requires changes in settings.py
* To create Django db (using 'products' as package name):
1. `docker-compose exec backend sh`
2. `python manage.py startapp products`
3. Implement models in models.py module
4. `python manage.py makemigrations`
5. `python manage.py migrate`