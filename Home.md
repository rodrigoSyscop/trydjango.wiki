# TryDjango


## Preparation

```bash
python3 -m venv --prompt trydjango .venv
source .venv/bin/activate
pip install --upgrade pip
pip install django==2.0.7
pip install pylint
```


## Creating a new project

```bash
django-admin startproject trydjango .
```


## Initializing git

```bash
touch .gitignore
echo '.venv/' > .gitignore
git init
git commit -am "First commit"
```


## Testing on browser

```bash
python manage.py runserver
```

## Migrations

Get rid of `unapplied migration(s)` warnings:

```bash
python manage.py migrate
```

Tell git don't track your database file:

```bash
echo '*.sqlite3' >> .gitignore
# and if you are using vscode, like I do
# tell git don't track .vscode/ folder too

git commit -am "Don't track db file"
```


## Creating admin user

```bash
python manage.py createsuperuser
```

You can fill only username and password (at leat 8 characters).
Then runserver `python manage.py runserver` and go to http://127.0.0.1:8000/admin and log into admin area. You can then edit your admin user filling First Name, Last Name, and e-mail. Save it and explore the admin area. That's it, nice and easily. Super friendly!


## Creating your first app

```bash
./manage.py startapp products
```

Got to `./products/models.py` and create a few fields:

```python
from django.db import models

class Product(models.Model):
    name        = models.CharField(max_length=64)
    description = models.TextField()
    price       = models.DecimalField(decimal_places=2, max_digits=10)

```


> **Tip**: you can get to know about model fields at [Model Field Reference](https://docs.djangoproject.com/en/2.1/ref/models/fields/).

Tell django about your new app putting this new line at `INSTALLED_APPS` list at `settings.py`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'products'
]
```


Put your new model into database:

```bash
./manage.py makemigrations
./manage.py migrate
```


## Get your products at the admin panel

Register your new `Product` model at `products/admin.py`:

```python
from django.contrib import admin

from .models import Product

admin.site.register(Product)

