# Ex02 Django ORM Web Application
## Date: 19/12/2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
```
models.py
from django.db import models
from django.contrib import admin
class Blinkit(models.Model):
    user_name=models.CharField(max_length=10)
    mobile_no=models.IntegerField(primary_key=True)
    password=models.IntegerField()
    product_no=models.IntegerField()
    product_Name=models.CharField(max_length=10)
    expiry_date=models.DateField()
    available_quantity=models.IntegerField()

class BlinkitAdmin(admin.ModelAdmin):
    list_display=["user_name","mobile_no","password","product_no","product_Name","expiry_date","available_quantity"]

admin.py
from django.contrib import admin
from .models import Blinkit,BlinkitAdmin
admin.site.register(Blinkit,BlinkitAdmin)
```

## OUTPUT
<img width="1920" height="1080" alt="Untitled design" src="https://github.com/user-attachments/assets/c514a08d-9dbe-40b1-a60f-a8e4d7e9e48b" />



## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
