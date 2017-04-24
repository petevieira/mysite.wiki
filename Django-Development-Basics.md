**1. create a Django app called newapp:**
```bash
cd into project/
python manage.py startapp newapp
```

**2. add newapp to INSTALLED_APPS in project/project/settings.py**

**3. create urls.py in newapp with the following content:**
```python
# newapp/urls.py
from django.conf.urls import url
from newapp import views

urlpatterns = [
  url(r'^$', views.HomePageView.as_view()),
]
```

**4. add newapp's urls to project in project/project/urls.py in urlpattern:**
```python
  url(r'^', include('newapp.urls')),
```

**5. add basic content to newapp/views:**
```python
from django.views.generic import TemplateView

class HomePageView(TemplateView):
  def get(self, request, **kwargs):
    return render(request, 'index.html', context=None)
```

**6. create templates folder in newapp:**
```bash
mkdir project/newapp/templates

```
**7. create index.html in templates folder with the following basic content:**
```bash
touch project/newapp/templates/index.html
```
```html
<!-- newapp/templates/index.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>NewApp!</title>
  </head>
  <body>
    <h1>Howdy! I am Learning Django!</h1>
  </body>
</html>
```

**8. create data models and set up the admin site:**
```python
class MediaBase(models.Model):
  name = models.CharField(max_length=50, default="default name")

  def __str__(self):
    return self.name

  class Meta:
        abstract=True # Set this model as Abstract

class Film(MediaBase):
  dubbed_languages = models.CharField(max_length=50)
```

**9. Make migration:**
```bash
python manage.py makemigrations
python manage.py migrate
```
**10. Register Models on admin site:**
In NewApp/admin.py register models
```python
from .models import *

admin.site.register(Film)
admin.site.register(TvShow)
```

**11. Edit Database on Admin site:**
```html
http://127.0.0.1:8000/admin
```