```

Run server again, got to your admin page and try to register a new Product.
Easy and peasy!

> **Note** During development you might want to "rebuild all your migrations" applying them from a clean database state. In that case delete all these files: `*/migrations/*`, `*/migrations/*`, and the `db.sqlite3`. You will have to recreate your superuser by running `./manage.py createsuperuser`.

## Adding new Products using shell

```bash
./manage.py shell
```

```
>>> from products.models import Product
>>> Product.objects.all()
<QuerySet [<Product: Product object (1)>]>
>>> Product.objects.create(name='Moto G5', description='not so awesome phone', price=249.99)
<Product: Product object (2)>
```


## Adding a new landing page

```bash
./manage.py startapp pages
```

Register your new `pages` app into `INSTALLED_APPS` list at `settings.py`.
Then create your new view at `pages/views.py`:

```python
from django.http import HttpResponse
from django.shortcuts import render

def home_view(*args, **kwargs):
    return HttpResponse("<h1>Hello World</h1>")

```

And finally map the root url `''` to this new `home_view` at `trydjango/urls.py`:

```python
from django.contrib import admin
from django.urls import path

from pages.views import home_view

urlpatterns = [
    path('', home_view ),
    path('admin/', admin.site.urls),
]
```

Run your server and hit http://127.0.0.1:8000/. You should see `Hello World`.
Yeah! Thats it!


## Organizing pages

How about you starting to add multiple pages, like "Contact", "About", and so on. Your main urls will quicky start getting messy. In that case you can designate all pages to urls module inside pages app.

Start creating `pages/urls.py`:

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
    path('about', views.about, name='about'),
    path('contact', views.contact, name='contact'),
]
```

Then map any root url `''` to that new module at `trydjango/urls.py`:

```python
from django.contrib import admin
from django.urls import include, path


urlpatterns = [
    path('', include('pages.urls')),
    path('admin/', admin.site.urls),
]
```

That's it, you will get the same result as before with two new pages `/contact` and `/about`. Try it!


## Using templates

We usually don't return a response straight from views. We delegate it to a template engine tha reads a template file and then return to the user.

We can accomplish that by changing our `pages/views.py` to:

```python
from django.http import HttpResponse
from django.shortcuts import render

def index(request, *args, **kwargs):
    return render(request, 'pages/index.html')

def about(request, *args, **kwargs):
    return render(request, 'pages/about.html')

def contact(request, *args, **kwargs):
    return render(request, 'pages/contact.html')

```

And then creating these three files at `pages/templates/pages`:

`index.html`:

```html
<h1>Helo World</h1>
```

`about.html`:

```html
<h1>About page</h1>
```

`contact.html`:

```html
<h1>Contact page</h1>
```


Django looks for templates at installed apps `templates/` directories by default.
Yeah, you did it again! Try to access those same URLs, all should be working the same way as before.


## Template inheritance

Create a base template at `pages/templates/pages/base.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>OperacionalTI</title>
</head>
<body>
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
{% block content %}
    Replace me
{% endblock content %}
</body>
</html>
```

Have you noticed those `{% block content %}` and `%{endblock content %}`? They are part of django templating engine.

Now update yours `pages/templates/pages/index.html`:

```html
{% extends 'pages/base.html' %}

{% block content %}
<h1>Helo World</h1>
{% endblock content %}
```

Here we are extending the base template and replacing the `content` block by our own content. Try yourself doing the same for `about.html` and `contact.html` pages.


We can also extract partial templates into their own template files. Update the `<body>` of your `base.html` like that:

```html
<body>
{% include 'pages/navbar.html' %}

{% block content %}
    Replace me
{% endblock content %}

{% include 'pages/footer.html' %}
</body>
```

Then create your `navbar.html`:

```html
<ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
</ul>
```

and also your `footer.html`:

```html
<p>2018 - OperacionalTI</p>
```

Pretty cool! You should get the exact same results but with a much better organized content into your own files.


## Inject data into templates

We can easily pass data to our templates by using a context dictionary.
Lets change our `about.html` template:

```html
{% extends 'pages/base.html' %}

{% block content %}
<h1>About page</h1>

<p>Hi, my name is {{ name }}, I'm {{ age }} years old and I'm {{ job }} trying to learn Django!</p>

{% endblock content %}
```

And now we just have to build a context dictionary and pass it to `render()` method as its third argument on our `about()` view method:

```python

def about(request, *args, **kwargs):
    context = {
        "name": "Rodrigo",
        "age" : 34,
        "job" : "a Linux SysAdmin"
    }
    return render(request, 'pages/about.html', context)

```

That was easy!


> **Tip**: There is a lot more about template lenguage. Make sure to have a look at the [The Template Layer](https://docs.djangoproject.com/en/2.1/#the-template-layer) documentation.


## Render data from the database

First, we have to update our `products/views.py` to get a product from the database and then pass it to a template inside a context:

```python
from django.shortcuts import render

from .models import Product

def product_detail_view(request, product_id):
    product = Product.objects.get(id=product_id)
    context = {
        "product": product
    }
    return render(request, 'products/product_detail.html', context)
```

Have you noticed that we are receiving a new argument to the `product_detail_view` method?
The `product_id` will be informed at the `products/urls.py`:

```python
from django.urls import path

from . import views

urlpatterns = [
    # ex: /products/5/
    path('<int:product_id>/', views.product_detail_view, name="product_detail")
]
```

With that we have linked our `product_detail_view()` method to our `products_detail` url.
We still need to include this urls module into our main `trydjango/urls.py` which is the only one referenced by `settings.py`:

```python
from django.contrib import admin
from django.urls import include, path


urlpatterns = [
    path('', include('pages.urls')),
    path('products/', include('products.urls')),
    path('admin/', admin.site.urls),
]
```

With that, any request to a URL starting with `/products/` will be delegated to our `products/urls.py`.

Finally, we still have to define our template. Create the `products/templages/products/product_detail.html` file:

```html
{% extends 'pages/base.html' %}

{% block content %}
    <h2>{{ product.name }}</h2>
    $ {{ product.price }}
    <p>{{ product.description }}</p>
{% endblock content %}
```

As we passed `product` within our template context in `products/views.py`, we just have to render it.

Summing up:

- we have defined a new url map (or url path),
- we have linked this url to our product detail's view.
- from this view we asked for a product object from our Product model using the `product_id` argument.
- finally we have rendered the product object in our new detail template file for our products app.

Give it a try! Have you accessed the http://127.0.0.1:8000/products/2 URL already?
Notice that you must have a product with id 2 within your database.


## Model forms

It's the fastest and the easiest way to make html forms for your models. Lets make a form for our `Product` model. Create the `products/forms/product.py` file:

```python
from django import forms

from products.models import Product

class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ['name', 'description', 'price']
```

Bind this form to a new view and create its template file:

`products/views.py`:

```python
def product_create_view(request):
    form = ProductForm(request.POST or None)
    if form.is_valid():
        form.save()

    context = {
        "form": form
    }

    return render(request, "products/product_create.html", context)
```

`products/templates/products/product_create.html`:

```html
{% extends "pages/base.html" %}

{% block content %}
<form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <input type="submit" name="Save" />
</form>
{% endblock content %}
```


Finally make a entrypoint on `products/urls.py`:

```python
from django.urls import path

from . import views

urlpatterns = [
    # ex: /products/5/
    path('<int:product_id>/', views.product_detail_view, name="product_detail"),
    path('create/', views.product_create_view, name="product_create")
]
```

That's it. You should be able do register a new product filling the form fields at http://127.0.0.1/products/create.


## Raw forms

What if you need more control about form fields, validation and other form characteristics?
You can use [Django Raw Forms](https://docs.djangoproject.com/en/2.1/topics/forms/#building-a-form-in-django).

Lets take a look how to convert our Form Data to a Raw Form.

Update your `products/forms/product.py`:

```python
class RawProductForm(forms.Form):
    name = forms.CharField(
        widget=forms.TextInput(
            attrs = {
                "placeholder": "Product name..."
            }
        )
    )
    description = forms.CharField(
        widget=forms.Textarea(
            attrs = {
                "placeholder": "Product description...",
                "class": "some-css-class",
                "rows": "5",
                "cols": "50"
            }
        )
    )
    price       = forms.DecimalField()
```

> **Tip**: read the [Django Form Fields](https://docs.djangoproject.com/en/2.1/ref/forms/fields/) documentation to get more about it and [Form Widgets](https://docs.djangoproject.com/en/2.1/ref/forms/widgets/) as well.

And our `product_create_view()` method at `products/views.py`:

```python
def product_create_view(request):
    if request.method == "POST":
        form = RawProductForm(request.POST)
        if form.is_valid():
            Product.objects.create(**form.cleaned_data)
    else:
        form = RawProductForm()

    context = {
        "form": form
    }

    return render(request, "products/product_create.html", context)
```

That's it. You can control your form flow at the view and if you want to, you are able to replace `{{ form.as_p }}` at `product_create.html` template for all necessary html fields you need to fine control.


## Form field validation

We can easily validate our form fields adding `clean_fieldname()` methods on our Forms. Take a look how to ensure that our `name` form field has _at least 10 characters_:

`products/forms/products.py`:

```python
    def clean_name(self, *args, **kwargs):
            name = self.cleaned_data.get("name")
            if len(name) < 10:
                raise forms.ValidationError("Name must be at least 10 characters")
            return name
```

> **ref.:** see the full source code of our product model form: [cda2b84](https://github.com/rodrigoSyscop/trydjango/blob/cda2b843268a3d224f58b2644352aeda95212da3/products/forms/product.py).

## Handle inexistent objects

```python
from django.shortcuts import render, get_object_or_404
# ...
def product_detail_view(request, product_id):
    product = get_object_or_404(Product, id=product_id)
    context = {
        "product": product
    }
    return render(request, 'products/product_detail.html', context)

```

## Deleting products

We can make a template to confirm that the user really wants to delete a product before actually doing it:

`products/templates/products/product_delete.html`:

```html
{% extends "pages/base.html" %}

{% block content %}
<form method="POST">
    {% csrf_token %}
    <h2>Do you really want do delete the product "{{ product.name }}"?</h2>
    <p>
        <input type="submit" value="Yes" />
        <a href="../">Cancel</a>
    </p>
</form>
{% endblock content %}
```

Then add the `product_delete_view()` method at `products/views.py`:

```python
from django.shortcuts import render, get_object_or_404, redirect
#...
def product_delete_view(request, id):
    product = get_object_or_404(Product, id=id)
    if request.method == "POST":
        product.delete()
        return redirect("../../")

    context = {"product": product}
    return render(request, "products/product_delete.html", context)
```

And finally linking the `products/urls.py` to that new view method:

```python
from django.urls import path

from . import views

urlpatterns = [
    # ex: /products/5/
    path('<int:id>/', views.product_detail_view, name="product_detail"),
    path('<int:id>/delete', views.product_delete_view, name="product_delete"),
    path('create/', views.product_create_view, name="product_create")
]
```

Django is so simple and logical, once you understand how the pieces work together, you can do everythin you want!

## Listing products

Here we go again, lets make a template, a view and a url path for listing products.

`products/templates/product_index.html`:

```html
{% extends "pages/base.html" %}

{% block content %}
<h1>Product List</h1>
<ul>
{% for product in products %}
    <li>{{ product.name }}</li>
{% empty %}
    <li>There is no products to list.</li>
{% endfor %}
</ul>
{% endblock content %}
```

`products/views.py`:

```python
def product_index_view(request):
    products = Product.objects.all()
    return render(request, "products/product_index.html", {"products": products})
```

`products/urls.py`:

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.product_index_view, name="product_index"),
    # ex: /products/5/
    path('<int:id>/', views.product_detail_view, name="product_detail"),
    path('<int:id>/delete', views.product_delete_view, name="product_delete"),
    path('create/', views.product_create_view, name="product_create")
]
```

Just like that!


## Dynamic link to product details

Let's make a link to each product detail page on our product list page.

`products/templates/product_index.html`:

```python
{% extends "pages/base.html" %}

{% block content %}
<h1>Product List</h1>
<ul>
{% for product in products %}
    <li>{{ product.name }} - <a href="{{ product.get_absolute_url }}">Detail</a></li>
{% empty %}
    <li>There is no products to list.</li>
{% endfor %}
</ul>
{% endblock content %}
```

We now have to implement this `get_absolute_url()` method on `Product` model:

`products/models.py`:

```python
from django.db import models

class Product(models.Model):
    name        = models.CharField(max_length=64)
    description = models.TextField(blank=True, null=True)
    price       = models.DecimalField(max_digits=10, decimal_places=2)

    def get_absolute_url(self):
        return f"/products/{self.id}/"
```

I have also added a link to get back to products index page on the product's detail page:

`products/templates/product_detail.html`:

```html
{% extends 'pages/base.html' %}

{% block content %}
    <h2>{{ product.name }}</h2>
    $ {{ product.price }}
    <p>{{ product.description }}</p>
    <a href="/products/">Back</a>
{% endblock content %}
```


## Reverse urls

Hardcoding URLs is a bad practice. Lets fix that. Change the `get_absolute_url()` method at our `Product` model like that:

```python
def get_absolute_url(self):
        return reverse("product_detail", kwargs={"id": self.id})
```

With that we can change the `product_detail` url at `products/urls.py` and as long as the number of arguments and their names are keeped any link made by `reverse()` method will continue to work.


## Updating products

Add this line to your `urlpatterns` at `products/urls.py`:
```python
path('<int:id>/update/', views.product_update_view, name="product_update"),
```

And create a new view method at `products/views.py`:

```python
def product_update_view(request, id):
    product = get_object_or_404(Product, id=id)
    form = ProductForm(request.POST or None, instance=product)
    if form.is_valid():
        form.save()
    print(form.errors)
    context = {"form": form}
    return render(request, "products/product_create.html", context)
```


## Improving admin

Let's improve our admin products listing by showing up the name of the products and their prices.

Add the following method to your `Product` model class at `products/models.py`:

```python
    def __str__(self):
            return self.name
```

Then tell django how to list products at the admin page:

`products/admin.py`:
```python
from django.contrib import admin

from .models import Product

class ProductAdmin(admin.ModelAdmin):
    list_display  = ("name", "price")
    search_fields = ["name", "description"]
    ordering      = ["name"]


admin.site.register(Product, ProductAdmin)
```

> **Tip**: read the [Django admin site](https://docs.djangoproject.com/en/2.1/ref/contrib/admin/) documentation.

